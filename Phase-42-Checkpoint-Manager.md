# Phase 42.4 — CheckpointManager

## Overview

The **CheckpointManager** implements distributed checkpointing and recovery for fault-tolerant AI training, using the Chandy-Lamport algorithm for consistent distributed snapshots combined with write-ahead logging for durability.

## Architecture

```
CheckpointManager
├── SnapshotProtocol
│   ├── ChandyLamportExecutor    # Marker-based consistent cut
│   ├── ConsistentCutValidator   # Verify snapshot consistency
│   ├── ChannelStateRecorder     # Capture in-flight messages
│   └── SnapshotCoordinator      # Coordinate across nodes
├── WriteAheadLog
│   ├── WALWriter                # Sequential log writing
│   ├── WALReader                # Log replay for recovery
│   ├── LogSegmentManager        # Log segmentation and rotation
│   └── LogCompactor             # Remove pre-checkpoint entries
├── CheckpointStorage
│   ├── LocalCheckpointer        # Local disk storage
│   ├── DistributedCheckpointer  # S3/GCS/HDFS storage
│   ├── IncrementalCheckpointer  # Delta-based checkpoints
│   └── CompressionEngine        # LZ4/Zstd compression
├── RecoveryManager
│   ├── RollbackExecutor         # Roll back to checkpoint
│   ├── ForwardRecovery          # Replay WAL after checkpoint
│   ├── PartialRecovery          # Single-node recovery
│   └── ConsistencyVerifier      # Post-recovery validation
├── ActivationCheckpointer
│   ├── SelectiveRecompute       # Recompute vs store trade-off
│   ├── MemoryBudgetManager      # Memory/recomputation balance
│   └── GradientCheckpointer     # Gradient checkpoint for backward
└── CheckpointMetrics
    ├── CheckpointDuration        # Creation time
    ├── RecoveryTime              # Recovery time
    ├── StorageOverhead           # Storage usage
    └── CheckpointFrequency       # Optimal interval tracking
```

## Chandy-Lamport Algorithm

### Protocol

```
Step 1: Initiator saves local state, sends MARKER on all outgoing channels
Step 2: On receiving MARKER on channel Cᵢⱼ:
        - If first MARKER received: save local state, send MARKER on all channels
          Start recording messages on all channels except Cᵢⱼ
        - If already recorded: stop recording on Cᵢⱼ (channel state = recorded msgs)

Timeline Example (3 nodes, 3 channels):

Node A ──MARKER──► Node B ──MARKER──► Node C
  │                  │                   │
  ▼                  ▼                   ▼
Save Sₐ           Save S_B            Save S_C
  │                  │                   │
  │   record C_BA    │   record C_CB    │
  │◄─── msg m1 ─────│                   │
  │◄─── MARKER ─────│                   │
  │   C_BA = {m1}    │◄─── MARKER ──────│
  │                  │   C_CB = {}       │
                                        
Global Snapshot = {Sₐ, S_B, S_C, C_BA={m1}, C_CB={}, ...}
```

### Consistency Guarantee

The snapshot represents a **consistent cut**: no message appears as received without being sent.

```
Consistent Cut:              Inconsistent Cut:
  A: ────●─────────|         A: ────●─────────|
         │send      cut              │send      cut
  B: ──────────●───|         B: ──────●────────|
               recv                   recv
  ✓ send before cut,         ✗ recv in cut but
    recv before cut            send after cut
```

## Write-Ahead Logging

```
WAL Structure:
┌──────────────────────────────────────────────────┐
│ Segment 0 (64 MB)                                │
│ [LSN=0: step=100, grad_update, Δw₁]             │
│ [LSN=1: step=100, grad_update, Δw₂]             │
│ [LSN=2: step=101, grad_update, Δw₁]             │
│ [LSN=3: CHECKPOINT_MARKER, ckpt_id=ckpt_005]    │
│ ...                                              │
├──────────────────────────────────────────────────┤
│ Segment 1 (64 MB)                                │
│ [LSN=1000: step=200, grad_update, Δw₁]          │
│ ...                                              │
└──────────────────────────────────────────────────┘

Recovery:
1. Load latest checkpoint (ckpt_005, step=100)
2. Replay WAL from LSN=4 onwards
3. Apply all updates sequentially
4. State = consistent as of last WAL entry
```

## Incremental Checkpointing

```
Full Checkpoint (ckpt_000):
  All parameters: [W₁, W₂, W₃, ..., W₁₀₀]
  Size: 10 GB

Delta Checkpoint (ckpt_001, parent=ckpt_000):
  Changed parameters only: [W₃, W₁₅, W₄₂]
  Size: 0.3 GB (97% reduction)

Delta Checkpoint (ckpt_002, parent=ckpt_001):
  Changed: [W₁, W₃, W₈₈]
  Size: 0.3 GB

Recovery from ckpt_002:
  1. Load ckpt_000 (full)
  2. Apply ckpt_001 deltas
  3. Apply ckpt_002 deltas
  4. Total load: 10.6 GB (vs 30 GB for 3 full checkpoints)
```

## Activation Checkpointing

```
Forward Pass Memory Comparison:

Without activation checkpointing:
  Layer 1: ████ (store activation a₁)
  Layer 2: ████████ (store a₁, a₂)
  Layer 3: ████████████ (store a₁, a₂, a₃)
  Layer 4: ████████████████ (store a₁, a₂, a₃, a₄)
  Peak: O(L) activations stored

With activation checkpointing (checkpoint every 2 layers):
  Layer 1: ██ (store checkpoint c₁)
  Layer 2: ████ (store c₁, compute a₂)
  Layer 3: ██ (store checkpoint c₃, free a₂)
  Layer 4: ████ (store c₁, c₃, compute a₄)
  Peak: O(√L) activations stored
  Cost: ~33% more computation (recompute during backward)
```

## Academic References

| Paper | Key Contribution |
|-------|-----------------|
| Chandy & Lamport (1985) | Consistent distributed snapshots |
| Elnozahy et al. (2002) | Rollback-recovery protocols survey |
| Mohan et al. (1992) | ARIES write-ahead logging |
| Plank et al. (1995) | Checkpoint interval optimization |

## API Reference

```python
class CheckpointManager:
    async def initiate_snapshot(initiator_id) -> CheckpointMetadata
    async def receive_marker(sender_id, snapshot_id) -> None
    async def save_checkpoint(state, step, type) -> CheckpointMetadata
    async def load_checkpoint(checkpoint_id) -> dict
    async def rollback(checkpoint_id) -> bool
    async def forward_recover(checkpoint_id) -> dict
    def write_wal_entry(entry) -> int
    def replay_wal(from_pos, to_pos=None) -> list
    def enable_activation_checkpointing(model, budget_mb) -> Any
    async def cleanup_old_checkpoints() -> int
    def get_metrics() -> dict
```

## Related Components

- [ConsensusEngine](Phase-42-Consensus-Engine) — coordinate snapshot initiation
- [ShardManager](Phase-42-Shard-Manager) — checkpoint shard states
- [FaultDetector](Phase-42-Fault-Detector) — trigger recovery on failure
- [InfrastructureOrchestrator](Phase-42-Infrastructure-Orchestrator) — job state persistence

## Links

- **Issue**: [#844](https://github.com/web3guru888/asi-build/issues/844)
- **Show & Tell**: [#852](https://github.com/web3guru888/asi-build/discussions/852)
- **Q&A**: [#853](https://github.com/web3guru888/asi-build/discussions/853)
- **Planning**: [#840](https://github.com/web3guru888/asi-build/discussions/840)
