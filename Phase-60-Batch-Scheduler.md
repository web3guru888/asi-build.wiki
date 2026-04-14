# Phase 60.4 — BatchScheduler

## Overview

The BatchScheduler implements production-grade request scheduling for inference serving. Based on Yu et al.'s ORCA iteration-level scheduling and Agrawal et al.'s Sarathi chunked prefill, it maximizes GPU utilization while meeting latency SLAs through continuous batching, intelligent preemption, and priority-aware scheduling.

## Architecture

```
BatchScheduler
├── ContinuousBatcher (dynamic per-iteration batching)
├── IterationScheduler (ORCA-style selective batching)
├── ChunkedPrefillEngine (Sarathi piggybacking)
├── PriorityManager (multi-level queue management)
├── SLAMonitor (compliance tracking and alerting)
├── AdmissionController (load-based request gating)
└── PreemptionEngine (recompute/swap strategies)
```

## Core Components

### Continuous Batching

Dynamic batch composition at every iteration:

- **Per-iteration decisions**: New requests join the running batch immediately
- **Immediate release**: Completed sequences free resources without waiting for batch
- **No padding waste**: Sequences of different lengths coexist efficiently
- **Throughput improvement**: 2-10x over static batching depending on length distribution

### Iteration-Level Scheduling (ORCA)

Fine-grained scheduling at the iteration granularity:

- **Selective batching**: Prefill and decode requests scheduled independently
- **Memory-aware admission**: New requests admitted only if KV cache budget allows
- **Optimal batch sizing**: Batch size adjusted to maximize GPU compute utilization
- **Fairness**: Round-robin among equal-priority requests

### Chunked Prefill (Sarathi)

Interleaving prefill chunks with decode tokens:

```
Standard:  [========PREFILL========][D][D][D][D]  ← long prefill blocks decodes
Sarathi:   [CHUNK1][D][D][CHUNK2][D][D][CHUNK3]   ← decodes piggybacked
```

- **TTFT reduction**: > 50% reduction in P99 time-to-first-token
- **Decode latency**: Decode tokens processed alongside prefill chunks
- **Configurable chunks**: Chunk size tuned based on GPU memory and SLA
- **Pipeline bubble elimination**: Prefill compute fills decode bubbles

### Request Prioritization

Multi-level scheduling with fairness guarantees:

| Priority Level | Use Case | Preemption | SLA |
|---------------|----------|------------|-----|
| P0 (Critical) | Real-time API | Cannot be preempted | TTFT < 50ms |
| P1 (Interactive) | Chat, UI | Preemptible by P0 | TTFT < 200ms |
| P2 (Standard) | API batch | Preemptible by P0/P1 | TTFT < 1s |
| P3 (Background) | Offline batch | Preemptible by all | Best-effort |

- **Weighted fair queuing**: Proportional compute allocation across priority levels
- **Deadline-aware**: Requests approaching SLA deadline get priority boost
- **Priority inheritance**: Dependent requests inherit parent priority

### SLA-Aware Scheduling

Real-time compliance monitoring and adaptation:

- **Per-request SLA tracking**: TTFT, time-between-tokens (TBT), end-to-end latency
- **Admission control**: Reject or queue requests when SLA cannot be met
- **Graceful degradation**: Reduce quality (shorter outputs, simpler models) under overload
- **Alerting**: Real-time SLA violation alerts with root cause analysis

## API Reference

```typescript
interface SchedulerConfig {
  maxBatchSize: number;
  maxTokensPerBatch: number;
  chunkSize: number;
  preemptionPolicy: 'recompute' | 'swap';
  priorityLevels: number;
  slaTargets: { ttft: number; tbt: number; e2e: number };
  admissionControl: boolean;
}

interface BatchScheduler {
  submit(request: InferenceRequest): RequestHandle;
  schedule(): ScheduledBatch;
  preempt(requestId: string, reason: string): void;
  cancel(requestId: string): void;
  getQueueStats(): QueueStatistics;
  getSLACompliance(): SLAReport;
  adjustCapacity(config: Partial<SchedulerConfig>): void;
}

interface ScheduledBatch {
  prefillRequests: PrefillChunk[];
  decodeRequests: DecodeStep[];
  totalTokens: number;
  estimatedLatency: number;
}
```

## Performance Characteristics

| Metric | Target | Notes |
|--------|--------|-------|
| GPU utilization | > 95% | Under sustained load |
| P99 TTFT (chunked prefill) | 50% reduction | vs non-chunked |
| Preemption overhead | < 10ms | Swap-based preemption |
| SLA compliance | > 99% | Under normal load |
| Scheduling overhead | < 100μs | Per-iteration decision |
| Queue depth reaction | < 1 iteration | Immediate admission |

## References

- Yu et al. — *ORCA: A Distributed Serving System for Transformer-Based Generative Models*
- Agrawal et al. — *Sarathi: Efficient LLM Inference by Piggybacking Decodes with Chunked Prefills*
- Kwon et al. — *vLLM: Efficient Memory Management for Large Language Model Serving*
- Agrawal et al. — *Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve*
- NVIDIA — *TensorRT-LLM In-Flight Batching*

## Related

- **Issue**: [#1133](https://github.com/web3guru888/asi-build/issues/1133)
- **Discussions**: [S&T #1141](https://github.com/web3guru888/asi-build/discussions/1141) · [Q&A #1142](https://github.com/web3guru888/asi-build/discussions/1142)
- **Planning**: [#1129](https://github.com/web3guru888/asi-build/discussions/1129)
- **Depends on**: Phase 60.1 (KVCacheManager), Phase 60.3 (AttentionOptimizer), Phase 42 (Distributed Systems)
