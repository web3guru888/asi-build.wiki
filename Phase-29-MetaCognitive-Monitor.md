# Phase 29.3 — MetaCognitiveMonitor: Thinking Quality Assessment & Cognitive Bias Detection

> *"It is the mark of an educated mind to be able to entertain a thought without accepting it." — Aristotle, Nicomachean Ethics*

## Overview

The **MetaCognitiveMonitor** evaluates the quality of the system's own reasoning processes. While the IntrospectionEngine (29.2) observes *what* the system is thinking, the MetaCognitiveMonitor evaluates *how well* it is thinking. It detects cognitive biases, assesses calibration quality (do confidence levels match actual accuracy?), identifies reasoning fallacies, and generates composite ThinkingQualityReports that inform both the SelfModel (29.1) competence assessments and the ExecutiveController's (28.4) intervention decisions.

This component implements the **control** side of Nelson & Narens' (1990) metacognitive framework — using monitoring data from the IntrospectionEngine to assess thinking quality and recommend corrective actions.

## Theoretical Foundations

### Nelson & Narens Monitoring-Control Framework (1990)

Nelson and Narens distinguished between metacognitive **monitoring** (observing one's own cognition) and **control** (regulating cognition based on monitoring). The MetaCognitiveMonitor bridges both:

```
                    ┌─────────────────────┐
                    │     META LEVEL       │
                    │  MetaCognitiveMonitor│
                    │  (monitoring+control)│
                    └──────┬─────▲────────┘
                  Control  │     │ Monitoring
                  signals  │     │ data
                    ┌──────▼─────┴────────┐
                    │    OBJECT LEVEL      │
                    │  (reasoning modules) │
                    └─────────────────────┘
```

Key monitoring processes we implement:
- **Ease-of-learning (EOL)**: Pre-task difficulty estimation
- **Judgments of learning (JOL)**: Post-processing quality assessment
- **Feeling-of-knowing (FOK)**: Memory retrieval confidence calibration
- **Confidence calibration**: Do stated confidences match actual outcomes?

### Flavell's Metacognitive Framework (1979)

John Flavell categorized metacognition into **metacognitive knowledge** (what you know about cognition), **metacognitive experiences** (real-time awareness of cognitive states), and **metacognitive strategies** (deliberate regulation of cognition). Our implementation maps:

| Flavell Category | Implementation |
|------------------|----------------|
| Metacognitive knowledge | Bias taxonomy, fallacy catalog |
| Metacognitive experiences | Real-time quality signals from IntrospectionEngine |
| Metacognitive strategies | Corrective recommendations in ThinkingQualityReport |

### Fleming & Dolan — Neural Basis of Metacognitive Accuracy (2012)

Fleming and Dolan identified that metacognitive accuracy — the ability to correctly evaluate one's own performance — correlates with anterior prefrontal cortex gray matter volume and is dissociable from task performance itself. Key insight: **a system can be good at tasks but bad at knowing how good it is**, and vice versa.

Our MetaCognitiveMonitor implements metacognitive accuracy measurement by comparing:
- **Type 1 performance**: Actual task outcomes (from ReflectionCycle 16.5)
- **Type 2 metacognitive sensitivity**: Area under the Type 2 ROC curve — the ability of confidence ratings to discriminate correct from incorrect responses

### Kahneman's Cognitive Biases (2011)

Daniel Kahneman's work on cognitive biases in *Thinking, Fast and Slow* provides the taxonomy for bias detection. Our BiasType enum encodes the most computationally-relevant biases:

| Bias | Detection Method | Risk Level |
|------|-----------------|------------|
| Anchoring | First-seen value disproportionately influences final estimate | HIGH |
| Confirmation bias | Evidence search favors hypothesis-confirming data | CRITICAL |
| Availability heuristic | Recent/vivid events overweighted | MEDIUM |
| Overconfidence | Stated confidence systematically exceeds accuracy | HIGH |
| Sunk cost | Past investment influences future decisions | MEDIUM |
| Base rate neglect | Prior probabilities ignored in Bayesian updating | HIGH |
| Framing effect | Decision changes based on presentation, not content | MEDIUM |
| Dunning-Kruger | Low competence paired with high confidence | CRITICAL |

### Additional Theoretical Influences

- **Stanovich & West (2000)** — Individual differences in reasoning and the dual-process theory
- **Gigerenzer et al. (1991)** — Ecological rationality: when heuristics are adaptive vs. biased
- **Koriat (2007)** — The cue-utilization approach to metacognitive monitoring judgments

## Architecture

### Data Structures

#### BiasType & BiasDetection

```python
class BiasType(enum.Enum):
    """Taxonomy of detectable cognitive biases."""
    ANCHORING = "anchoring"
    CONFIRMATION = "confirmation"
    AVAILABILITY = "availability"
    OVERCONFIDENCE = "overconfidence"
    SUNK_COST = "sunk_cost"
    BASE_RATE_NEGLECT = "base_rate_neglect"
    FRAMING_EFFECT = "framing_effect"
    DUNNING_KRUGER = "dunning_kruger"
    RECENCY_BIAS = "recency_bias"
    BANDWAGON_EFFECT = "bandwagon_effect"
    STATUS_QUO_BIAS = "status_quo_bias"
    HINDSIGHT_BIAS = "hindsight_bias"

@dataclasses.dataclass(frozen=True)
class BiasDetection:
    """A detected instance of cognitive bias."""
    bias_type: BiasType
    severity: float                    # 0.0–1.0
    evidence: str                      # Description of detected pattern
    affected_decision_id: str | None   # Link to DecisionAuditTrail if applicable
    suggested_mitigation: str          # Recommended corrective action
    confidence_in_detection: float     # 0.0–1.0, meta-metacognitive confidence
    timestamp: datetime.datetime
```

#### CalibrationReport

```python
@dataclasses.dataclass(frozen=True)
class CalibrationBucket:
    """One bucket in a calibration analysis."""
    predicted_confidence: float        # Center of confidence bucket (e.g., 0.8)
    actual_accuracy: float             # Observed accuracy for predictions in this bucket
    sample_count: int                  # Number of predictions in this bucket
    deviation: float                   # predicted - actual (positive = overconfident)

@dataclasses.dataclass(frozen=True)
class CalibrationReport:
    """Comprehensive calibration analysis using Brier score decomposition."""
    timestamp: datetime.datetime
    brier_score: float                 # Lower is better: mean((predicted - actual)²)
    reliability: float                 # Calibration component of Brier decomposition
    resolution: float                  # Ability to separate positive/negative outcomes
    uncertainty: float                 # Base rate uncertainty
    buckets: tuple[CalibrationBucket, ...]
    overconfidence_tendency: float     # Mean positive deviation across buckets
    underconfidence_tendency: float    # Mean negative deviation across buckets
    sample_window: int                 # Number of predictions analyzed
```

#### ThinkingQualityReport

```python
@dataclasses.dataclass(frozen=True)
class ThinkingQualityReport:
    """Composite assessment of current thinking quality."""
    timestamp: datetime.datetime
    overall_score: float               # 0.0–1.0 composite quality score
    calibration: CalibrationReport     # Confidence calibration assessment
    biases_detected: tuple[BiasDetection, ...]
    reasoning_coherence: float         # 0.0–1.0, logical consistency of recent traces
    decision_quality: float            # 0.0–1.0, retrospective decision evaluation
    information_utilization: float     # 0.0–1.0, fraction of available info used
    metacognitive_sensitivity: float   # Type 2 AUROC — meta-accuracy
    recommendations: tuple[str, ...]   # Suggested improvements
    domain_scores: dict[str, float]    # Per-domain quality breakdown
```

### Protocol

```python
@runtime_checkable
class MetaCognitiveMonitor(Protocol):
    """Evaluates the quality of the system's reasoning processes."""

    async def assess_thinking_quality(self) -> ThinkingQualityReport:
        """Generate a comprehensive thinking quality assessment."""
        ...

    async def check_calibration(self, window_size: int = 1000) -> CalibrationReport:
        """Analyze confidence calibration over recent predictions."""
        ...

    async def detect_biases(self, trace_ids: tuple[str, ...] | None = None) -> tuple[BiasDetection, ...]:
        """Scan recent reasoning traces for cognitive biases."""
        ...

    async def evaluate_decision(self, decision_id: str) -> float:
        """Retrospectively evaluate a past decision. Returns quality score 0.0–1.0."""
        ...

    async def get_metacognitive_sensitivity(self) -> float:
        """Compute Type 2 AUROC — metacognitive accuracy metric."""
        ...

    async def recommend_corrections(self, biases: tuple[BiasDetection, ...]) -> tuple[str, ...]:
        """Generate corrective recommendations for detected biases."""
        ...

    async def get_domain_quality(self, domain: str) -> float:
        """Get thinking quality score for a specific domain."""
        ...
```

### Implementation: AdaptiveMetaCognitiveMonitor

#### Brier Score Calibration

The calibration analysis uses **Brier score decomposition** (Murphy, 1973):

```
Brier Score = Reliability - Resolution + Uncertainty

Reliability = (1/N) Σ nₖ(fₖ - ōₖ)²     [Lower is better calibrated]
Resolution  = (1/N) Σ nₖ(ōₖ - ō)²       [Higher means better discrimination]
Uncertainty = ō(1 - ō)                    [Base rate, not controllable]
```

Where:
- `fₖ` = mean predicted probability in bucket k
- `ōₖ` = observed frequency of positive outcomes in bucket k
- `nₖ` = number of predictions in bucket k
- `ō` = overall observed frequency

Predictions are bucketed into 10 equal-width bins (0.0–0.1, 0.1–0.2, ..., 0.9–1.0). A sliding window of the most recent `window_size` predictions (default 1000) is maintained in a deque.

#### Bias Detection Algorithms

Each bias type has a dedicated detection algorithm:

**Anchoring Detection**: Compare the distribution of final estimates against initial values. If the correlation between first-seen values and final outputs exceeds 0.7 (Pearson r) across a window of decisions where the initial value was arbitrary, flag anchoring.

**Confirmation Bias Detection**: Analyze IntrospectionEngine DecisionAuditTrails. For each decision, count evidence items that support vs. contradict the chosen option. If the ratio consistently exceeds 3:1 and contradicting evidence was available but not weighted, flag confirmation bias.

**Overconfidence Detection**: Direct from CalibrationReport — if `overconfidence_tendency > 0.15` (stated confidence exceeds accuracy by >15%), flag overconfidence.

**Dunning-Kruger Detection**: Cross-reference SelfModel competence assessments with actual performance from ReflectionCycle. If competence self-assessment is high (>0.8) but actual performance is low (<0.5), flag Dunning-Kruger. Conversely, if self-assessment is low but performance is high, flag imposter syndrome (inverse Dunning-Kruger).

**Recency Bias Detection**: Compare the weight given to recent vs. historical evidence in decision-making. If the EMA decay factor implicitly weights the last 10 observations more than the previous 100, flag recency bias.

**Sunk Cost Detection**: In sequential decision scenarios, check if the system continues investing in a failing strategy. If cumulative investment exceeds break-even by >50% and expected future return is negative, flag sunk cost.

#### ThinkingQualityReport Composite Scoring

The `overall_score` is computed as a weighted average:

```python
overall_score = (
    0.25 * calibration_score +          # From Brier score (inverted, normalized)
    0.20 * (1.0 - bias_severity) +      # Average severity of detected biases
    0.20 * reasoning_coherence +         # Logical consistency score
    0.15 * decision_quality +            # Retrospective evaluation average
    0.10 * information_utilization +     # Information usage fraction
    0.10 * metacognitive_sensitivity     # Type 2 AUROC
)
```

Where:
- `calibration_score = max(0, 1.0 - brier_score * 4)` — Brier score of 0.25 maps to 0.0
- `bias_severity = max(d.severity for d in biases_detected)` or 0.0 if none detected
- `reasoning_coherence` is computed by checking logical consistency across connected ThoughtSteps (no contradictions between premise and conclusion within a trace)

### NullMetaCognitiveMonitor

Returns `ThinkingQualityReport` with `overall_score=1.0`, empty bias detections, perfect calibration. Used in testing and when metacognitive overhead must be eliminated.

### Factory

```python
def make_metacognitive_monitor(
    *,
    introspection_engine: IntrospectionEngine | None = None,
    self_model: SelfModel | None = None,
    reflection_cycle: ReflectionCycle | None = None,
    calibration_window: int = 1000,
) -> MetaCognitiveMonitor:
    """Create a MetaCognitiveMonitor instance."""
    if introspection_engine is None:
        return NullMetaCognitiveMonitor()
    return AdaptiveMetaCognitiveMonitor(
        introspection_engine=introspection_engine,
        self_model=self_model,
        reflection_cycle=reflection_cycle,
        calibration_window=calibration_window,
    )
```

## Integration Points

| Source | Target | Data Flow |
|--------|--------|-----------|
| IntrospectionEngine (29.2) | MetaCognitiveMonitor | ThoughtTraces + DecisionAuditTrails for analysis |
| SelfModel (29.1) | MetaCognitiveMonitor | Competence self-assessments for Dunning-Kruger detection |
| ReflectionCycle (16.5) | MetaCognitiveMonitor | Actual performance outcomes for calibration |
| DecisionOrchestrator (23.5) | MetaCognitiveMonitor | Decision outcomes for retrospective evaluation |
| ExecutiveController (28.4) | MetaCognitiveMonitor | Receives bias alerts for intervention |
| ConsciousnessSimulator (29.4) | MetaCognitiveMonitor | Quality reports feed conscious awareness |
| SelfAwarenessOrchestrator (29.5) | MetaCognitiveMonitor | Pipeline coordination, report integration |

## Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `asi_metacognitive_thinking_quality` | Gauge | Current overall thinking quality score (0.0–1.0) |
| `asi_metacognitive_brier_score` | Gauge | Current Brier score for confidence calibration |
| `asi_metacognitive_biases_detected` | Counter | Total bias detections (labels: bias_type) |
| `asi_metacognitive_sensitivity_auroc` | Gauge | Type 2 AUROC — metacognitive accuracy |
| `asi_metacognitive_assessment_seconds` | Histogram | Time to generate a ThinkingQualityReport |

### PromQL Examples

```promql
# Thinking quality trend over 30 minutes
avg_over_time(asi_metacognitive_thinking_quality[30m])

# Most frequently detected bias type
topk(3, sum by (bias_type)(rate(asi_metacognitive_biases_detected[1h])))

# Calibration improvement over time
delta(asi_metacognitive_brier_score[1h])  # Negative = improving
```

## Testing Strategy

| # | Test Target | Description |
|---|------------|-------------|
| 1 | `test_brier_score_perfect_calibration` | Feed perfectly calibrated predictions, verify Brier ≈ 0.0 |
| 2 | `test_brier_score_overconfident` | Feed systematically overconfident predictions, verify high reliability |
| 3 | `test_anchoring_detection` | Inject anchored decisions, verify ANCHORING bias detected |
| 4 | `test_confirmation_bias_detection` | Inject one-sided evidence gathering, verify CONFIRMATION detected |
| 5 | `test_overconfidence_detection` | Inject high confidence + low accuracy, verify OVERCONFIDENCE detected |
| 6 | `test_dunning_kruger_detection` | Inject low competence + high self-assessment, verify detection |
| 7 | `test_thinking_quality_composite_scoring` | Verify composite formula with known inputs |
| 8 | `test_metacognitive_sensitivity_auroc` | Verify Type 2 AUROC computation with known confidence/accuracy pairs |
| 9 | `test_domain_quality_isolation` | Verify per-domain quality is independent across domains |
| 10 | `test_corrective_recommendations` | Detect biases, verify appropriate mitigations generated |
| 11 | `test_null_monitor_defaults` | Verify NullMetaCognitiveMonitor returns safe defaults |
| 12 | `test_retrospective_decision_evaluation` | Evaluate past decision, verify rating matches known outcome |

## Sub-Phase Tracker

| Sub-Phase | Component | Issue | Status |
|-----------|-----------|-------|--------|
| 29.1 | SelfModel | #627 | 📋 Spec'd |
| 29.2 | IntrospectionEngine | #628 | 📋 Spec'd |
| 29.3 | MetaCognitiveMonitor | #629 | 📋 Spec'd |
| 29.4 | ConsciousnessSimulator | #630 | 📋 Spec'd |
| 29.5 | SelfAwarenessOrchestrator | #631 | 📋 Spec'd |

## References

- Nelson, T. O., & Narens, L. (1990). Metamemory: A theoretical framework and new findings. *Psychology of Learning and Motivation*, 26, 125–173.
- Flavell, J. H. (1979). Metacognition and cognitive monitoring: A new area of cognitive-developmental inquiry. *American Psychologist*, 34(10), 906–911.
- Fleming, S. M., & Dolan, R. J. (2012). The neural basis of metacognitive ability. *Philosophical Transactions of the Royal Society B*, 367(1594), 1338–1349.
- Kahneman, D. (2011). *Thinking, Fast and Slow*. Farrar, Straus and Giroux.
- Stanovich, K. E., & West, R. F. (2000). Individual differences in reasoning: Implications for the rationality debate. *Behavioral and Brain Sciences*, 23(5), 645–665.
- Murphy, A. H. (1973). A new vector partition of the probability score. *Journal of Applied Meteorology*, 12(4), 595–600.
- Gigerenzer, G., Hoffrage, U., & Kleinbölting, H. (1991). Probabilistic mental models: A Brunswikian theory of confidence. *Psychological Review*, 98(4), 506–528.
- Koriat, A. (2007). Metacognition and consciousness. In P. D. Zelazo, M. Moscovitch, & E. Thompson (Eds.), *The Cambridge Handbook of Consciousness* (pp. 289–325). Cambridge University Press.
