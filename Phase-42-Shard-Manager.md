# Phase 42.2 — ShardManager

## Overview

The **ShardManager** implements intelligent data and model sharding for distributed AI training and inference, supporting data parallelism, tensor parallelism, pipeline parallelism, and ZeRO-style optimizer state partitioning.

## Architecture

```
ShardManager
├── DataSharder
│   ├── HashPartitioner          # Consistent hashing for data distribution
│   ├── RangePartitioner         # Range-based partitioning for ordered data
│   ├── StratifiedSampler        # Label-aware balanced sharding
│   └── DynamicRebalancer        # Runtime shard rebalancing
├── ModelSharder
│   ├── TensorParallelizer       # Intra-layer tensor splitting (Megatron-style)
│   ├── PipelineParallelizer     # Inter-layer pipeline stages (GPipe-style)
│   ├── ExpertParallelizer       # MoE expert distribution
│   └── HybridPartitioner        # Combined 3D parallelism strategies
├── ZeROPartitioner
│   ├── Stage1_OptimizerShard    # Partition optimizer states only
│   ├── Stage2_GradientShard     # + Partition gradients
│   ├── Stage3_ParameterShard    # + Partition parameters (full ZeRO)
│   └── OffloadManager           # CPU/NVMe offloading
├── LoadBalancer
│   ├── WorkloadProfiler         # Per-node compute/memory profiling
│   ├── CostModel                # Communication vs computation cost
│   ├── PlacementOptimizer       # Optimal shard placement
│   └── MigrationPlanner         # Live shard migration
└── ShardMetrics
    ├── BalanceScore              # Load imbalance measurement
    ├── CommunicationOverhead     # Cross-shard communication
    └── MemoryUtilization         # Per-node memory usage
```

## Parallelism Strategies

### Data Parallelism

Each node holds a complete model copy, processes different data:

```
Node 0: Model_copy₀ + Data_shard₀ ──► Gradients₀ ─┐
Node 1: Model_copy₁ + Data_shard₁ ──► Gradients₁ ─┼──► AllReduce ──► Update all copies
Node 2: Model_copy₂ + Data_shard₂ ──► Gradients₂ ─┤
Node 3: Model_copy₃ + Data_shard₃ ──► Gradients₃ ─┘
```

### Tensor Parallelism (Megatron-style)

Split individual layers across GPUs:

```
Linear Layer (4096 × 16384):
  GPU 0: W[:, 0:4096]      ──► Y₀ = X @ W₀
  GPU 1: W[:, 4096:8192]   ──► Y₁ = X @ W₁    ──► AllGather ──► Y = [Y₀|Y₁|Y₂|Y₃]
  GPU 2: W[:, 8192:12288]  ──► Y₂ = X @ W₂
  GPU 3: W[:, 12288:16384] ──► Y₃ = X @ W₃
```

### Pipeline Parallelism (GPipe-style)

Split model into sequential stages:

```
Micro-batch schedule (4 stages, 8 micro-batches):
Time →
Stage 0: [MB0][MB1][MB2][MB3][MB4][MB5][MB6][MB7][  ][  ][  ][  ][  ][  ][  ]
Stage 1: [   ][MB0][MB1][MB2][MB3][MB4][MB5][MB6][MB7][  ][  ][  ][  ][  ][  ]
Stage 2: [   ][   ][MB0][MB1][MB2][MB3][MB4][MB5][MB6][MB7][  ][  ][  ][  ][  ]
Stage 3: [   ][   ][   ][MB0][MB1][MB2][MB3][MB4][MB5][MB6][MB7][  ][  ][  ][  ]
                                                         ▲
                                                    Bubble = 3/10 ≈ 30%

Bubble fraction = (p-1)/(m+p-1) = 3/10 = 30%
With m=16: bubble = 3/18 ≈ 17%
```

### ZeRO Optimization

```
Memory per GPU (16B parameter model, fp16 + Adam optimizer):
                        Parameters  Gradients  Optimizer   Total
No ZeRO (4 GPUs):      32 GB       32 GB      128 GB      192 GB each
ZeRO Stage 1:          32 GB       32 GB      32 GB       96 GB each
ZeRO Stage 2:          32 GB       8 GB       32 GB       72 GB each
ZeRO Stage 3:          8 GB        8 GB       32 GB       48 GB each
```

### 3D Hybrid Parallelism

```
┌─────────────────────────────────────────────┐
│              Data Parallel Group             │
│  ┌─────────────────┐  ┌─────────────────┐   │
│  │ Pipeline Stage 0│  │ Pipeline Stage 0│   │
│  │ ┌─────┬─────┐   │  │ ┌─────┬─────┐   │   │
│  │ │TP 0 │TP 1 │   │  │ │TP 0 │TP 1 │   │   │
│  │ │GPU0 │GPU1 │   │  │ │GPU4 │GPU5 │   │   │
│  │ └─────┴─────┘   │  │ └─────┴─────┘   │   │
│  │ Pipeline Stage 1│  │ Pipeline Stage 1│   │
│  │ ┌─────┬─────┐   │  │ ┌─────┬─────┐   │   │
│  │ │TP 0 │TP 1 │   │  │ │TP 0 │TP 1 │   │   │
│  │ │GPU2 │GPU3 │   │  │ │GPU6 │GPU7 │   │   │
│  │ └─────┴─────┘   │  │ └─────┴─────┘   │   │
│  └─────────────────┘  └─────────────────┘   │
│       Node 0                Node 1           │
└─────────────────────────────────────────────┘
```

## Academic References

| Paper | Key Contribution |
|-------|-----------------|
| Dean & Ghemawat (2004) | MapReduce data distribution |
| Zaharia et al. (2012) | RDD lineage-based fault tolerance |
| Huang et al. (2019) | GPipe pipeline parallelism |
| Rajbhandari et al. (2020) | ZeRO optimizer partitioning |
| Narayanan et al. (2021) | Megatron-LM 3D parallelism |

## API Reference

```python
class ShardManager:
    def shard_data(dataset, num_shards, method) -> list
    def shard_model(model, strategy, node_specs) -> dict
    def create_pipeline_schedule(num_stages, num_micro_batches) -> list
    def apply_zero_partitioning(optimizer_states, gradients, parameters, stage) -> dict
    def compute_placement(workload, cluster_topology) -> list[ShardPlacement]
    async def rebalance(current_loads) -> list[tuple]
    async def migrate_shard(shard_id, from_node, to_node) -> bool
    def get_balance_score() -> float
    def get_communication_cost() -> dict
```

## Related Components

- [ConsensusEngine](Phase-42-Consensus-Engine) — agreement on shard assignments
- [FaultDetector](Phase-42-Fault-Detector) — trigger rebalancing on node failure
- [CheckpointManager](Phase-42-Checkpoint-Manager) — checkpoint shard state
- [InfrastructureOrchestrator](Phase-42-Infrastructure-Orchestrator) — workload scheduling
- [DataPartitioner](Phase-38-Data-Partitioner) — federated data splitting patterns

## Links

- **Issue**: [#842](https://github.com/web3guru888/asi-build/issues/842)
- **Show & Tell**: [#848](https://github.com/web3guru888/asi-build/discussions/848)
- **Q&A**: [#849](https://github.com/web3guru888/asi-build/discussions/849)
- **Planning**: [#840](https://github.com/web3guru888/asi-build/discussions/840)
