# Phase 32.3 — ConsensusBuilder

## Overview

The **ConsensusBuilder** enables heterogeneous agent collectives to reach agreement through distributed consensus protocols (Raft, PBFT), argumentation frameworks, Delphi methods, and weighted voting. It handles conflicting preferences, incomplete information, and Byzantine faults.

**Issue**: [#677](https://github.com/web3guru888/asi-build/issues/677) | **Planning**: [#674](https://github.com/web3guru888/asi-build/discussions/674)

## Architecture

```
ConsensusBuilder
├── RaftEngine               — Crash-fault tolerant consensus
│   ├── LeaderElection       — Randomized timeout election
│   ├── LogReplication       — Append entries with commit
│   └── MembershipManager    — Dynamic cluster reconfiguration
├── PBFTEngine               — Byzantine fault tolerance
│   ├── PrePreparePhase      — Primary proposal
│   ├── PreparePhase         — 2f+1 prepare certificates
│   └── CommitPhase          — 2f+1 commit certificates
├── ArgumentationGraph       — Dung (1995) framework
│   ├── ArgumentStore        — Claim/evidence management
│   ├── AttackRelations      — Defeat/undercut links
│   ├── SupportRelations     — Evidential support links
│   └── ExtensionComputer    — Grounded/preferred/stable
├── DelphiManager            — Multi-round aggregation
│   ├── RoundController      — Anonymous collection & feedback
│   ├── OutlierDetector      — Divergent opinion flagging
│   └── ConvergenceChecker   — IQR/CV-based convergence
├── VotingBooth              — Multiple voting methods
│   ├── MajorityVote         — Simple/supermajority
│   ├── BordaCount           — Point-based ranking
│   ├── SchulzeMethod        — Strongest path winner
│   ├── RankedChoice         — Instant runoff
│   └── ApprovalVote         — Approval threshold
└── ConflictMediator         — Disagreement resolution
    ├── ConflictDetector     — Position divergence analysis
    ├── CompromiseFinder     — Middle-ground proposals
    └── EscalationManager    — Unresolvable conflict handling
```

## API Reference

### Core Classes

| Class | Description |
|-------|-------------|
| `ConsensusBuilder` | Main consensus facade |
| `ConsensusProposal` | Decision topic with options |
| `AgentPosition` | Agent preference/confidence |
| `Argument` | Claim with attack/support relations |
| `ConsensusOutcome` | Final decision with metrics |
| `RaftState` | Raft node state |

### Key Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `raft_elect_leader` | `async (peers) -> str` | Raft leader election |
| `pbft_propose` | `async (value, peers) -> ConsensusOutcome` | PBFT consensus |
| `add_argument` | `(arg) -> None` | Add argument to graph |
| `compute_grounded_extension` | `() -> FrozenSet[str]` | Grounded semantics |
| `run_delphi` | `async (proposal, max_rounds) -> ConsensusOutcome` | Delphi process |
| `schulze_method` | `(positions) -> str` | Schulze voting winner |
| `mediate` | `async (conflict, strategy) -> AgentPosition` | Conflict resolution |
| `krippendorff_alpha` | `(positions) -> float` | Agreement measurement |

## Configuration

```yaml
consensus_builder:
  default_protocol: "voting"
  raft:
    election_timeout_min: 150   # ms
    election_timeout_max: 300
    heartbeat_interval: 50
  pbft:
    view_change_timeout: 5000
    checkpoint_interval: 100
  argumentation:
    max_arguments: 10000
    semantics: ["grounded", "preferred"]
  delphi:
    max_rounds: 5
    convergence_threshold: 0.1
    anonymize: true
  voting:
    default_method: "schulze"
    quorum: 0.5
```

## Integration Guide

### With ConsensusBuilder + AgentCommunicator
```python
consensus = ConsensusBuilder("agent-01", communicator)
# Propose a decision
proposal = ConsensusProposal(
    topic="Select optimal algorithm",
    options=["ACO", "PSO", "genetic"],
    quorum=0.6
)
outcome = await consensus.run_delphi(proposal, max_rounds=3)
print(f"Decision: {outcome.decision} (alpha={outcome.agreement_level:.2f})")
```

## Testing

```bash
pytest tests/collaboration/test_consensus_builder.py -v
pytest tests/collaboration/test_consensus_builder.py -k "test_raft_election"
pytest tests/collaboration/test_consensus_builder.py -k "test_pbft_byzantine"
pytest tests/collaboration/test_consensus_builder.py -k "test_grounded_extension"
pytest tests/collaboration/test_consensus_builder.py -k "test_schulze_condorcet"
```

## References

- Olfati-Saber, Fax & Murray (2007) — Consensus in Networked Multi-Agent Systems
- Dung (1995) — On the Acceptability of Arguments
- Ongaro & Ousterhout (2014) — In Search of an Understandable Consensus Algorithm (Raft)
- Castro & Liskov (1999) — Practical Byzantine Fault Tolerance
- Dalkey & Helmer (1963) — Delphi Method
