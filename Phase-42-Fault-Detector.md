# Phase 42.3 — FaultDetector

## Overview

The **FaultDetector** implements distributed failure detection for ASI-Build's infrastructure layer. It provides heartbeat-based monitoring, the φ accrual failure detector (Hayashibara et al. 2004) for adaptive suspicion levels, and gossip-based dissemination of failure information, enabling timely detection of node crashes, network partitions, and degraded performance.

## Architecture

```
┌──────────────────────────────────────────────┐
│            FaultDetector                     │
│  ┌──────────────┐  ┌─────────────────┐       │
│  │ HeartbeatMon. │  │ PhiAccrual      │       │
│  │ -periodic     │  │ -arrival_window │       │
│  │ -adaptive     │  │ -phi_threshold  │       │
│  │ -tcp/udp      │  │ -distribution   │       │
│  └──────┬───────┘  └───────┬─────────┘       │
│         │                  │                  │
│  ┌──────┴──────────────────┴──────────┐      │
│  │       GossipDisseminator           │      │
│  │  -swim  -push_pull  -random_probe  │      │
│  └──────────────┬─────────────────────┘      │
│  ┌──────────────┴─────────────────────┐      │
│  │     PartitionDetector              │      │
│  │  -split_brain  -quorum_check       │      │
│  │  -network_analysis                 │      │
│  └────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## Detection Methods

| Method | Accuracy | Latency | Scalability | Reference |
|--------|---------|---------|------------|-----------|
| Fixed Timeout | Low | Fixed | O(n) | Classic |
| φ Accrual | High | Adaptive | O(n) | Hayashibara et al. (2004) |
| SWIM | High | O(log n) dissemination | O(n log n) | Das et al. (2002) |
| SWIM+Lifeguard | Very high | Adaptive | O(n log n) | Hashicorp (2017) |
| Hierarchical | High | Low (delegated) | O(√n) | van Renesse et al. (1998) |

## φ Accrual Failure Detector

| Parameter | Description | Typical Value |
|-----------|-----------|---------------|
| φ threshold | Suspicion level for failure declaration | 8.0 |
| Window size | Number of heartbeat intervals to track | 1000 |
| Min std dev | Floor for standard deviation estimate | 100 ms |
| Acceptable pause | Max heartbeat delay before concern | 500 ms |

## Failure Types

| Type | Detection | Recovery |
|------|----------|----------|
| Crash | Heartbeat timeout / φ threshold | Restart + rejoin |
| Network partition | Quorum loss / split-brain | Merge + reconcile |
| Byzantine | Inconsistent responses | Isolation + replace |
| Performance degradation | Latency spike detection | Load redistribution |
| Disk failure | I/O error monitoring | Replica promotion |

## API Summary

```python
class FaultDetectorProtocol(Protocol):
    async def start_monitoring(node_ids, config) -> None
    async def report_heartbeat(node_id) -> None
    async def get_suspicion_level(node_id) -> float
    async def is_alive(node_id) -> bool
    async def get_failed_nodes() -> list[NodeId]
    async def detect_partition() -> PartitionInfo
    async def register_failure_callback(callback) -> None
    async def get_cluster_health() -> ClusterHealth
```

## Configuration

```python
@dataclass(frozen=True)
class FaultDetectorConfig:
    method: str = "phi_accrual"       # fixed_timeout | phi_accrual | swim
    heartbeat_interval_ms: int = 1000
    phi_threshold: float = 8.0
    window_size: int = 1000
    min_std_dev_ms: float = 100.0
    fixed_timeout_ms: int = 5000
    gossip_interval_ms: int = 200     # SWIM gossip period
    indirect_probes: int = 3          # SWIM indirect ping count
    suspicion_multiplier: int = 5     # SWIM suspicion timeout multiplier
    partition_check_interval_ms: int = 5000
```

## Integration Points

- **Phase 42.1 ConsensusEngine** — triggers leader re-election on failure
- **Phase 42.2 ShardManager** — shard reassignment on node failure
- **Phase 42.5 InfrastructureOrchestrator** — cluster health monitoring

## References

- Hayashibara et al. (2004) — *The φ Accrual Failure Detector*
- Das et al. (2002) — *SWIM: Scalable Weakly-consistent Infection-style Process Group Membership*
- van Renesse et al. (1998) — *Gossip-Based Protocols for Large-Scale Distributed Systems*
- Chandra & Toueg (1996) — *Unreliable Failure Detectors for Reliable Distributed Systems*

## Related

- Issue: [#843](https://github.com/web3guru888/asi-build/issues/843)
- Show & Tell: [#850](https://github.com/web3guru888/asi-build/discussions/850)
- Q&A: [#851](https://github.com/web3guru888/asi-build/discussions/851)
- Planning: [#840](https://github.com/web3guru888/asi-build/discussions/840)
