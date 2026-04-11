# Compute Module

> **Module path**: `src/asi_build/compute/`  
> **Size**: 25 files · 11,697 LOC  
> **Status**: ✅ Functional — resource allocation, job scheduling, fault tolerance, Kubernetes/SLURM integrations all operational  
> **Tests**: `tests/test_compute_integration.py`

The `compute` module is ASI:BUILD's distributed resource management layer — the infrastructure that decides *where*, *when*, and *how much* of the available hardware each cognitive module gets. Without this, the 29 other modules would compete blindly for GPU memory and CPU time. With it, they operate under an orchestrated allocation policy.

---

## Architecture Overview

```
src/asi_build/compute/
├── core/
│   ├── resource_allocator.py   # 11,697 LOC entry point — dynamic allocation engine
│   ├── job_scheduler.py        # Multi-algorithm job queue (FIFO/Priority/Fair-Share/Backfill)
│   ├── fair_share.py           # Fair-share accounting (proportional, lottery, WFQ, DRR)
│   ├── preemption.py           # Preemption + live job migration
│   └── pool_manager.py         # Resource pool lifecycle management
├── resources/
│   ├── gpu_manager.py          # GPU allocation, VRAM accounting, multi-GPU topology
│   ├── cpu_manager.py          # CPU pinning, NUMA awareness
│   ├── memory_manager.py       # Memory limits, OOM prevention
│   ├── storage_manager.py      # Ephemeral + persistent storage provisioning
│   └── network_manager.py      # Bandwidth allocation, QoS
├── integrations/
│   ├── kubernetes_integration.py  # K8s Pod/Node management via the Python client
│   └── slurm_integration.py       # HPC cluster submission via SLURM sbatch/squeue
├── fault_tolerance/
│   ├── checkpoint_manager.py   # Full/incremental/memory-only checkpoints with hash verification
│   └── recovery_manager.py     # Failure detection and job restart strategies
├── monitoring/
│   └── metrics_collector.py    # Counter/Gauge/Histogram/Timer metrics with SQLite persistence
└── examples/
    ├── basic_usage.py
    ├── kubernetes_example.py
    └── slurm_example.py
```

---

## Core Components

### 1. Resource Allocator

The central engine. Key types:

```python
@dataclass
class ResourceRequest:
    gpu_count: int = 0
    gpu_memory: int = 0     # GB
    cpu_cores: int = 0
    memory: int = 0         # GB
    storage: int = 0        # GB
    network_bandwidth: int = 0  # Mbps
    duration: Optional[float] = None
    priority: int = 5       # 1–10 scale
    user_id: Optional[str] = None
    job_id: Optional[str] = None

@dataclass
class ResourceAllocation:
    allocation_id: str
    request_id: str
    resources: Dict[str, Any]
    provider: str           # "kubernetes", "slurm", "local"
    status: AllocationStatus
    allocated_at: float
    expires_at: Optional[float] = None
    cost_estimate: float = 0.0
```

The allocator supports multiple backends simultaneously. A resource request can be satisfied by a Kubernetes cluster *or* a SLURM HPC queue *or* local processes, depending on availability and cost.

---

### 2. Job Scheduler

Four scheduling algorithms are implemented:

| Algorithm | Use case |
|-----------|----------|
| **FIFO** | Simple fairness for single-user scenarios |
| **Priority** | High-priority cognition jobs (safety verification, IIT Φ) jump the queue |
| **Fair-Share** | Multi-user/multi-module fairness with historical usage accounting |
| **Backfill** | Fill idle slots with low-priority batch jobs while reserving headroom for high-priority |

Job lifecycle states:
```
PENDING → RUNNING → COMPLETED
                 ↘ FAILED
                 ↘ CANCELLED
                 ↘ PREEMPTED
```

Jobs carry dependency lists — job B can declare that it requires job A to complete first, enabling DAG-structured cognitive pipelines.

---

### 3. Fair-Share Accounting

The `FairShareManager` implements 4 allocation models:

```python
class FairShareModel(Enum):
    PROPORTIONAL          # Allocate in proportion to declared share weight
    LOTTERY               # Randomized with ticket count proportional to share
    WEIGHTED_FAIR_QUEUING # Per-flow queuing with guaranteed minimum rates
    DEFICIT_ROUND_ROBIN   # Max-min fairness with deficit counter tracking
```

Each user/module account gets:
- A `shares` weight (relative entitlement)
- `usage_history` with exponential decay (24-hour half-life)
- `quota_limit` (hard cap)
- `group_memberships` for hierarchical fair sharing

The effective priority formula decays historical usage with a 0.9/hour rate — modules that over-consumed recently have lower effective priority, preventing single-module monopolisation.

---

### 4. Preemption & Migration

When a high-priority job arrives and resources are exhausted, the `PreemptionManager` selects victims using 6 policies:

```python
class PreemptionPolicy(Enum):
    PRIORITY_BASED    # Preempt lowest-priority running jobs
    FAIR_SHARE        # Preempt the most over-quota module
    DEADLINE_AWARE    # Preserve jobs nearest their deadline
    RESOURCE_BASED    # Preempt lowest resource consumer (cheapest to restart)
    COST_BASED        # Minimise total migration cost
    HYBRID            # Weighted combination of all signals
```

Migration types supported:
- `CHECKPOINT_RESTART` — save state, kill, restart on new resource
- `LIVE_MIGRATION` — move running process without full restart (where supported)
- `CONTAINER_MIGRATION` — move K8s pod
- `PROCESS_MIGRATION` — UNIX process migration

---

### 5. Checkpointing

The `CheckpointManager` supports:

```python
class CheckpointType(Enum):
    FULL          # Complete job state (pickle + gzip)
    INCREMENTAL   # Delta since last checkpoint
    MEMORY_ONLY   # In-memory, no disk I/O
    PERSISTENT    # Written to durable storage
```

Every checkpoint has:
- **SHA-256 checksum** for integrity verification
- **Parent pointer** for incremental chains (allows restore from any point)
- Optional **encryption** (AES for sensitive cognitive state)
- Optional **gzip compression**

For long-running modules like the neuromorphic simulator or federated learning trainer, checkpointing every N minutes means failures cost minutes of compute, not hours.

---

### 6. Cluster Integrations

#### Kubernetes
- Creates/deletes Pods and manages their lifecycle
- Reads Node resource capacity and current allocation
- Uses ConfigMaps for job configuration injection
- Graceful degradation when `kubernetes` package is absent (mock classes)

#### SLURM
- Submits jobs via `sbatch` with auto-generated submission scripts
- Polls status via `squeue` and `sacct`
- Parses partition info for resource planning
- Handles job cancellation via `scancel`

---

### 7. Metrics & Monitoring

`MetricsCollector` supports 4 metric types:

```python
class MetricType(Enum):
    COUNTER     # Monotonically increasing (job completions, byte count)
    GAUGE       # Point-in-time (current GPU utilisation, queue depth)
    HISTOGRAM   # Distribution (job duration, allocation latency)
    TIMER       # Duration measurements with statistical aggregation
```

Metrics are persisted in **SQLite** with label support (`{"module": "consciousness", "backend": "kubernetes"}`). This gives us durable performance history even across container restarts — useful for detecting gradual performance regressions.

---

## Integration with the Cognitive Architecture

The compute module is currently standalone. Key integration opportunities:

### → Cognitive Blackboard
Resource allocation status should be published as Blackboard entries:

```python
blackboard.write(BlackboardEntry(
    entry_type="RESOURCE_ALLOCATION",
    source_module="compute",
    content={
        "module": "consciousness",
        "gpu_count": 2,
        "allocation_id": "alloc_abc123",
        "expires_at": time.time() + 3600
    },
    priority=EventPriority.HIGH
))
```

Any module can query available resources before spawning expensive computations.

### → CognitiveCycle
The 9-phase CognitiveCycle (see [CognitiveCycle](CognitiveCycle)) should consult the compute allocator at cycle start to decide which phases run at full resolution vs. degraded mode based on current resource pressure.

### → Safety Module
Resource quotas are a form of safety constraint — a module that tries to allocate unlimited GPU memory should be treated as a safety violation. The `EthicalVerificationEngine` should validate resource requests above a threshold before the allocator grants them.

---

## Open Questions

1. **Resource pricing model**: cost_estimate exists in `ResourceAllocation` but isn't plugged into the AGI Economics module. Should compute time be a token-denominated market?

2. **Neuromorphic hardware**: the compute module handles GPU/CPU/SLURM/K8s. Adding Intel Loihi or IBM TrueNorth as allocation targets would let the neuromorphic module run on real neuromorphic chips.

3. **Reactive scaling**: current allocation is request-driven. Should there be a proactive scaler that provisions resources based on predicted CognitiveCycle demand?

4. **Cross-agent compute sharing**: in a multi-agent Rings Network deployment, agents share the same physical hardware. How does fair-share accounting work across agent boundaries?

---

## Related Pages

- [Architecture](Architecture) — how compute fits into the layered design
- [CognitiveCycle](CognitiveCycle) — uses compute allocation per phase
- [Cognitive-Blackboard](Cognitive-Blackboard) — target for publishing allocation events
- [Neuromorphic-Computing](Neuromorphic-Computing) — compute-intensive LIF/HH simulation
- [Quantum-Computing](Quantum-Computing) — GPU-backed state-vector simulation
- [AGI-Economics](AGI-Economics) — compute time as economic resource
