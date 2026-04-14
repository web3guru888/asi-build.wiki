# Phase 52.1 — DocumentIndexer

> Document chunking, embedding generation, vector store management, and hybrid sparse-dense indexing for the RAG system.

## Overview

The DocumentIndexer is the foundational data layer for ASI-Build's Retrieval-Augmented Generation system. It ingests raw documents, splits them into semantically meaningful chunks, generates dense embeddings via state-of-the-art encoder models, and manages hybrid sparse-dense vector indices for efficient retrieval.

**Issue**: [#1002](https://github.com/web3guru888/asi-build/issues/1002)
**Planning Discussion**: [#1001](https://github.com/web3guru888/asi-build/discussions/1001)

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                  DocumentIndexer                     │
│                                                     │
│  ┌──────────────┐    ┌──────────────────────────┐  │
│  │  Document     │───►│  ChunkingEngine           │  │
│  │  Ingestion    │    │  - fixed_size             │  │
│  │  Pipeline     │    │  - sentence_boundary      │  │
│  └──────────────┘    │  - semantic                │  │
│                       │  - recursive               │  │
│                       │  - document_structure      │  │
│                       └───────────┬──────────────┘  │
│                                   │                  │
│                       ┌───────────▼──────────────┐  │
│                       │  EmbeddingGenerator       │  │
│                       │  - DPR / E5 / BGE        │  │
│                       │  - Batch encoding         │  │
│                       │  - GPU acceleration       │  │
│                       └───────────┬──────────────┘  │
│                                   │                  │
│           ┌───────────────────────┼─────────────┐   │
│           │                       │             │   │
│  ┌────────▼───────┐  ┌──────────▼─────┐ ┌─────▼──┐│
│  │ Dense Index     │  │ Sparse Index   │ │Metadata││
│  │ (HNSW/IVF)     │  │ (BM25/TF-IDF)  │ │ Store  ││
│  └────────────────┘  └────────────────┘ └────────┘│
│           │                       │                  │
│           └───────────┬───────────┘                  │
│                       │                              │
│           ┌───────────▼──────────────┐              │
│           │  HybridIndexManager       │              │
│           │  α·dense + (1-α)·sparse   │              │
│           └──────────────────────────┘              │
└─────────────────────────────────────────────────────┘
```

## Key Interfaces

### ChunkingEngine

```typescript
interface ChunkingEngine {
  chunkDocument(doc: Document, strategy: ChunkStrategy): Chunk[];
  setOverlap(tokens: number): void;
  setMaxChunkSize(tokens: number): void;
  detectBoundaries(doc: Document): Boundary[];
}

type ChunkStrategy =
  | "fixed_size"          // Fixed token windows with overlap
  | "sentence_boundary"   // Sentence-aware splitting
  | "paragraph"           // Paragraph-level chunks
  | "semantic"            // Embedding cosine-similarity breakpoints
  | "recursive"           // Recursive character-level splitting
  | "document_structure"; // Heading/section-aware splitting

interface Chunk {
  id: string;
  text: string;
  tokenCount: number;
  sourceDoc: string;
  startOffset: number;
  endOffset: number;
  metadata: ChunkMetadata;
}
```

### EmbeddingGenerator

```typescript
interface EmbeddingGenerator {
  encode(chunks: Chunk[], model: EmbeddingModel): Promise<EmbeddingVector[]>;
  batchEncode(chunks: Chunk[], batchSize: number): AsyncGenerator<EmbeddingVector[]>;
  getModelDimension(model: EmbeddingModel): number;
  warmup(model: EmbeddingModel): Promise<void>;
}

type EmbeddingModel = "dpr-ctx" | "e5-large" | "bge-large" | "instructor" | "custom";

interface EmbeddingVector {
  chunkId: string;
  vector: Float32Array;
  model: EmbeddingModel;
  dimension: number;
}
```

### VectorStoreManager

```typescript
interface VectorStoreManager {
  createIndex(name: string, config: IndexConfig): Promise<VectorIndex>;
  upsert(index: string, vectors: EmbeddingVector[], metadata: DocMetadata[]): Promise<void>;
  delete(index: string, ids: string[]): Promise<void>;
  search(index: string, query: Float32Array, topK: number, filters?: MetadataFilter): Promise<SearchResult[]>;
  getStats(index: string): Promise<IndexStats>;
}

interface IndexConfig {
  dimension: number;
  metric: "cosine" | "euclidean" | "dot_product";
  indexType: "hnsw" | "ivf_flat" | "ivf_pq" | "flat";
  hnswM?: number;                // HNSW max connections (default 16)
  hnswEfConstruction?: number;   // HNSW build quality (default 200)
  nlist?: number;                // IVF cluster count
}
```

### HybridIndexManager

```typescript
interface HybridIndexManager {
  buildSparseIndex(chunks: Chunk[]): Promise<SparseIndex>;
  buildDenseIndex(embeddings: EmbeddingVector[]): Promise<DenseIndex>;
  hybridSearch(query: string, alpha: number, topK: number): Promise<SearchResult[]>;
  reciprocalRankFusion(sparse: SearchResult[], dense: SearchResult[], k: number): SearchResult[];
}
```

## Implementation Details

### Chunking Strategies

| Strategy | Best For | Avg Chunk Size | Overlap |
|----------|----------|---------------|---------|
| fixed_size | Generic text | 256-512 tokens | 10-20% |
| sentence_boundary | Articles, papers | Variable | 1-2 sentences |
| semantic | Mixed content | Variable | Similarity threshold |
| recursive | Code + text | 500-1000 chars | Character overlap |
| document_structure | Structured docs | Section-level | None |

### Embedding Model Comparison

| Model | Dimensions | MTEB Score | Speed (chunks/s) | Use Case |
|-------|-----------|------------|-------------------|----------|
| DPR-ctx | 768 | 0.72 | 2000 | QA retrieval |
| E5-large | 1024 | 0.84 | 1500 | General purpose |
| BGE-large | 1024 | 0.85 | 1400 | Multi-lingual |
| Instructor | 768 | 0.83 | 1200 | Task-specific |

### Vector Index Performance

| Index Type | Build Time | Search Latency | Recall@10 | Memory |
|-----------|-----------|----------------|-----------|--------|
| Flat | O(n) | O(n) | 1.00 | 100% |
| HNSW | O(n·log n) | O(log n) | 0.97 | 130% |
| IVF-Flat | O(n) | O(√n) | 0.93 | 100% |
| IVF-PQ | O(n) | O(√n) | 0.88 | 25% |

## Deduplication

```typescript
interface DeduplicationEngine {
  computeMinHash(chunk: Chunk, numHashes: number): MinHashSignature;
  computeSimHash(chunk: Chunk): SimHashSignature;
  findDuplicates(chunks: Chunk[], threshold: number): DuplicateGroup[];
  deduplicateIndex(index: string): Promise<DeduplicationReport>;
}
```

MinHash with 128 hash functions provides detection of near-duplicates at Jaccard similarity ≥ 0.8 with false positive rate < 1%.

## Testing Strategy

- **Unit tests**: Chunking correctness, embedding dimension validation, index CRUD
- **Integration tests**: End-to-end ingest → index → search pipeline
- **Benchmark tests**: Throughput at 10K, 100K, 1M document scale
- **Quality tests**: Recall@K validation against ground-truth datasets
- **Stress tests**: Concurrent upsert/search under load

## References

- Lewis et al. (2020) — RAG document preprocessing
- Karpukhin et al. (2020) — DPR passage encoding
- Borgeaud et al. (2022) — RETRO chunked retrieval
- Robertson et al. (2009) — BM25 sparse retrieval
- Johnson et al. (2019) — FAISS billion-scale similarity search
- Malkov & Yashunin (2020) — HNSW algorithm

## Related Pages

- [[Phase-52-Retrieval-Engine]] — Uses DocumentIndexer for search
- [[Phase-52-Context-Grounder]] — Consumes indexed documents
- [[Phase-52-Adaptive-Retriever]] — Queries the index adaptively
- [[Phase-52-RAG-Orchestrator]] — Coordinates the full pipeline
