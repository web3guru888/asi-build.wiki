# Phase 42.4 — CheckpointManager

## Overview

The **CheckpointManager** implements distributed checkpointing for AI workload fault tolerance, including Chandy-Lamport global snapshots (1985), incremental checkpointing, and asynchronous checkpoint-restart protocols.

## Architecture

```
┌──────────────────────────────────────────────┐
│         CheckpointManager                    │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ ChandyLamport    │  │ IncrementalCkpt │   │
│  │ -marker_protocol │  │ -delta_capture  │   │
│  │ -channel_record  │  │ -diff_compress  │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     CheckpointStorage              │      │
│  │  -distributed_fs_backend           │      │
│  │  -versioned_snapshots              │      │
│  │  -garbage_collection               │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## References

- Chandy & Lamport, "Distributed Snapshots" (ACM TOCS 1985)
- Elnozahy et al., "A Survey of Rollback-Recovery Protocols" (ACM Computing Surveys 2002)
