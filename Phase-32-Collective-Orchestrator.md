# Phase 32.5 — CollectiveOrchestrator

## Overview

The **CollectiveOrchestrator** is the Phase 32 capstone, integrating AgentCommunicator (32.1), TaskAllocator (32.2), ConsensusBuilder (32.3), and SwarmCoordinator (32.4) into a unified multi-agent collaboration pipeline. It provides adaptive coalition formation, collective intelligence measurement, and strategy selection for optimal coordination.

**Issue**: [#679](https://github.com/web3guru888/asi-build/issues/679) | **Planning**: [#674](https://github.com/web3guru888/asi-build/discussions/674) | **Predecessors**: [#675](https://github.com/web3guru888/asi-build/issues/675), [#676](https://github.com/web3guru888/asi-build/issues/676), [#677](https://github.com/web3guru888/asi-build/issues/677), [#678](https://github.com/web3guru888/asi-build/issues/678)

## Architecture

```
CollectiveOrchestrator
├── CoalitionFormer          — Dynamic team assembly
│   ├── CapabilityAnalyzer   — Team skill gap analysis
│   ├── ComplementarityScore — Agent synergy estimation
│   ├── ShapleyCalculator    — Credit attribution (exact + MC)
│   └── CoalitionOptimizer   — Optimal team composition search
├── PipelineManager          — 8-phase collaboration lifecycle
│   ├── FormationPhase       — Team assembly
│   ├── CommSetupPhase       — Channel establishment
│   ├── DecomposePhase       — HTN task breakdown
│   ├── AllocatePhase        — Contract-net/auction assignment
│   ├── ExecutePhase         — Parallel task execution
│   ├── ConsensusPhase       — Result agreement
│   ├── EvaluatePhase        — Quality & CI assessment
│   └── LearnPhase           — Collective improvement
├── StrategySelector         — Adaptive coordination mode
│   ├── ComplexityEstimator  — Task complexity scoring
│   ├── CommCostModel        — Communication overhead estimation
│   └── ModeDecisionTree     — Centralized/distributed/swarm choice
├── CIMetricsEngine          — Woolley et al. (2010) metrics
│   ├── SocialSensitivity    — Interpersonal perception
│   ├── TurnTakingEquality   — Conversation balance (Gini)
│   ├── CognitiveDiversity   — Approach variety measure
│   └── SynergyRatio         — Super-additivity detection
├── FaultHandler             — Resilience management
│   ├── FailureDetector      — Heartbeat-based detection
│   ├── GracefulDegrader     — Mode downgrade logic
│   └── PartitionHandler     — Network split recovery
└── CollectiveLearner        — Group-level learning
    ├── FederatedAggregator  — FedAvg/FedProx model merge
    ├── ReputationUpdater    — Performance-based scoring
    └── KnowledgeDistributor — Shared learning broadcast
```

## API Reference

### Core Classes

| Class | Description |
|-------|-------------|
| `CollectiveOrchestrator` | Main collaboration facade |
| `CollaborationRequest` | Goal + constraints specification |
| `CoalitionReport` | Team composition + Shapley values |
| `CIScorecard` | Collective intelligence metrics |
| `CollaborationResult` | Full collaboration output |
| `AgentProfile` | Agent capability/reputation profile |
| `CoordinationMode` | centralized / distributed / swarm / hybrid |
| `CollaborationPhase` | 8 pipeline phases enum |

### Key Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `collaborate` | `async (request) -> CollaborationResult` | Full pipeline |
| `form_coalition` | `(request, pool) -> CoalitionReport` | Team assembly |
| `select_coordination_mode` | `(request, size) -> CoordinationMode` | Strategy selection |
| `compute_ci_factor` | `(collective, individuals) -> float` | CI measurement |
| `measure_social_sensitivity` | `(log) -> float` | Woolley factor |
| `handle_agent_failure` | `async (agent_id, coalition_id) -> None` | Fault recovery |
| `aggregate_learning` | `(updates) -> Any` | Federated aggregation |
| `update_reputation` | `(agent_id, perf) -> None` | Reputation update |

## Configuration

```yaml
collective_orchestrator:
  coalition:
    max_size: 20
    shapley_samples: 1000       # MC approximation samples
    complementarity_weight: 0.6
    reputation_weight: 0.4
  pipeline:
    timeout: 300                # seconds total
    parallel_execution: true
    skip_phases: []
  strategy:
    complexity_threshold_low: 0.3
    complexity_threshold_high: 0.7
    agent_count_swarm_min: 10
    comm_cost_weight: 0.3
  ci_metrics:
    window_size: 10             # collaboration rounds for averaging
    min_sample: 5
  fault_tolerance:
    max_failure_fraction: 0.3
    heartbeat_interval: 2.0
    partition_recovery: "rejoin"
  learning:
    aggregation: "fedavg"       # "fedavg" | "fedprox" | "scaffold"
    learning_rate: 0.01
    reputation_decay: 0.95
```

## Integration Guide

### Full Collaboration Pipeline
```python
orchestrator = CollectiveOrchestrator(
    communicator=agent_comm,
    allocator=task_alloc,
    consensus=consensus_builder,
    swarm=swarm_coord
)

request = CollaborationRequest(
    goal="Analyze and summarize 10,000 research papers",
    constraints={"domain": "AI safety"},
    deadline=3600,
    quality_threshold=0.9
)

result = await orchestrator.collaborate(request)
print(f"Quality: {result.quality:.2f}")
print(f"CI Factor: {result.ci_scorecard.ci_factor:.2f}")
print(f"Synergy: {result.ci_scorecard.synergy_ratio:.2f}")
for agent, sv in result.coalition.shapley_values.items():
    print(f"  {agent}: contribution={sv:.3f}")
```

## Testing

```bash
pytest tests/collaboration/test_collective_orchestrator.py -v
pytest tests/collaboration/test_collective_orchestrator.py -k "test_coalition_formation"
pytest tests/collaboration/test_collective_orchestrator.py -k "test_full_pipeline"
pytest tests/collaboration/test_collective_orchestrator.py -k "test_strategy_selection"
pytest tests/collaboration/test_collective_orchestrator.py -k "test_fault_tolerance"
pytest tests/collaboration/test_collective_orchestrator.py -k "test_ci_metrics"
```

## References

- Woolley, Chabris, Pentland et al. (2010) — Collective Intelligence Factor
- Durfee (1999) — Distributed Problem Solving and Planning
- Ferber (1999) — Multi-Agent Systems
- Shapley (1953) — A Value for n-Person Games
- McMahan et al. (2017) — Communication-Efficient Learning
- Rahwan et al. (2015) — Argumentation in AI
