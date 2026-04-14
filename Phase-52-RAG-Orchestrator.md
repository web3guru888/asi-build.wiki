# Phase 52.5 — RAGOrchestrator

> End-to-end RAG pipeline coordination, retrieval-generation loop, evaluation metrics (EM/F1/faithfulness), and production deployment.

## Overview

The RAGOrchestrator is the capstone component of Phase 52, coordinating DocumentIndexer, RetrievalEngine, ContextGrounder, and AdaptiveRetriever into a unified, production-ready retrieval-augmented generation system. It manages the complete query-to-answer pipeline with comprehensive evaluation, streaming support, conversational context, and horizontal scaling.

**Issue**: [#1006](https://github.com/web3guru888/asi-build/issues/1006)
**Planning Discussion**: [#1001](https://github.com/web3guru888/asi-build/discussions/1001)

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                        RAGOrchestrator                            │
│                                                                   │
│  User Query ──►┌──────────────────────┐                          │
│                │  PipelineConfigurator  │                          │
│                │  - retriever config    │                          │
│                │  - generator config    │                          │
│                │  - grounding config    │                          │
│                └──────────┬───────────┘                          │
│                           │                                       │
│    ┌──────────────────────▼──────────────────────┐               │
│    │              RAGPipeline                      │               │
│    │                                               │               │
│    │  ┌─────────────┐  ┌────────────────────────┐ │               │
│    │  │ Adaptive     │  │ Query Processing       │ │               │
│    │  │ Retriever    │──┤ - Conversation context │ │               │
│    │  │ (52.4)       │  │ - Coreference resolve  │ │               │
│    │  └──────┬──────┘  └────────────────────────┘ │               │
│    │         │                                     │               │
│    │  ┌──────▼──────┐     ┌───────────────────┐  │               │
│    │  │ Retrieval    │────►│ Context Grounder  │  │               │
│    │  │ Engine       │     │ (52.3)            │  │               │
│    │  │ (52.2)       │     │ - Fuse context    │  │               │
│    │  └─────────────┘     │ - Track citations  │  │               │
│    │                       │ - Verify faith.   │  │               │
│    │  ┌─────────────┐     └───────┬───────────┘  │               │
│    │  │ Document     │             │               │               │
│    │  │ Indexer      │             ▼               │               │
│    │  │ (52.1)       │     ┌──────────────┐       │               │
│    │  └─────────────┘     │  Generator    │       │               │
│    │                       │  + Citations  │       │               │
│    │                       └──────┬───────┘       │               │
│    └──────────────────────────────┼───────────────┘               │
│                                   │                                │
│    ┌──────────────────────────────▼───────────────────────────┐   │
│    │                     RAGEvaluator                          │   │
│    │  ┌──────────┐ ┌────────────┐ ┌────────────┐ ┌────────┐ │   │
│    │  │ Retrieval │ │ Generation │ │Faithfulness│ │Citation│ │   │
│    │  │ Metrics   │ │ Metrics    │ │ Metrics    │ │Metrics │ │   │
│    │  │recall/MRR │ │ EM/F1/BL  │ │ FActScore  │ │Prec/Rec│ │   │
│    │  └──────────┘ └────────────┘ └────────────┘ └────────┘ │   │
│    └──────────────────────────────────────────────────────────┘   │
│                                                                   │
│    ┌──────────────────────────────────────────────────────────┐   │
│    │                KnowledgeBaseManager                       │   │
│    │  - Corpus ingestion    - Incremental updates              │   │
│    │  - Index refresh       - Knowledge stats                  │   │
│    └──────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

## Key Interfaces

### RAGPipeline

```typescript
interface RAGPipeline {
  query(input: RAGQuery): Promise<RAGResponse>;
  streamQuery(input: RAGQuery): AsyncGenerator<RAGStreamChunk>;
  batchQuery(inputs: RAGQuery[]): Promise<RAGResponse[]>;
  configure(config: PipelineConfig): void;
  getConfig(): PipelineConfig;
}

interface RAGQuery {
  question: string;
  conversationHistory?: Message[];
  retrievalConstraints?: RetrievalConstraints;
  generationParams?: GenerationParams;
  evaluationMode?: boolean;
}

interface RAGResponse {
  answer: string;
  citations: Citation[];
  retrievedPassages: RetrievedPassage[];
  faithfulnessScore: number;
  retrievalDecisions: RetrievalDecision[];
  latencyMs: number;
  tokensUsed: TokenUsage;
  metadata: ResponseMetadata;
}

interface RAGStreamChunk {
  type: "text" | "citation" | "retrieval_event" | "faithfulness_update";
  content: string;
  citation?: Citation;
  retrievalEvent?: RetrievalEvent;
}
```

### PipelineConfigurator

```typescript
interface PipelineConfigurator {
  setRetriever(config: RetrieverConfig): void;
  setGenerator(config: GeneratorConfig): void;
  setGrounder(config: GrounderConfig): void;
  enableAdaptiveRetrieval(enabled: boolean): void;
  setEvaluationMode(mode: EvalMode): void;
  createPreset(name: string, config: PipelineConfig): void;
  loadPreset(name: string): PipelineConfig;
}

interface PipelineConfig {
  retrieverType: "dpr" | "colbert" | "hybrid" | "bm25";
  fusionMethod: "concatenation" | "fid" | "cross_attention" | "in_context";
  adaptiveRetrieval: boolean;
  maxRetrievedPassages: number;
  reranking: boolean;
  rerankModel: string;
  citationGeneration: boolean;
  faithfulnessCheck: boolean;
  streamingEnabled: boolean;
  conversationalMode: boolean;
  maxConversationTurns: number;
}
```

### RAGEvaluator

```typescript
interface RAGEvaluator {
  evaluateRetrieval(results: RetrievalResult[]): RetrievalMetrics;
  evaluateGeneration(results: GenerationResult[]): GenerationMetrics;
  evaluateEndToEnd(results: RAGResult[]): EndToEndMetrics;
  evaluateFaithfulness(results: RAGResult[]): FaithfulnessMetrics;
  runBenchmark(dataset: BenchmarkDataset, config: PipelineConfig): Promise<BenchmarkReport>;
}

interface RetrievalMetrics {
  recall_at_k: Record<number, number>;  // recall@1, @5, @10, @20
  mrr: number;                          // Mean Reciprocal Rank
  ndcg: number;                         // Normalized DCG
  precision_at_k: Record<number, number>;
  map: number;                          // Mean Average Precision
}

interface GenerationMetrics {
  exact_match: number;
  f1: number;
  bleu: number;
  rouge_l: number;
  bertscore: number;
}

interface EndToEndMetrics {
  exact_match: number;
  f1: number;
  faithfulness: number;
  answer_relevance: number;
  citation_precision: number;
  citation_recall: number;
  latency_p50: number;
  latency_p95: number;
  latency_p99: number;
  throughput_qps: number;
}

interface FaithfulnessMetrics {
  factscore: number;
  hallucination_rate: number;
  citation_accuracy: number;
  contradiction_rate: number;
  unverifiable_rate: number;
}
```

### KnowledgeBaseManager

```typescript
interface KnowledgeBaseManager {
  ingestCorpus(corpus: Corpus): Promise<IngestionResult>;
  ingestDocument(doc: Document): Promise<void>;
  updateDocuments(updates: DocumentUpdate[]): Promise<void>;
  deleteDocuments(ids: string[]): Promise<void>;
  refreshIndex(): Promise<void>;
  getKnowledgeStats(): Promise<KnowledgeStats>;
  scheduleRefresh(cron: string): void;
}

interface KnowledgeStats {
  totalDocuments: number;
  totalChunks: number;
  indexSize: number;
  lastRefresh: Date;
  embeddingModel: string;
  averageChunkSize: number;
}
```

## Pipeline Presets

| Preset | Retriever | Fusion | Adaptive | Re-rank | Use Case |
|--------|-----------|--------|----------|---------|----------|
| `fast` | BM25 | concat | No | No | Low-latency QA |
| `balanced` | DPR+BM25 | concat | Yes | Yes | General purpose |
| `quality` | ColBERT | FiD | Yes | Yes | Research/analysis |
| `conversational` | Hybrid | in_context | Yes | Yes | Multi-turn chat |
| `citation-heavy` | ColBERT | interleaved | Yes | Yes | Report generation |

## Conversational RAG

```typescript
interface ConversationalRAG {
  processConversation(turns: ConversationTurn[]): Promise<RAGResponse>;
  resolveCoreferenes(query: string, history: Message[]): Promise<string>;
  manageConversationMemory(history: Message[], maxTokens: number): Message[];
  trackTopicShifts(history: Message[]): TopicSegment[];
}
```

Multi-turn RAG handles:
1. **Coreference resolution** — "What about *their* revenue?" → "What about Apple's revenue?"
2. **Topic tracking** — Detect when user shifts topics, reset retrieval context
3. **Context carryover** — Maintain relevant passages across turns
4. **Follow-up queries** — Refine retrieval based on conversation flow

## Evaluation Benchmarks

| Benchmark | Task | Metrics | Target |
|-----------|------|---------|--------|
| Natural Questions | Open QA | EM / F1 | 0.45 / 0.55 |
| TriviaQA | Trivia QA | EM / F1 | 0.60 / 0.68 |
| HotpotQA | Multi-hop | EM / F1 | 0.35 / 0.48 |
| ALCE | Citation | Prec / Rec | 0.85 / 0.80 |
| FActScore | Faithfulness | Score | 0.90 |
| MS MARCO | Passage ranking | MRR@10 | 0.40 |

## Scaling Architecture

```
Load Balancer
      │
      ├── RAG Worker 1 ──► Shared Vector Index (read replica)
      ├── RAG Worker 2 ──► Shared Vector Index (read replica)
      ├── RAG Worker 3 ──► Shared Vector Index (read replica)
      └── RAG Worker N ──► Shared Vector Index (read replica)
                                    │
                              Primary Index
                              (write master)
```

- Horizontal scaling via stateless RAG workers
- Read replicas for vector index
- Async index updates via message queue
- Auto-scaling based on query throughput

## Testing Strategy

- **Unit tests**: Pipeline configuration, query routing, metric computation
- **Integration tests**: Full pipeline end-to-end with mock and real indices
- **Benchmark suite**: Automated evaluation on NQ, TriviaQA, HotpotQA
- **Load tests**: ≥ 1000 concurrent queries, latency SLA compliance
- **A/B testing**: Framework for comparing pipeline configurations
- **Regression tests**: Quality metrics monitored on every commit

## References

- Lewis et al. (2020) — RAG end-to-end architecture
- Guu et al. (2020) — REALM pre-training pipeline
- Borgeaud et al. (2022) — RETRO at scale
- Asai et al. (2023) — Self-RAG orchestration
- Es et al. (2024) — RAGAs evaluation framework
- Izacard & Grave (2021) — Fusion-in-Decoder

## Related Pages

- [[Phase-52-Document-Indexer]] — Document storage layer
- [[Phase-52-Retrieval-Engine]] — Search and retrieval
- [[Phase-52-Context-Grounder]] — Grounding and citations
- [[Phase-52-Adaptive-Retriever]] — Adaptive retrieval policies
- [[Phase-51-Multi-Modal-Orchestrator]] — Previous phase capstone
