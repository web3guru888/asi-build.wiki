# Phase 32.2 — TaskAllocator

## Overview

The **TaskAllocator** implements dynamic task decomposition and assignment across agent collectives using HTN planning, contract-net protocol, and market-based allocation. It considers agent capabilities, load, dependencies, and cost-benefit trade-offs for optimal assignment.

**Issue**: [#676](https://github.com/web3guru888/asi-build/issues/676) | **Planning**: [#674](https://github.com/web3guru888/asi-build/discussions/674)

## Architecture

```
TaskAllocator
├── HTNDecomposer              — Hierarchical task decomposition
│   ├── MethodLibrary          — Registered decomposition methods
│   ├── PartialOrderPlanner    — Interleaved partial-order plans
│   └── DecompositionCache     — Memoized decomposition results
├── ContractNetManager         — Smith (1980) CNP implementation
│   ├── TaskAnnouncer          — CFP broadcast
│   ├── BidCollector           — Timed bid collection
│   ├── BidEvaluator           — Multi-criteria bid ranking
│   └── ContractAwarder        — Winner notification + loser rejection
├── AuctionEngine              — Market-based allocation
│   ├── VCGMechanism           — Incentive-compatible payments
│   ├── CombinatorialSolver    — Winner determination (ILP)
│   └── BundleOptimizer        — Multi-task bundle auctions
├── CapabilityMatcher          — Semantic skill matching
│   ├── OntologyReasoner       — Skill taxonomy traversal
│   └── SimilarityScorer       — Fuzzy capability matching
├── LoadBalancer               — Workload management
│   ├── WorkStealer            — Idle agent task stealing
│   ├── TaskMigrator           — Live task reassignment
│   └── FailureHandler         — Agent failure recovery
└── DependencyTracker          — Inter-task dependency management
    ├── DAGBuilder             — Dependency graph construction
    ├── TopologicalSorter      — Execution ordering
    └── ConstraintEnforcer     — Flow/sharing/fit constraints
```

## API Reference

### Core Classes

| Class | Description |
|-------|-------------|
| `TaskAllocator` | Main allocation facade |
| `TaskSpec` | Task specification with capabilities & constraints |
| `AgentCapability` | Agent skill/capacity profile |
| `Bid` | Agent bid on task |
| `TaskAssignment` | Final agent-to-task mapping |
| `DecompositionNode` | HTN decomposition tree node |

### Key Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `decompose` | `(task, depth) -> DecompositionNode` | HTN recursive decomposition |
| `announce_task` | `async (task) -> str` | Broadcast CFP |
| `collect_bids` | `async (task_id, timeout) -> List[Bid]` | Collect contractor bids |
| `evaluate_bids` | `(bids, policy) -> Bid` | Rank and select best bid |
| `award_contract` | `async (bid) -> TaskAssignment` | Award contract to winner |
| `run_auction` | `async (tasks, agents) -> List[TaskAssignment]` | VCG auction |
| `rebalance` | `async () -> List[TaskAssignment]` | Rebalance agent loads |
| `handle_agent_failure` | `async (agent_id) -> List[TaskAssignment]` | Recover from failure |
| `match_score` | `(task, agent) -> float` | Capability match score |
| `topological_order` | `(tasks) -> List[TaskSpec]` | Dependency-aware ordering |

## Configuration

```yaml
task_allocator:
  decomposition:
    max_depth: 5
    cache_size: 1000
  contract_net:
    bid_timeout: 5.0           # seconds
    max_retries: 3
    evaluation_policy: "cost"  # "cost" | "time" | "quality" | "weighted"
  auction:
    mechanism: "vcg"
    bundle_max_size: 5
    solver_timeout: 10.0
  load_balancing:
    check_interval: 5.0
    utilization_target: 0.75
    variance_threshold: 0.15
    heartbeat_interval: 2.0
  capability_matching:
    similarity_threshold: 0.7
    use_ontology: true
```

## Integration Guide

### With AgentCommunicator (32.1)
```python
allocator = TaskAllocator(communicator)
# Register agents
allocator.register_agent(AgentCapability(
    agent_id="worker-01",
    skills=frozenset({"nlp", "classification"}),
    capacity=1.0
))
# Decompose and allocate
tree = allocator.decompose(TaskSpec(task_id="t1", goal="analyze_corpus", ...))
primitives = allocator.get_primitive_tasks(tree)
assignments = await allocator.run_auction(primitives, available_agents)
```

## Testing

```bash
pytest tests/collaboration/test_task_allocator.py -v
pytest tests/collaboration/test_task_allocator.py -k "test_htn_decomposition"
pytest tests/collaboration/test_task_allocator.py -k "test_contract_net"
pytest tests/collaboration/test_task_allocator.py -k "test_vcg_incentive_compatible"
pytest tests/collaboration/test_task_allocator.py -k "test_load_balancing"
```

## References

- Smith (1980) — The Contract Net Protocol
- Malone & Crowston (1994) — The Interdisciplinary Study of Coordination
- Shoham & Leyton-Brown (2009) — Multiagent Systems, Ch. 10-11
- Erol, Hendler & Nau (1994) — HTN Planning
- Dias et al. (2006) — Market-Based Multirobot Coordination
