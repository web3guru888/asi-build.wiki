# Phase 52.4 — AdaptiveRetriever

> Self-RAG adaptive retrieval decisions, when-to-retrieve policies, relevance scoring, and critique token generation.

## Overview

The AdaptiveRetriever implements intelligent retrieval policies inspired by Self-RAG (Asai et al., 2023), learning when retrieval is necessary rather than retrieving on every query. It generates critique tokens to assess relevance and support, implements iterative multi-step retrieval for complex queries, and manages retrieval budgets for cost-efficient operation.

**Issue**: [#1005](https://github.com/web3guru888/asi-build/issues/1005)
**Planning Discussion**: [#1001](https://github.com/web3guru888/asi-build/discussions/1001)

## Architecture

```
┌────────────────────────────────────────────────────────────┐
│                     AdaptiveRetriever                       │
│                                                            │
│  Query ──►┌─────────────────────────┐                      │
│           │  RetrievalDecisionMaker  │                      │
│           │  "Should I retrieve?"    │                      │
│           └──────────┬──────────────┘                      │
│                      │                                      │
│           ┌──────────▼──────────┐                          │
│           │   Decision Router    │                          │
│           ├──────────┬──────────┤                          │
│           │          │          │                           │
│     No Retrieve   Retrieve   Iterative                     │
│        │            │          │                            │
│        ▼            ▼          ▼                            │
│  ┌──────────┐ ┌──────────┐ ┌──────────────────────┐      │
│  │ Generate  │ │ Single   │ │ IterativeRetriever    │      │
│  │ Directly  │ │ Retrieve │ │ - Step 1: retrieve    │      │
│  └──────────┘ │ + Ground  │ │ - Step 2: generate    │      │
│               └──────────┘ │ - Step 3: critique     │      │
│                            │ - Step 4: more/stop    │      │
│                            └──────────┬─────────────┘      │
│                                       │                     │
│  ┌────────────────────────────────────▼──────────────────┐ │
│  │                  RelevanceCritic                        │ │
│  │  ┌──────────┐ ┌────────────┐ ┌───────────────────┐   │ │
│  │  │[Retrieve]│ │[Relevant]  │ │[IsSupported]      │   │ │
│  │  │ yes/no   │ │ yes/partial│ │ fully/partial/no  │   │ │
│  │  └──────────┘ └────────────┘ └───────────────────┘   │ │
│  └───────────────────────────────────────────────────────┘ │
│                                                            │
│  ┌────────────────────────────────────────────────────┐   │
│  │              AdaptivePolicy                         │   │
│  │  - Strategy selection (no/single/iterative/multi)   │   │
│  │  - Budget management (max retrievals per query)     │   │
│  │  - Policy gradient updates from feedback            │   │
│  └────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────┘
```

## Key Interfaces

### RetrievalDecisionMaker

```typescript
interface RetrievalDecisionMaker {
  shouldRetrieve(query: string, context: GenerationContext): Promise<RetrievalDecision>;
  trainDecisionPolicy(examples: DecisionExample[]): Promise<TrainResult>;
  getConfidenceScore(query: string): Promise<number>;
  calibrate(validationSet: DecisionExample[]): Promise<CalibrationResult>;
}

interface RetrievalDecision {
  retrieve: boolean;
  confidence: number;
  reason: RetrievalReason;
  suggestedQueryRewrite?: string;
  estimatedBenefit: number;  // Expected quality improvement from retrieval
}

type RetrievalReason =
  | "knowledge_gap"       // Model lacks knowledge for this query
  | "factual_claim"       // Query requires verifiable facts
  | "uncertain"           // Model confidence below threshold
  | "sufficient_context"  // Enough context already available
  | "conversational"      // Chitchat, no retrieval needed
  | "temporal"            // Requires recent information
  | "domain_specific";    // Specialized domain knowledge needed
```

### RelevanceCritic

```typescript
interface RelevanceCritic {
  scoreRelevance(query: string, passage: RetrievedPassage): Promise<RelevanceScore>;
  generateCritiqueTokens(query: string, passages: RetrievedPassage[], response: string): Promise<CritiqueResult>;
  filterIrrelevant(passages: RetrievedPassage[], threshold: number): RetrievedPassage[];
  isSupported(claim: string, passages: RetrievedPassage[]): Promise<SupportScore>;
}

interface CritiqueResult {
  retrieveToken: "yes" | "no";           // Was retrieval needed?
  relevanceTokens: RelevanceToken[];     // Per-passage relevance
  supportToken: "fully" | "partially" | "no";  // Is response supported?
  usefulToken: number;                   // 1-5 utility rating
}

type RelevanceToken = {
  passageId: string;
  label: "relevant" | "irrelevant" | "partially_relevant" | "contradictory";
  score: number;
};
```

### AdaptivePolicy

```typescript
interface AdaptivePolicy {
  selectRetrievalStrategy(context: QueryContext): Promise<StrategySelection>;
  updatePolicy(feedback: RetrievalFeedback): Promise<void>;
  getRetrievalBudget(query: string): Promise<BudgetAllocation>;
  getPerformanceStats(): PolicyStats;
}

interface StrategySelection {
  strategy: RetrievalStrategy;
  maxRetrievals: number;
  terminationCondition: TerminationRule;
  confidence: number;
}

type RetrievalStrategy =
  | "no_retrieval"     // Generate from parametric knowledge only
  | "single_retrieval" // One retrieval step
  | "iterative"        // Retrieve → generate → critique → repeat
  | "multi_hop"        // Decompose into sub-queries, retrieve for each
  | "parallel";        // Retrieve from multiple sources simultaneously

interface BudgetAllocation {
  maxRetrievals: number;
  maxTokensRetrieved: number;
  maxLatencyMs: number;
  costBudget: number;
}
```

### IterativeRetriever

```typescript
interface IterativeRetriever {
  iterativeRetrieveAndGenerate(query: string, maxSteps: number): AsyncGenerator<RAGStep>;
  chainOfThoughtRetrieval(query: string): Promise<ChainedResult>;
  shouldTerminate(steps: RAGStep[]): boolean;
  summarizeRetrievalChain(steps: RAGStep[]): string;
}

interface RAGStep {
  step: number;
  query: string;            // May be rewritten from previous step
  retrieved: RetrievedPassage[];
  generated: string;
  critiqueTokens: CritiqueResult;
  continueRetrieval: boolean;
  refinedQuery?: string;    // Query for next step if continuing
}
```

## Self-RAG Token Types

Following Asai et al. (2023), the AdaptiveRetriever uses four special token types:

| Token | Values | Purpose |
|-------|--------|---------|
| `[Retrieve]` | yes / no | Should the model retrieve for this segment? |
| `[Relevant]` | relevant / irrelevant | Is the retrieved passage relevant? |
| `[IsSupported]` | fully / partially / no | Does evidence support the generation? |
| `[IsUseful]` | 1-5 | Overall utility rating of the response |

### Token Generation Flow

```
Input query
    │
    ▼
[Retrieve] = yes?  ──no──► Generate without retrieval
    │ yes
    ▼
Retrieve passages
    │
    ▼
For each passage: [Relevant] = ?
    │
    ▼ (keep relevant)
Generate response segment
    │
    ▼
[IsSupported] = ?
    │
    ├── fully ──► Accept segment
    ├── partially ──► Flag for review
    └── no ──► Re-retrieve or regenerate
    │
    ▼
[IsUseful] = ? (1-5)
    │
    ▼
Continue or terminate
```

## Retrieval Efficiency Analysis

| Strategy | Avg Retrievals | Quality (F1) | Latency | Cost |
|----------|---------------|------------|---------|------|
| Always retrieve | 1.0 per query | 0.55 | 500ms | High |
| Self-RAG adaptive | 0.6 per query | 0.57 | 350ms | Medium |
| Multi-hop (3 steps) | 2.8 per query | 0.62 | 1200ms | High |
| Budget-constrained | 0.8 per query | 0.56 | 400ms | Low |

## Testing Strategy

- **Unit tests**: Decision maker accuracy, critique token generation, policy updates
- **Ablation studies**: With/without adaptive retrieval quality comparison
- **Efficiency tests**: Retrieval reduction percentage vs quality trade-off
- **Iterative retrieval tests**: Multi-hop accuracy on HotpotQA, MuSiQue
- **Policy convergence tests**: RL policy training stability
- **Budget compliance tests**: Cost and latency within budget constraints

## References

- Asai et al. (2023) — Self-RAG: Learning to Retrieve, Generate, and Critique
- Shi et al. (2023) — REPLUG: Retrieval-Augmented Black-Box LMs
- Jiang et al. (2023) — Active Retrieval Augmented Generation
- Schick et al. (2023) — Toolformer self-taught tool use
- Yao et al. (2023) — ReAct reasoning and acting

## Related Pages

- [[Phase-52-Document-Indexer]] — Vector store for retrieval
- [[Phase-52-Retrieval-Engine]] — Executes retrieval queries
- [[Phase-52-Context-Grounder]] — Grounds and verifies outputs
- [[Phase-52-RAG-Orchestrator]] — Orchestrates adaptive pipeline
