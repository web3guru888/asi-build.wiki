# Phase 52.2 — RetrievalEngine

> Dense passage retrieval (DPR), ColBERT late interaction, learned re-ranking, and query expansion for knowledge-intensive tasks.

## Overview

The RetrievalEngine implements state-of-the-art neural retrieval methods that find the most relevant passages for any given query. It supports multiple retrieval paradigms — from efficient dual-encoder DPR to high-quality ColBERT late interaction — with learned re-ranking and intelligent query expansion.

**Issue**: [#1003](https://github.com/web3guru888/asi-build/issues/1003)
**Planning Discussion**: [#1001](https://github.com/web3guru888/asi-build/discussions/1001)

## Architecture

```
┌──────────────────────────────────────────────────────┐
│                   RetrievalEngine                     │
│                                                      │
│  ┌─────────────────┐    ┌──────────────────────┐    │
│  │  QueryExpander   │───►│  Query Processing     │    │
│  │  - PRF           │    │  - Tokenization       │    │
│  │  - LLM rewrite   │    │  - Encoding           │    │
│  │  - HyDE          │    │  - Multi-hop decomp   │    │
│  │  - Multi-hop     │    └──────────┬───────────┘    │
│  └─────────────────┘               │                  │
│                                     │                  │
│  ┌──────────────────────────────────▼──────────────┐ │
│  │              Retrieval Stage 1 (Candidate)       │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │ │
│  │  │   DPR    │  │ ColBERT  │  │   BM25       │  │ │
│  │  │  Dual    │  │  Late    │  │   Sparse     │  │ │
│  │  │ Encoder  │  │ Interact │  │   Baseline   │  │ │
│  │  └──────────┘  └──────────┘  └──────────────┘  │ │
│  └──────────────────────┬──────────────────────────┘ │
│                          │                            │
│  ┌──────────────────────▼──────────────────────────┐ │
│  │              Retrieval Stage 2 (Re-Ranking)      │ │
│  │  ┌──────────────┐  ┌──────────┐  ┌──────────┐  │ │
│  │  │Cross-Encoder │  │  monoT5  │  │ Listwise │  │ │
│  │  │   Scoring    │  │ Reranker │  │ Reranker │  │ │
│  │  └──────────────┘  └──────────┘  └──────────┘  │ │
│  └──────────────────────┬──────────────────────────┘ │
│                          │                            │
│                 ┌────────▼────────┐                   │
│                 │  Top-K Results   │                   │
│                 │  + Scores        │                   │
│                 └─────────────────┘                   │
└──────────────────────────────────────────────────────┘
```

## Key Interfaces

### DenseRetriever

```typescript
interface DenseRetriever {
  encodeQuery(query: string): Promise<QueryVector>;
  encodePassage(passage: string): Promise<PassageVector>;
  retrieve(query: QueryVector, topK: number): Promise<RetrievedPassage[]>;
  trainDualEncoder(pairs: QueryPassagePair[], config: TrainConfig): Promise<TrainResult>;
  hardNegativeMining(queries: string[], topK: number): Promise<NegativePair[]>;
}

interface RetrievedPassage {
  id: string;
  text: string;
  score: number;
  metadata: PassageMetadata;
  source: DocumentReference;
  retrievalMethod: string;
}
```

### ColBERTRetriever

```typescript
interface ColBERTRetriever {
  encodeQueryTokens(query: string): Promise<TokenEmbedding[]>;
  encodePassageTokens(passage: string): Promise<TokenEmbedding[]>;
  maxSimScore(queryTokens: TokenEmbedding[], passageTokens: TokenEmbedding[]): number;
  retrieve(query: string, topK: number): Promise<RetrievedPassage[]>;
  indexPassages(passages: string[]): Promise<ColBERTIndex>;
}

// Late interaction: score = Σ_i max_j (q_i · d_j)
// Each query token attends to its best-matching document token
```

### ReRanker

```typescript
interface ReRanker {
  rerank(query: string, passages: RetrievedPassage[], model: RerankModel): Promise<RetrievedPassage[]>;
  crossEncoderScore(query: string, passage: string): Promise<number>;
  batchRerank(queries: string[], passageLists: RetrievedPassage[][]): Promise<RetrievedPassage[][]>;
  trainReranker(triples: QueryPosNegTriple[]): Promise<TrainResult>;
}

type RerankModel = "cross-encoder" | "monoT5" | "colbert-rerank" | "listwise" | "rankGPT";
```

### QueryExpander

```typescript
interface QueryExpander {
  expandQuery(query: string, method: ExpansionMethod): Promise<ExpandedQuery>;
  generateSubQueries(query: string): Promise<string[]>;
  pseudoRelevanceFeedback(query: string, topDocs: RetrievedPassage[]): Promise<ExpandedQuery>;
  generateHypotheticalDocument(query: string): Promise<string>;  // HyDE
}

type ExpansionMethod = "prf" | "llm_rewrite" | "hyde" | "multi_hop" | "chain_of_thought";

interface ExpandedQuery {
  original: string;
  expanded: string;
  subQueries?: string[];
  expansionTerms?: string[];
  method: ExpansionMethod;
}
```

## Retrieval Paradigm Comparison

| Method | Encoding | Index Size | Latency | Quality (MRR@10) |
|--------|----------|-----------|---------|-------------------|
| BM25 | Sparse (inverted) | Small | ~5ms | 0.18 |
| DPR | Dual-encoder | Medium | ~10ms | 0.33 |
| ColBERT | Late interaction | Large | ~15ms | 0.40 |
| Cross-Encoder | Full interaction | N/A (rerank) | ~100ms | 0.45 |

## Multi-Stage Retrieval Pipeline

```
Query → [BM25 + DPR (top-100)] → [ColBERT rerank (top-20)] → [Cross-encoder (top-5)] → Output
         Stage 1: Fast recall         Stage 2: Precision         Stage 3: Final ranking
```

## Hard Negative Mining

```typescript
interface HardNegativeMiner {
  mineFromBM25(query: string, goldPassage: string, topK: number): Promise<string[]>;
  mineFromDenseRetrieval(query: string, goldPassage: string, topK: number): Promise<string[]>;
  inBatchNegatives(batch: QueryPassagePair[]): NegativePair[];
  crossBatchNegatives(batches: QueryPassagePair[][]): NegativePair[];
}
```

Hard negatives are passages that score highly by the retriever but are not relevant — essential for training high-quality retrievers.

## Testing Strategy

- **Unit tests**: Encoding correctness, score computation, query expansion
- **Retrieval benchmarks**: NQ, TriviaQA, MS MARCO passage ranking
- **Latency tests**: p50/p99 under concurrent load
- **Quality regression**: Automated recall@K / MRR checks on CI
- **Training tests**: Convergence verification for fine-tuning

## References

- Karpukhin et al. (2020) — Dense Passage Retrieval (DPR)
- Khattab & Zaharia (2020) — ColBERT late interaction
- Nogueira & Cho (2019) — Passage re-ranking with BERT
- Gao et al. (2022) — HyDE: Hypothetical Document Embeddings
- Sun et al. (2023) — RankGPT: LLMs as re-rankers

## Related Pages

- [[Phase-52-Document-Indexer]] — Provides vector indices
- [[Phase-52-Context-Grounder]] — Consumes retrieved passages
- [[Phase-52-Adaptive-Retriever]] — Decides when to retrieve
- [[Phase-52-RAG-Orchestrator]] — Coordinates retrieval in pipeline
