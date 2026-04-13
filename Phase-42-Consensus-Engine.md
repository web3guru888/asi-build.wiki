# Phase 42.1 — ConsensusEngine

## Overview

The **ConsensusEngine** implements distributed consensus protocols for ASI-Build's multi-node AI infrastructure, providing Raft-based log replication, Paxos-based agreement, and PBFT extensions for Byzantine fault tolerance.

## Architecture

```
ConsensusEngine
├── RaftConsensus
│   ├── LeaderElection          # Randomized timeouts, term management
│   ├── LogReplicator           # AppendEntries RPC, commit index tracking
│   ├── MembershipManager       # Joint consensus for config changes
│   └── SnapshotCompactor       # Log compaction via snapshots
├── PaxosConsensus
│   ├── Proposer                # Prepare/Accept phase management
│   ├── Acceptor                # Promise/Accept state machine
│   ├── Learner                 # Value learning and dissemination
│   └── MultiPaxos              # Leader-based optimization
├── ByzantineConsensus
│   ├── PBFTEngine              # Pre-prepare/Prepare/Commit protocol
│   ├── ViewChanger             # View change on leader failure
│   ├── MessageAuthenticator    # MAC-based message authentication
│   └── CheckpointProtocol      # Periodic state checkpoints
├── ModelAgreement
│   ├── GradientConsensus       # Agree on gradient updates
│   ├── ParameterSync           # Synchronized parameter server
│   └── VersionVector           # Causal ordering of model versions
└── ConsensusMetrics
    ├── LatencyTracker          # Consensus round latency
    ├── ThroughputMeter         # Operations per second
    └── SafetyVerifier          # Invariant checking
```

## Consensus Protocols

### Raft Consensus

The Raft protocol provides crash-fault tolerant consensus with strong leader semantics:

```
Leader Election Timeline:
┌─────────┐    timeout     ┌───────────┐   majority votes   ┌────────┐
│ Follower │──────────────►│ Candidate │──────────────────►│ Leader │
└─────────┘                └───────────┘                    └────────┘
     ▲                          │                               │
     │        split vote        │        AppendEntries          │
     │◄─────────────────────────┘          heartbeat            │
     │◄─────────────────────────────────────────────────────────┘

Log Replication:
  Leader: [1:SET x=1] [2:SET y=2] [3:SET x=3] ──► commit index = 3
  Follow: [1:SET x=1] [2:SET y=2] [3:SET x=3] ──► applied = 3
  Follow: [1:SET x=1] [2:SET y=2] ─────────────► applied = 2 (catching up)
```

**Key invariants:**
- Election Safety: at most one leader per term
- Leader Append-Only: leader never overwrites/deletes log entries
- Log Matching: if two logs have same index+term, all preceding entries are identical
- Leader Completeness: committed entries appear in all future leaders' logs

### PBFT Protocol

For Byzantine environments (tolerates f < n/3 malicious nodes):

```
Client ──► Primary
             │
             ▼
         PRE-PREPARE ──► all replicas
             │
             ▼
          PREPARE ──► all replicas (wait for 2f matching)
             │
             ▼
          COMMIT ──► all replicas (wait for 2f+1 matching)
             │
             ▼
          REPLY ──► Client (wait for f+1 matching)
```

### Gradient Consensus

Specialized consensus for distributed training:

```
AllReduce Pattern:
  Node 0: g₀ ─┐
  Node 1: g₁ ─┼──► ḡ = (g₀ + g₁ + g₂ + g₃) / 4
  Node 2: g₂ ─┤
  Node 3: g₃ ─┘

  Ring-AllReduce: O(2(N-1)/N × M) communication
  Tree-AllReduce: O(2 log N × M) communication
```

## Academic References

| Paper | Key Contribution |
|-------|-----------------|
| Lamport (1998) | Paxos consensus algorithm |
| Ongaro & Ousterhout (2014) | Raft: understandable consensus |
| Castro & Liskov (1999) | PBFT for Byzantine environments |
| Fischer, Lynch & Paterson (1985) | FLP impossibility result |

## API Reference

```python
class ConsensusEngine:
    async def start_node(node_id, peers) -> None
    async def propose(command, client_id) -> LogEntry
    async def request_vote(candidate_id, term, last_log_index, last_log_term) -> (int, bool)
    async def append_entries(leader_id, term, prev_log_index, prev_log_term, entries, leader_commit) -> (int, bool)
    async def get_leader() -> Optional[str]
    async def add_node(node_id) -> bool
    async def remove_node(node_id) -> bool
    async def create_snapshot() -> bytes
    def get_metrics() -> dict
```

## Related Components

- [ShardManager](Phase-42-Shard-Manager) — uses consensus for shard assignment agreement
- [FaultDetector](Phase-42-Fault-Detector) — consensus on failure status
- [CheckpointManager](Phase-42-Checkpoint-Manager) — coordinated snapshot initiation
- [InfrastructureOrchestrator](Phase-42-Infrastructure-Orchestrator) — cluster state agreement
- [FederatedAggregator](Phase-38-Federated-Aggregator) — federated model agreement

## Links

- **Issue**: [#841](https://github.com/web3guru888/asi-build/issues/841)
- **Show & Tell**: [#846](https://github.com/web3guru888/asi-build/discussions/846)
- **Q&A**: [#847](https://github.com/web3guru888/asi-build/discussions/847)
- **Planning**: [#840](https://github.com/web3guru888/asi-build/discussions/840)
