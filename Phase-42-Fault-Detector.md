# Phase 42.3 — FaultDetector

## Overview

The **FaultDetector** implements comprehensive health monitoring and failure detection for distributed AI infrastructure using the φ-accrual failure detector model, gossip-based dissemination, and causal root cause analysis.

## Architecture

```
FaultDetector
├── HeartbeatManager
│   ├── HeartbeatSender          # Periodic heartbeat emission
│   ├── HeartbeatReceiver        # Heartbeat collection and timestamping
│   ├── AdaptiveInterval         # Dynamic heartbeat frequency
│   └── GossipDisseminator       # Gossip-based failure information spread
├── PhiAccrualDetector
│   ├── ArrivalWindow            # Sliding window of heartbeat inter-arrivals
│   ├── PhiCalculator            # φ suspicion level computation
│   ├── ThresholdManager         # Configurable φ thresholds
│   └── SuspicionAccumulator     # Cumulative suspicion tracking
├── AnomalyDetector
│   ├── LatencyAnalyzer          # Response time anomaly detection
│   ├── ResourceMonitor          # CPU/GPU/memory/disk anomaly tracking
│   ├── GradientHealthChecker    # NaN/Inf/exploding gradient detection
│   ├── ThroughputAnalyzer       # Ops/sec deviation detection
│   └── StatisticalDetector      # Z-score and IQR-based detection
├── RootCauseAnalyzer
│   ├── CausalGraphBuilder       # Causal dependency graph of failures
│   ├── CorrelationEngine        # Correlate concurrent anomalies
│   ├── TimelineReconstructor    # Temporal ordering of events
│   └── RemediationSuggester     # Recovery action suggestions
└── DetectorMetrics
    ├── DetectionLatency          # Time from failure to detection
    ├── FalsePositiveRate         # Incorrectly suspected nodes
    └── AccuracyTracker           # Overall detector quality
```

## φ-Accrual Failure Detector

### Theory

Unlike binary failure detectors (alive/dead), the φ-accrual detector outputs a continuous **suspicion level** φ:

```
φ = -log₁₀(1 - F(Δt))

Where:
  Δt = time since last heartbeat
  F(Δt) = CDF of heartbeat inter-arrival distribution

φ interpretation:
  φ = 1  →  10% chance of incorrect suspicion
  φ = 2  →  1% chance of incorrect suspicion
  φ = 3  →  0.1% chance
  φ = 8  →  0.000001% chance (typical threshold for "suspected")
  φ = 16 →  effectively certain failure ("convicted")
```

### Adaptive Behavior

```
Normal network (low jitter):
  Inter-arrival times: [100, 102, 98, 101, 99] ms
  σ = 1.5 ms
  φ rises quickly when heartbeat is late → fast detection

Noisy network (high jitter):
  Inter-arrival times: [80, 120, 90, 130, 100] ms  
  σ = 20 ms
  φ rises slowly → fewer false positives

Timeline:
  ──●──●──●──●──●────────────────●──●──●──
  heartbeats     missed beats   recovery
                  φ: 1→3→6→9→12
                     ▲ suspected
```

## Gossip-Based Dissemination

```
Round 1: Node A detects failure of Node X
  A → B: "X suspected (φ=12)"
  A → D: "X suspected (φ=12)"

Round 2: B and D forward
  B → C: "X suspected"
  D → E: "X suspected"

Round 3: All nodes know
  Convergence in O(log N) rounds with fanout k

SWIM Protocol Integration:
  1. Ping target directly
  2. If no ack: ask k random nodes to ping target (indirect)
  3. If still no ack: suspect target
  4. After timeout: declare failed
```

## Anomaly Detection

### Gradient Health Monitoring

```
Per-step checks:
  ┌────────────────────────────────────────┐
  │ Gradient Norms (Layer N)               │
  │  ║█████████║  normal range             │
  │  ║█████████║                           │
  │  ║█████████████████║  ← spike detected │
  │  ║█████████║  back to normal           │
  │  ║█████████║                           │
  │  ║         ║  ← NaN detected! ALERT    │
  └────────────────────────────────────────┘

Detection rules:
  - NaN/Inf: immediate alert (zero tolerance)
  - Norm > 100× mean: exploding gradient warning
  - Norm < 0.001× mean: vanishing gradient warning
  - Z-score > 3: statistical anomaly flag
```

## Root Cause Analysis

```
Cascading Failure Example:
  
  GPU OOM on Node 2 ──► Training stall
       │                      │
       ▼                      ▼
  Heartbeat timeout      Gradient timeout
       │                      │
       ▼                      ▼
  Node 2 suspected       Node 3 suspected (false!)
  
  Root Cause Analysis:
  1. Build causal graph from event timeline
  2. Identify GPU OOM as root cause (earliest event)
  3. Node 3 suspicion is correlated, not independent
  4. Remediation: restart Node 2, clear Node 3 suspicion
```

## Academic References

| Paper | Key Contribution |
|-------|-----------------|
| Hayashibara et al. (2004) | φ-accrual failure detector |
| Chandra & Toueg (1996) | Failure detector theory |
| Van Renesse et al. (1998) | Gossip-based failure detection |
| Chen, Toueg & Aguilera (2002) | Failure detection quality metrics |

## API Reference

```python
class FaultDetector:
    async def start_monitoring(node_id, peers) -> None
    async def send_heartbeat(metadata=None) -> None
    def compute_phi(node_id) -> float
    def get_health(node_id) -> HealthReport
    def get_cluster_health() -> dict[str, HealthReport]
    async def detect_anomalies(metrics) -> list[str]
    async def analyze_root_cause(failure_events) -> dict
    def register_failure_callback(callback) -> None
    def get_detection_metrics() -> dict
```

## Related Components

- [ConsensusEngine](Phase-42-Consensus-Engine) — consensus on failure status
- [ShardManager](Phase-42-Shard-Manager) — trigger rebalancing on failure
- [CheckpointManager](Phase-42-Checkpoint-Manager) — trigger recovery on failure
- [InfrastructureOrchestrator](Phase-42-Infrastructure-Orchestrator) — failure-driven orchestration
- [CausalGraphBuilder](Phase-40-Causal-Graph-Builder) — causal root cause analysis

## Links

- **Issue**: [#843](https://github.com/web3guru888/asi-build/issues/843)
- **Show & Tell**: [#850](https://github.com/web3guru888/asi-build/discussions/850)
- **Q&A**: [#851](https://github.com/web3guru888/asi-build/discussions/851)
- **Planning**: [#840](https://github.com/web3guru888/asi-build/discussions/840)
