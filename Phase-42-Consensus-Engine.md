# Phase 42.1 — ConsensusEngine

## Overview

The **ConsensusEngine** implements distributed consensus protocols for ASI-Build's fault-tolerant AI infrastructure. It provides Raft (Ongaro & Ousterhout 2014) for crash fault tolerance, PBFT (Castro & Liskov 1999) for Byzantine fault tolerance, and configurable consensus backends that ensure all nodes in the cluster agree on system state despite network partitions and node failures.

## Architecture

```
┌──────────────────────────────────────────────┐
│           ConsensusEngine                    │
│  ┌──────────────┐  ┌─────────────────┐       │
│  │ RaftConsensus │  │ PBFTConsensus   │       │
│  │ -leader_elect │  │ -pre_prepare    │       │
│  │ -log_replicate│  │ -prepare        │       │
│  │ -commit       │  │ -commit         │       │
│  └──────┬───────┘  └───────┬─────────┘       │
│         │                  │                  │
│  ┌──────┴──────────────────┴──────────┐      │
│  │       LogManager                   │      │
│  │  -append  -compact  -snapshot      │      │
│  └──────────────┬─────────────────────┘      │
│  ┌──────────────┴─────────────────────┐      │
│  │     MembershipManager              │      │
│  │  -add_node  -remove_node  -reconfig│      │
│  └────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## Consensus Protocols

| Protocol | Fault Model | Tolerance | Rounds | Message Complexity |
|----------|-----------|-----------|--------|-------------------|
| Raft | Crash (CFT) | f < n/2 | 2 (append+commit) | O(n) per entry |
| PBFT | Byzantine (BFT) | f < n/3 | 3 (pre-prepare, prepare, commit) | O(n²) |
| HotStuff | Byzantine (BFT) | f < n/3 | 3 (linear) | O(n) |
| Paxos | Crash (CFT) | f < n/2 | 2 (prepare+accept) | O(n) |

## Raft State Machine

| State | Behavior | Transition |
|-------|---------|-----------|
| Follower | Responds to RPCs, resets election timer | Timeout → Candidate |
| Candidate | Requests votes, increments term | Majority → Leader |
| Leader | Sends heartbeats, replicates log | Higher term → Follower |

## API Summary

```python
class ConsensusEngineProtocol(Protocol):
    async def propose(entry, config) -> ConsensusResult
    async def get_leader() -> NodeId
    async def get_committed_log() -> list[LogEntry]
    async def add_node(node_id, address) -> MembershipChange
    async def remove_node(node_id) -> MembershipChange
    async def snapshot() -> Snapshot
    async def restore(snapshot) -> None
    async def get_status() -> ConsensusStatus
```

## Configuration

```python
@dataclass(frozen=True)
class ConsensusConfig:
    protocol: str = "raft"            # raft | pbft | hotstuff | paxos
    election_timeout_ms: int = 300    # Raft election timeout range [300, 500]
    heartbeat_interval_ms: int = 100
    max_log_entries: int = 100000
    snapshot_threshold: int = 10000
    batch_size: int = 100             # entries per AppendEntries
    pipeline_enabled: bool = True
    pre_vote: bool = True             # Raft PreVote extension
    quorum_size: int = 0              # 0 = auto (majority)
```

## Integration Points

- **Phase 42.2 ShardManager** — consensus per shard
- **Phase 42.3 FaultDetector** — failure detection triggers leader election
- **Phase 42.5 InfrastructureOrchestrator** — cluster-wide consensus coordination

## References

- Ongaro & Ousterhout (2014) — *In Search of an Understandable Consensus Algorithm* (Raft)
- Castro & Liskov (1999) — *Practical Byzantine Fault Tolerance* (PBFT)
- Yin et al. (2019) — *HotStuff: BFT Consensus with Linearity and Responsiveness*
- Lamport (1998) — *The Part-Time Parliament* (Paxos)

## Related

- Issue: [#841](https://github.com/web3guru888/asi-build/issues/841)
- Show & Tell: [#846](https://github.com/web3guru888/asi-build/discussions/846)
- Q&A: [#847](https://github.com/web3guru888/asi-build/discussions/847)
- Planning: [#840](https://github.com/web3guru888/asi-build/discussions/840)
