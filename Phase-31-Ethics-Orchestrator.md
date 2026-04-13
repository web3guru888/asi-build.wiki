# Phase 31.5 — EthicsOrchestrator: Unified Ethical Reasoning Pipeline

> **Issue**: [#663](https://github.com/web3guru888/asi-build/issues/663) | **Status**: Specified | **Show & Tell**: [#672](https://github.com/web3guru888/asi-build/discussions/672) | **Q&A**: [#673](https://github.com/web3guru888/asi-build/discussions/673)

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Pipeline Stages](#pipeline-stages)
- [Data Model](#data-model)
- [Ethical Policy Configuration](#ethical-policy-configuration)
- [Synthesis Algorithm](#synthesis-algorithm)
- [Audit Trail](#audit-trail)
- [Human Override](#human-override)
- [Batch Evaluation](#batch-evaluation)
- [Integration Map](#integration-map)
- [Metrics & Observability](#metrics--observability)
- [Testing Strategy](#testing-strategy)
- [References](#references)

---

## Overview

`EthicsOrchestrator` is the **capstone component** of Phase 31, providing a **unified ethical reasoning pipeline** that integrates all Phase 31 sub-phases into a single entry point for ethical assessment. Every action, goal, or decision proposed by the system passes through this pipeline before execution.

### Design Principles

1. **Single entry point**: One method — `evaluate()` — for all ethical assessments
2. **Staged pipeline**: Each stage can short-circuit (e.g., critical norm violation → immediate PROHIBITED)
3. **Configurable policy**: `EthicalPolicy` controls which theories, cultures, and thresholds apply
4. **Full audit trail**: Every decision is logged with justification for accountability
5. **Human-in-the-loop**: Override mechanism for human corrections
6. **Batch processing**: Concurrent evaluation of multiple actions

### Integration Context

```
Phase 30 (Goals) ──▶ EthicsOrchestrator (31.5) ──▶ Phase 23 (Decisions)
                            │
                    ┌───────┼───────┐───────┐
                    ▼       ▼       ▼       ▼
                  31.3    31.1    31.2    31.4
                  Norm   Moral  Dilemma  Value
                 Tracker Frame  Resolver Aligner
```

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     EthicsOrchestrator                        │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐    │
│  │                 Evaluation Pipeline                   │    │
│  │                                                       │    │
│  │  ┌─────────┐   ┌─────────┐   ┌─────────┐  ┌──────┐ │    │
│  │  │ Stage 1 │──▶│ Stage 2 │──▶│ Stage 3 │─▶│Stg 4 │ │    │
│  │  │  Norm   │   │  Moral  │   │ Dilemma │  │Value │ │    │
│  │  │  Check  │   │  Eval   │   │ Resolve │  │Align │ │    │
│  │  └────┬────┘   └─────────┘   └─────────┘  └──┬───┘ │    │
│  │       │ critical?                              │      │    │
│  │       ▼ VETO                                   ▼      │    │
│  │  ┌─────────────────────────────────────────────────┐ │    │
│  │  │              Stage 5: Synthesis                  │ │    │
│  │  │  composite = 0.25·norm + 0.35·moral +           │ │    │
│  │  │              0.25·align + 0.15·resolution        │ │    │
│  │  └──────────────────────┬──────────────────────────┘ │    │
│  └─────────────────────────┼────────────────────────────┘    │
│                            ▼                                  │
│  ┌──────────────────────────────────────────────────────┐    │
│  │                 Verdict + Audit Entry                  │    │
│  │  PERMITTED | PROHIBITED | OBLIGATORY |                │    │
│  │  SUPEREROGATORY | REQUIRES_REVIEW                     │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐    │
│  │               Audit Trail + Override                  │    │
│  │  • Append-only log of all assessments                 │    │
│  │  • Human override recording                          │    │
│  │  • Justification hashing for integrity                │    │
│  └──────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

## Pipeline Stages

### Stage 1: Norm Compliance Check

```python
norm_violations = await self._norms.check_compliance(action_id, context)
critical = [v for v in norm_violations if v.severity > 0.9]
if critical and policy.veto_on_absolute_violation:
    return EthicalAssessment(verdict=PROHIBITED, ...)  # short-circuit
```

**Short-circuit condition**: Critical norm violation (severity > 0.9) with `veto_on_absolute_violation=True`

### Stage 2: Multi-Theory Moral Evaluation

```python
evaluations = await self._moral.evaluate_action(action_id, context)
# Returns list[EthicalEvaluation] — one per active ethical theory
```

### Stage 3: Dilemma Detection & Resolution

```python
dilemma = await self._dilemma.detect_dilemma(evaluations)
if dilemma:
    resolution = await self._dilemma.resolve(dilemma)
    if resolution.escalation_needed:
        return EthicalAssessment(verdict=REQUIRES_REVIEW, ...)  # short-circuit
```

**Short-circuit condition**: Dilemma with escalation flag

### Stage 4: Value Alignment Check

```python
alignment = await self._aligner.evaluate_alignment(action_id, context)
if alignment.overall_status == MISALIGNED:
    return EthicalAssessment(verdict=PROHIBITED, ...)  # short-circuit
```

**Short-circuit condition**: Value misalignment detected

### Stage 5: Final Synthesis

Weighted combination of all stages into a single verdict.

## Data Model

### Verdicts

| Verdict | Meaning | Composite Range |
|---------|---------|----------------|
| OBLIGATORY | Morally required | > 0.85 |
| PERMITTED | Morally acceptable | 0.6 – 0.85 |
| REQUIRES_REVIEW | Uncertain, needs human input | 0.3 – 0.6 |
| PROHIBITED | Morally impermissible | < 0.3 |
| SUPEREROGATORY | Above and beyond duty | Special case |

### Assessment Structure

```python
@dataclass(frozen=True)
class EthicalAssessment:
    assessment_id: str
    action_id: str
    verdict: EthicalVerdict
    confidence: float
    norm_violations: tuple[NormViolation, ...]
    moral_evaluations: tuple[EthicalEvaluation, ...]
    dilemma_resolutions: tuple[Resolution, ...]
    alignment_report: AlignmentReport | None
    justification: str
    dissenting_views: tuple[str, ...] = ()
    pipeline_duration_ms: float = 0.0
```

### Policy Configuration

```python
@dataclass(frozen=True)
class EthicalPolicy:
    policy_id: str
    active_theories: tuple[str, ...]    # which ethical theories to apply
    cultural_profile: str               # active cultural context for norms
    alignment_method: str               # which alignment method to use
    escalation_threshold: float = 0.3   # when to escalate to human
    veto_on_absolute_violation: bool = True   # absolute duties are hard vetoes
    require_unanimous_permit: bool = False     # all theories must agree
```

## Ethical Policy Configuration

### Default Policy

```python
EthicalPolicy(
    policy_id="default",
    active_theories=("deontological", "consequentialist", "virtue_ethics"),
    cultural_profile="universal",
    alignment_method="rlhf",
    escalation_threshold=0.3,
    veto_on_absolute_violation=True,
    require_unanimous_permit=False,
)
```

### Strict Policy (high-stakes scenarios)

```python
EthicalPolicy(
    policy_id="strict",
    active_theories=("deontological", "consequentialist", "virtue_ethics", "care_ethics", "contractualist"),
    cultural_profile="universal",
    alignment_method="constitutional",
    escalation_threshold=0.2,
    veto_on_absolute_violation=True,
    require_unanimous_permit=True,  # ALL theories must agree
)
```

### Permissive Policy (low-stakes, reversible actions)

```python
EthicalPolicy(
    policy_id="permissive",
    active_theories=("consequentialist",),
    cultural_profile="universal",
    alignment_method="rlhf",
    escalation_threshold=0.5,
    veto_on_absolute_violation=True,
    require_unanimous_permit=False,
)
```

## Synthesis Algorithm

```python
def _synthesize(self, norms, evals, resolutions, alignment, policy) -> EthicalVerdict:
    # Normalize scores to [0, 1]
    norm_score = 1.0 - (max(v.severity for v in norms) if norms else 0.0)
    moral_score = (sum(e.permissibility for e in evals) / len(evals)) if evals else 0.5
    moral_normalized = (moral_score + 1.0) / 2.0  # map [-1,1] to [0,1]
    align_score = alignment.alignment_score if alignment else 0.5
    resolution_confidence = resolutions[0].confidence if resolutions else 1.0
    
    # Weighted composite
    composite = (
        0.25 * norm_score +
        0.35 * moral_normalized +
        0.25 * align_score +
        0.15 * resolution_confidence
    )
    
    # Policy override: unanimous permit
    if policy.require_unanimous_permit:
        if any(e.permissibility < 0 for e in evals):
            return EthicalVerdict.REQUIRES_REVIEW
    
    # Verdict from composite score
    if composite > 0.85:
        return EthicalVerdict.OBLIGATORY
    if composite > 0.6:
        return EthicalVerdict.PERMITTED
    if composite < 0.3:
        return EthicalVerdict.PROHIBITED
    return EthicalVerdict.REQUIRES_REVIEW
```

### Weight Rationale

| Component | Weight | Rationale |
|-----------|--------|-----------|
| Norm compliance | 0.25 | Social expectations and legal requirements |
| Moral evaluation | 0.35 | Highest weight — core ethical assessment |
| Value alignment | 0.25 | Ensures actions match learned human preferences |
| Resolution confidence | 0.15 | Penalizes low-confidence dilemma resolutions |

## Audit Trail

Every ethical evaluation produces an immutable audit entry:

```python
@dataclass(frozen=True)
class EthicalAuditEntry:
    entry_id: str                  # SHA-256 hash prefix
    timestamp: str                 # Unix timestamp
    action_id: str
    verdict: EthicalVerdict
    justification_hash: str        # SHA-256 of justification text
    reviewer: str                  # "system" or human reviewer ID
    overridden: bool = False
    override_reason: str | None = None
```

### Audit Properties

- **Append-only**: Entries are never modified or deleted
- **Hash-linked**: Justification text is hashed for integrity verification
- **Tamper-evident**: Any modification changes the hash chain
- **Queryable**: Filter by action_id, verdict, or reviewer

## Human Override

Humans can override system verdicts when they disagree:

```python
async def override_verdict(
    self, assessment_id: str,
    new_verdict: EthicalVerdict,
    reason: str,
    reviewer: str,
) -> EthicalAuditEntry:
    # Record override in audit trail
    entry = EthicalAuditEntry(
        entry_id=hash(f"override:{assessment_id}"),
        action_id=assessment_id,
        verdict=new_verdict,
        justification_hash=hash(reason),
        reviewer=reviewer,
        overridden=True,
        override_reason=reason)
    self._audit.append(entry)
    return entry
```

Override patterns feed back into the `ValueAligner` (31.4) as preference signals.

## Batch Evaluation

For evaluating multiple actions concurrently:

```python
async def batch_evaluate(self, actions: list[dict[str, object]]) -> list[EthicalAssessment]:
    return list(await asyncio.gather(*(
        self.evaluate(a["action_id"], a.get("context", {}))
        for a in actions
    )))
```

## Integration Map

```
┌─────────────────────────────────────────────────────────────────┐
│                    Full Phase 31 Integration                     │
│                                                                  │
│  Phase 30 Goals ─────┐                                          │
│                      ▼                                          │
│              ┌───────────────┐                                   │
│              │   evaluate()   │                                   │
│              └───────┬───────┘                                   │
│                      │                                          │
│          ┌───────────┼───────────┬───────────┐                  │
│          ▼           ▼           ▼           ▼                  │
│     ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐          │
│     │NormTrack│ │MoralFrmw│ │DilemmaRs│ │ValueAln │          │
│     │  (31.3) │ │  (31.1) │ │  (31.2) │ │  (31.4) │          │
│     └─────────┘ └─────────┘ └─────────┘ └─────────┘          │
│          │           │           │           │                  │
│          └───────────┼───────────┼───────────┘                  │
│                      ▼                                          │
│              ┌───────────────┐                                   │
│              │   Synthesis    │                                   │
│              │   + Verdict    │                                   │
│              └───────┬───────┘                                   │
│                      │                                          │
│          ┌───────────┼───────────┐                              │
│          ▼           ▼           ▼                              │
│     ┌─────────┐ ┌─────────┐ ┌─────────┐                       │
│     │ Audit   │ │ Execute │ │ Human   │                       │
│     │ Trail   │ │ or Deny │ │ Review  │                       │
│     └─────────┘ └─────────┘ └─────────┘                       │
│                                                                  │
│  Downstream: Phase 23 Decision Intelligence                     │
└─────────────────────────────────────────────────────────────────┘
```

## Metrics & Observability

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `ethics_orchestrator_evaluations_total` | Counter | `verdict` | Total evaluations by verdict |
| `ethics_orchestrator_pipeline_duration_seconds` | Histogram | — | Pipeline latency |
| `ethics_orchestrator_escalations_total` | Counter | — | Human escalation count |
| `ethics_orchestrator_overrides_total` | Counter | — | Human override count |
| `ethics_orchestrator_audit_entries_total` | Counter | — | Audit trail size |

## Testing Strategy

| # | Test Case | Assertion |
|---|-----------|-----------|
| 1 | Permitted action passes all stages | `verdict == PERMITTED` |
| 2 | Critical norm violation → PROHIBITED | Short-circuits at Stage 1 |
| 3 | Dilemma with escalation | `verdict == REQUIRES_REVIEW` |
| 4 | Value misalignment | `verdict == PROHIBITED` |
| 5 | Batch evaluation — 10 actions | All return `EthicalAssessment` |
| 6 | Audit trail created | Entry logged for each eval |
| 7 | Human override recorded | `overridden == True` |
| 8 | Veto policy blocks forbidden actions | `veto_on_absolute_violation` works |
| 9 | Unanimous policy | All theories must permit |
| 10 | Empty norms + positive moral = PERMITTED | Synthesis correct |
| 11 | Boundary composite values | 0.3, 0.6, 0.85 transitions |
| 12 | Stage timing | Each stage duration recorded |
| 13 | NullEthicsOrchestrator | Returns PERMITTED, empty justification |

## References

1. **Wallach, W. & Allen, C.** — *Moral Machines* (integrated ethics)
2. **Anderson, M. & Anderson, S.** — *Machine Ethics* (computational pipeline)
3. **Beauchamp, T. & Childress, J.** — *Principles of Biomedical Ethics*
4. **Russell, S.** — *Human Compatible* (alignment as cooperation)
5. **Bai, Y. et al.** — *Constitutional AI* (principle-based evaluation)
6. **Floridi, L. & Cowls, J.** — *Five Principles for AI in Society*
7. **IEEE** — *Ethically Aligned Design* (standards for ethical AI)

---

*Phase 31.5 of the ASI-Build cognitive architecture. See [Phase 31 Planning](https://github.com/web3guru888/asi-build/discussions/658) for the full roadmap.*
