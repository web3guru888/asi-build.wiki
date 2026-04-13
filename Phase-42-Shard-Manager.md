# Phase 42.2 — ShardManager

## Overview

The **ShardManager** handles data and model partitioning across distributed nodes in ASI-Build's infrastructure. It implements consistent hashing for balanced shard distribution, automatic rebalancing when nodes join or leave, and supports both data-parallel and model-parallel sharding strategies for large-scale AI workloads.

## Architecture

```
┌──────────────────────────────────────────────┐
│            ShardManager                      │
│  ┌──────────────┐  ┌─────────────────┐       │
│  │ ConsistentHash│  │ ShardAllocator  │       │
│  │ -ring         │  │ -round_robin    │       │
│  │ -virtual_nodes│  │ -load_balanced  │       │
│  │ -jump_hash    │  │ -locality_aware │       │
│  └──────┬───────┘  └───────┬─────────┘       │
│         │                  │                  │
│  ┌──────┴──────────────────┴──────────┐      │
│  │       RebalanceEngine              │      │
│  │  -minimal_movement  -gradual       │      │
│  │  -priority_based  -copy_on_write   │      │
│  └──────────────┬─────────────────────┘      │
│  ┌──────────────┴─────────────────────┐      │
│  │     ShardMonitor                   │      │
│  │  -size_tracking  -hotspot_detect   │      │
│  │  -split_merge  -health_check      │      │
│  └────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## Sharding Strategies

| Strategy | Granularity | Use Case | Consistency |
|----------|-----------|----------|-------------|
| Hash-based | Key-level | Uniform distribution | Strong (per-shard) |
| Range-based | Key ranges | Ordered scans | Strong (per-range) |
| Data-parallel | Dataset split | Training data partitioning | Eventual |
| Model-parallel | Layer/tensor split | Large model distribution | Strong |
| Pipeline-parallel | Stage-based | Sequential model layers | Strong |
| Expert-parallel | MoE expert split | Mixture of experts | Per-expert |

## Consistent Hashing

| Method | Virtual Nodes | Rebalance Cost | Balance |
|--------|-------------|----------------|---------|
| Ring Hash | 150 per node | O(K/N) | Good |
| Jump Hash | N/A (algorithmic) | O(K/N) | Excellent |
| Rendezvous Hash | N/A (HRW) | O(K/N) | Good |
| Maglev | Lookup table | O(K/N) | Excellent |

## API Summary

```python
class ShardManagerProtocol(Protocol):
    async def create_shards(data, num_shards, config) -> ShardMap
    async def get_shard(key) -> ShardId
    async def add_node(node_id, config) -> RebalanceResult
    async def remove_node(node_id, config) -> RebalanceResult
    async def rebalance(config) -> RebalanceResult
    async def split_shard(shard_id) -> tuple[ShardId, ShardId]
    async def merge_shards(shard_a, shard_b) -> ShardId
    async def get_shard_stats() -> ShardStatistics
```

## Configuration

```python
@dataclass(frozen=True)
class ShardConfig:
    strategy: str = "hash"            # hash | range | data_parallel | model_parallel | pipeline
    num_shards: int = 16
    replication_factor: int = 3
    hash_method: str = "consistent_ring"  # consistent_ring | jump | rendezvous | maglev
    virtual_nodes: int = 150
    rebalance_threshold: float = 0.2  # max load imbalance ratio
    auto_split: bool = True
    split_threshold_mb: int = 1024
    gradual_rebalance: bool = True
    max_concurrent_moves: int = 4
```

## Integration Points

- **Phase 42.1 ConsensusEngine** — shard metadata consensus
- **Phase 42.3 FaultDetector** — shard health monitoring
- **Phase 42.5 InfrastructureOrchestrator** — shard lifecycle management

## References

- Karger et al. (1997) — *Consistent Hashing and Random Trees*
- DeCandia et al. (2007) — *Dynamo: Amazon's Highly Available Key-value Store*
- Dean & Ghemawat (2008) — *MapReduce: Simplified Data Processing on Large Clusters*
- Shoeybi et al. (2020) — *Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism*

## Related

- Issue: [#842](https://github.com/web3guru888/asi-build/issues/842)
- Show & Tell: [#848](https://github.com/web3guru888/asi-build/discussions/848)
- Q&A: [#849](https://github.com/web3guru888/asi-build/discussions/849)
- Planning: [#840](https://github.com/web3guru888/asi-build/discussions/840)
