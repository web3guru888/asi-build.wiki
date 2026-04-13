# Phase 42.4 — CheckpointManager

## Overview

The **CheckpointManager** provides distributed snapshotting and recovery capabilities for ASI-Build's fault-tolerant infrastructure. It implements the Chandy-Lamport algorithm (1985) for consistent distributed snapshots, incremental checkpointing for efficiency, and coordinated/uncoordinated checkpoint strategies with rollback recovery.

## Architecture

```
┌──────────────────────────────────────────────┐
│          CheckpointManager                   │
│  ┌──────────────┐  ┌─────────────────┐       │
│  │ ChandyLamport │  │ IncrementalCkpt │       │
│  │ -marker_msg   │  │ -delta_tracking │       │
│  │ -channel_state│  │ -dirty_pages    │       │
│  │ -global_snap  │  │ -compression    │       │
│  └──────┬───────┘  └───────┬─────────┘       │
│         │                  │                  │
│  ┌──────┴──────────────────┴──────────┐      │
│  │       RecoveryManager              │      │
│  │  -rollback  -roll_forward          │      │
│  │  -garbage_collection               │      │
│  └──────────────┬─────────────────────┘      │
│  ┌──────────────┴─────────────────────┐      │
│  │     CheckpointStorage              │      │
│  │  -local_disk  -distributed_fs      │      │
│  │  -object_store  -versioned         │      │
│  └────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## Checkpoint Strategies

| Strategy | Coordination | Overhead | Recovery Time | Consistency |
|----------|-------------|---------|--------------|-------------|
| Coordinated | Global barrier | High (blocking) | Fast (single rollback) | Strong |
| Chandy-Lamport | Marker-based | Low (non-blocking) | Fast | Consistent cut |
| Uncoordinated | None | Lowest | Slow (domino risk) | Eventual |
| Communication-induced | Piggybacked info | Low | Moderate | Z-path free |
| Incremental | Delta from previous | Very low | Moderate (chain) | Per-checkpoint |

## Checkpoint Components

| Component | Description | Storage |
|-----------|-----------|---------|
| Process state | Model weights, optimizer state, RNG state | Serialized tensor |
| Channel state | In-flight messages between nodes | Message queue snapshot |
| Metadata | Checkpoint ID, timestamp, dependency graph | JSON/protobuf |
| Delta | Changes since last checkpoint | Diff encoding |

## API Summary

```python
class CheckpointManagerProtocol(Protocol):
    async def checkpoint(config) -> CheckpointId
    async def checkpoint_incremental(base_id, config) -> CheckpointId
    async def initiate_distributed_snapshot(config) -> SnapshotId
    async def restore(checkpoint_id) -> RestoreResult
    async def rollback(target_checkpoint_id) -> RollbackResult
    async def list_checkpoints() -> list[CheckpointInfo]
    async def garbage_collect(keep_last_n, config) -> GCResult
    async def verify_checkpoint(checkpoint_id) -> VerificationResult
```

## Configuration

```python
@dataclass(frozen=True)
class CheckpointConfig:
    strategy: str = "chandy_lamport"  # coordinated | chandy_lamport | uncoordinated | incremental
    interval_s: float = 300.0         # checkpoint interval
    storage_backend: str = "local"    # local | distributed_fs | s3 | gcs
    storage_path: str = "/checkpoints"
    compression: str = "lz4"          # none | lz4 | zstd | gzip
    max_checkpoints: int = 10         # retained checkpoints
    incremental: bool = True
    verify_on_write: bool = True
    async_write: bool = True
    checkpoint_timeout_s: float = 120.0
```

## Integration Points

- **Phase 42.1 ConsensusEngine** — checkpoint of consensus log state
- **Phase 42.3 FaultDetector** — trigger checkpoint on impending failure
- **Phase 42.5 InfrastructureOrchestrator** — orchestrated checkpoint coordination

## References

- Chandy & Lamport (1985) — *Distributed Snapshots: Determining Global States of Distributed Systems*
- Elnozahy et al. (2002) — *A Survey of Rollback-Recovery Protocols in Message-Passing Systems*
- Rajachandrasekar et al. (2014) — *Efficient Checkpointing for Distributed Deep Learning*
- Mohan et al. (2021) — *CheckFreq: Frequent, Fine-Grained DNN Checkpointing*

## Related

- Issue: [#844](https://github.com/web3guru888/asi-build/issues/844)
- Show & Tell: [#852](https://github.com/web3guru888/asi-build/discussions/852)
- Q&A: [#853](https://github.com/web3guru888/asi-build/discussions/853)
- Planning: [#840](https://github.com/web3guru888/asi-build/discussions/840)
