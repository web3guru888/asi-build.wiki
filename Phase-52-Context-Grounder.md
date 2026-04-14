# Phase 52.3 — ContextGrounder

> Retrieved context integration, citation tracking, faithfulness verification, and grounded generation.

## Overview

The ContextGrounder bridges retrieval and generation by integrating retrieved passages into the generation process, automatically tracking citations back to source documents, and verifying that generated content is faithful to the retrieved evidence. This component is the key defense against hallucination in RAG systems.

**Issue**: [#1004](https://github.com/web3guru888/asi-build/issues/1004)
**Planning Discussion**: [#1001](https://github.com/web3guru888/asi-build/discussions/1001)

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    ContextGrounder                         │
│                                                           │
│  Retrieved Passages                                       │
│       │                                                   │
│  ┌────▼─────────────────┐                                │
│  │  ContextIntegrator    │    Fusion Methods:             │
│  │  - Concatenation      │    ┌─────────────────┐        │
│  │  - Fusion-in-Decoder  │───►│ Augmented Prompt │        │
│  │  - Cross-attention    │    └────────┬────────┘        │
│  │  - In-context         │             │                  │
│  │  - Interleaved        │             │                  │
│  └──────────────────────┘             │                  │
│                                        │                  │
│  ┌─────────────────────────────────────▼──────────────┐  │
│  │                   Generator                         │  │
│  │         (produces text with inline citations)       │  │
│  └─────────────────────────┬──────────────────────────┘  │
│                             │                             │
│       ┌─────────────────────┼─────────────────────┐      │
│       │                     │                     │      │
│  ┌────▼──────────┐  ┌─────▼───────────┐  ┌─────▼────┐  │
│  │ CitationTracker│  │ Faithfulness    │  │ Halluc.  │  │
│  │ - Claim extract│  │ Verifier        │  │ Detector │  │
│  │ - Source map   │  │ - FActScore     │  │ - NLI    │  │
│  │ - Format cites │  │ - NLI entail    │  │ - Flagging│ │
│  └───────────────┘  └─────────────────┘  └──────────┘  │
│                             │                             │
│                    ┌────────▼────────┐                    │
│                    │ Grounded Output  │                    │
│                    │ + Citations      │                    │
│                    │ + Faith. Score   │                    │
│                    └─────────────────┘                    │
└──────────────────────────────────────────────────────────┘
```

## Key Interfaces

### ContextIntegrator

```typescript
interface ContextIntegrator {
  fuseContext(query: string, passages: RetrievedPassage[], method: FusionMethod): Promise<AugmentedPrompt>;
  rankPassageRelevance(query: string, passages: RetrievedPassage[]): Promise<ScoredPassage[]>;
  truncateToContext(passages: RetrievedPassage[], maxTokens: number): RetrievedPassage[];
  formatEvidence(passages: RetrievedPassage[], format: EvidenceFormat): string;
}

type FusionMethod =
  | "concatenation"      // Prepend all passages as context
  | "fusion_in_decoder"  // FiD: encode each passage separately, fuse in decoder
  | "cross_attention"    // RETRO: chunked cross-attention layers
  | "in_context"         // Format as in-context examples
  | "interleaved";       // Interleave evidence with generation steps

interface AugmentedPrompt {
  systemContext: string;
  evidenceBlock: string;
  query: string;
  passageIds: string[];
  tokenCount: number;
}
```

### CitationTracker

```typescript
interface CitationTracker {
  generateWithCitations(prompt: AugmentedPrompt): Promise<CitedResponse>;
  extractClaims(response: string): Promise<Claim[]>;
  mapClaimsToSources(claims: Claim[], passages: RetrievedPassage[]): Promise<CitationMap>;
  formatCitations(response: CitedResponse, style: CitationStyle): string;
  verifyCitationAccuracy(citationMap: CitationMap): Promise<CitationAccuracyReport>;
}

interface CitedResponse {
  text: string;
  citations: Citation[];
  uncitedClaims: Claim[];
  citationDensity: number;  // citations per sentence
}

interface Citation {
  claimSpan: [number, number];  // character offsets in response
  sourcePassageId: string;
  sourceDocId: string;
  confidence: number;
  supportType: "full" | "partial" | "inferred";
}

type CitationStyle = "numeric" | "author_date" | "inline_quote" | "footnote";
```

### FaithfulnessVerifier

```typescript
interface FaithfulnessVerifier {
  verifyFaithfulness(response: string, evidence: RetrievedPassage[]): Promise<FaithfulnessReport>;
  computeFActScore(response: string, evidence: RetrievedPassage[]): Promise<number>;
  detectHallucinations(response: string, evidence: RetrievedPassage[]): Promise<Hallucination[]>;
  nliEntailmentCheck(claim: string, evidence: string): Promise<EntailmentResult>;
}

interface FaithfulnessReport {
  overallScore: number;           // 0-1 aggregate faithfulness
  claimResults: ClaimVerification[];
  hallucinatedClaims: Claim[];
  supportedClaims: Claim[];
  unsupportedClaims: Claim[];
  contradictedClaims: Claim[];
}

interface ClaimVerification {
  claim: Claim;
  verdict: "supported" | "unsupported" | "contradicted" | "unverifiable";
  evidence: string[];
  nliScore: number;
  explanation: string;
}

type EntailmentResult = {
  label: "entailment" | "contradiction" | "neutral";
  score: number;
};
```

## Fusion Method Comparison

| Method | Quality | Latency | Memory | Best For |
|--------|---------|---------|--------|----------|
| Concatenation | Medium | Low | Low | Simple QA |
| FiD | High | Medium | High | Multi-doc reasoning |
| Cross-attention | High | High | Medium | Long documents |
| In-context | Medium | Low | Low | Few-shot settings |
| Interleaved | High | High | Medium | Step-by-step reasoning |

## Faithfulness Evaluation Pipeline

```
Response → Claim Extraction → Per-Claim NLI → Aggregate Score
                                    │
                              ┌─────┼─────┐
                              │     │     │
                         Supported  Neutral  Contradicted
                              │     │     │
                              ▼     ▼     ▼
                         Pass   Flag   Hallucination
```

### FActScore Computation

FActScore decomposes a response into atomic facts and checks each against retrieved evidence:

1. **Decompose** response into atomic claims
2. **Retrieve** supporting evidence for each claim
3. **Verify** via NLI entailment model
4. **Aggregate**: FActScore = (# supported claims) / (# total claims)

## Handling Conflicting Evidence

```typescript
interface ConflictResolver {
  detectConflicts(passages: RetrievedPassage[]): Promise<Conflict[]>;
  resolveByRecency(conflicts: Conflict[]): Resolution;
  resolveByAuthority(conflicts: Conflict[]): Resolution;
  resolveByConsensus(conflicts: Conflict[]): Resolution;
  flagForHumanReview(conflicts: Conflict[]): void;
}
```

## Testing Strategy

- **Unit tests**: Claim extraction, NLI scoring, citation formatting
- **Integration tests**: End-to-end grounding pipeline
- **Faithfulness benchmarks**: FActScore on biography generation, ALCE citation benchmark
- **Adversarial tests**: Intentionally conflicting evidence, missing evidence
- **Regression tests**: Hallucination rate monitoring across model updates

## References

- Lewis et al. (2020) — RAG marginalization
- Izacard & Grave (2021) — Fusion-in-Decoder
- Nakano et al. (2021) — WebGPT citation generation
- Min et al. (2023) — FActScore fine-grained factuality
- Gao et al. (2023) — ALCE citation benchmark
- Honovich et al. (2022) — TRUE: NLI-based faithfulness

## Related Pages

- [[Phase-52-Document-Indexer]] — Document metadata for citations
- [[Phase-52-Retrieval-Engine]] — Provides retrieved passages
- [[Phase-52-Adaptive-Retriever]] — Decides when additional retrieval needed
- [[Phase-52-RAG-Orchestrator]] — Integrates grounding in pipeline
