# Phase 42.1 — ConsensusEngine

## Overview

The **ConsensusEngine** implements distributed consensus protocols for coordinating AI infrastructure nodes, including Raft (Ongaro & Ousterhout 2014), PBFT (Castro & Liskov 1999), and Byzantine fault-tolerant variants for adversarial environments.

## Architecture

```
┌──────────────────────────────────────────────┐
│           ConsensusEngine                    │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ RaftConsensus    │  │ PBFTConsensus   │   │
│  │ -leader_election │  │ -pre_prepare    │   │
│  │ -log_replication │  │ -prepare        │   │
│  │ -commit          │  │ -commit         │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     MembershipManager              │      │
│  │  -node_join / node_leave           │      │
│  │  -configuration_change             │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## References

- Ongaro & Ousterhout, "In Search of an Understandable Consensus Algorithm" (ATC 2014)
- Castro & Liskov, "Practical Byzantine Fault Tolerance" (OSDI 1999)
- Lamport, "Paxos Made Simple" (ACM SIGACT News 2001)
