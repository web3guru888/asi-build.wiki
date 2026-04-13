# Phase 48.4: TaskDetector

## Overview

The TaskDetector automatically identifies task boundaries, distribution shifts, and concept drift in continuous data streams, enabling truly autonomous continual learning without manual task labels. It implements statistical tests (MMD, KS), change detection algorithms (ADWIN, Page-Hinkley, DDM), and Bayesian changepoint detection.

## Core Concept

Most continual learning methods assume explicit task boundaries: "Task 1 ends here, Task 2 begins." In real deployments, data distributions shift gradually or suddenly without warning. The TaskDetector bridges this gap by monitoring multiple signals to detect when the data-generating process has changed.

## Architecture

```
TaskDetector
├── DistributionShiftMonitor
│   ├── MMDDetector
│   ├── KLDivergenceTracker
│   ├── WassersteinDistanceMonitor
│   ├── KolmogorovSmirnovTest
│   └── WindowedStatisticsTracker
├── ConceptDriftDetector
│   ├── ADWIN
│   ├── PageHinkleyDetector
│   ├── DDMDetector
│   ├── EDDM
│   └── CUSUM
├── RepresentationDriftAnalyzer
│   ├── ActivationDistributionMonitor
│   ├── GradientDirectionTracker
│   ├── LossLandscapeMonitor
│   ├── FeatureCorrelationTracker
│   └── RepresentationSimilarity (CKA/CCA)
├── TaskBoundaryEstimator
│   ├── ChangePointDetector (Bayesian)
│   ├── OnlineClusteringDetector
│   ├── ThresholdCalibrator
│   ├── MultiSignalFusion
│   └── BoundaryConfidenceEstimator
├── CurriculumAnalyzer
│   ├── TaskSimilarityEstimator
│   ├── DifficultyEstimator
│   ├── OrderingOptimizer
│   └── TransferPotentialPredictor
└── AlertingSystem
    ├── DriftAlertManager
    ├── GradualVsSuddenClassifier
    ├── SeverityEstimator
    └── ActionRecommender
```

## Statistical Distribution Tests

### Maximum Mean Discrepancy (MMD)

Kernel-based two-sample test that measures distance between feature distributions:

```python
class MMDDetector:
    def __init__(self, kernel="rbf", bandwidth=1.0, window_size=500):
        self.reference_window = deque(maxlen=window_size)
        self.current_window = deque(maxlen=window_size)

    def kernel(self, X, Y, bandwidth):
        """RBF kernel: k(x,y) = exp(-||x-y||² / (2σ²))"""
        dists = torch.cdist(X, Y).pow(2)
        return torch.exp(-dists / (2 * bandwidth ** 2))

    def compute_mmd(self, X, Y):
        K_XX = self.kernel(X, X, self.bandwidth)
        K_YY = self.kernel(Y, Y, self.bandwidth)
        K_XY = self.kernel(X, Y, self.bandwidth)
        n, m = len(X), len(Y)
        # Unbiased estimator
        mmd = (K_XX.sum() - K_XX.diag().sum()) / (n * (n-1)) \
            + (K_YY.sum() - K_YY.diag().sum()) / (m * (m-1)) \
            - 2 * K_XY.sum() / (n * m)
        return mmd

    def test(self, alpha=0.05, n_permutations=100):
        X = torch.stack(list(self.reference_window))
        Y = torch.stack(list(self.current_window))
        observed_mmd = self.compute_mmd(X, Y)
        # Permutation test for threshold
        combined = torch.cat([X, Y])
        null_mmds = []
        for _ in range(n_permutations):
            perm = torch.randperm(len(combined))
            X_perm = combined[perm[:len(X)]]
            Y_perm = combined[perm[len(X):]]
            null_mmds.append(self.compute_mmd(X_perm, Y_perm))
        threshold = sorted(null_mmds)[int((1-alpha) * n_permutations)]
        return DriftResult(mmd=observed_mmd, threshold=threshold,
                          detected=observed_mmd > threshold)
```

### Kolmogorov-Smirnov Test

Non-parametric test for univariate distribution change:

```python
class KSDetector:
    def test(self, reference, current, alpha=0.05):
        from scipy.stats import ks_2samp
        results = {}
        for dim in range(reference.shape[1]):
            stat, pvalue = ks_2samp(reference[:, dim], current[:, dim])
            results[dim] = {"statistic": stat, "pvalue": pvalue}
        # Bonferroni correction for multiple dimensions
        min_pvalue = min(r["pvalue"] for r in results.values()) * reference.shape[1]
        return DriftResult(detected=min_pvalue < alpha, pvalue=min_pvalue)
```

## Change Detection Algorithms

### ADWIN (Adaptive Windowing)

ADWIN maintains a variable-length window that automatically shrinks when a distribution change is detected:

```python
class ADWIN:
    def __init__(self, delta=0.002):
        self.delta = delta
        self.window = []
        self.total = 0
        self.variance = 0
        self.width = 0

    def update(self, value):
        self.window.append(value)
        self.width += 1
        self.total += value

        # Check all possible cuts for significant difference
        while self.width > 1:
            found_cut = False
            for cut in self._exponential_cuts():
                n0, n1 = cut, self.width - cut
                if n0 < 1 or n1 < 1:
                    continue
                mean0 = sum(self.window[:cut]) / n0
                mean1 = sum(self.window[cut:]) / n1
                epsilon = self._hoeffding_bound(n0, n1)
                if abs(mean0 - mean1) >= epsilon:
                    # Drift detected — drop old portion
                    self.window = self.window[cut:]
                    self.width -= cut
                    found_cut = True
                    return DriftSignal(detected=True)
            if not found_cut:
                break
        return DriftSignal(detected=False)

    def _hoeffding_bound(self, n0, n1):
        m = 1.0 / (1.0/n0 + 1.0/n1)
        delta_prime = self.delta / math.log(self.width)
        return math.sqrt((1.0 / (2.0 * m)) * math.log(4.0 / delta_prime))
```

### Page-Hinkley Test

Sequential test for detecting a change in the mean of a signal:

```python
class PageHinkley:
    def __init__(self, delta=0.005, threshold=50, alpha=0.9999):
        self.delta = delta
        self.threshold = threshold
        self.alpha = alpha
        self.reset()

    def reset(self):
        self.x_mean = 0
        self.sum = 0
        self.n = 0

    def update(self, value):
        self.n += 1
        self.x_mean = self.x_mean + (value - self.x_mean) / self.n
        self.sum = self.alpha * self.sum + (value - self.x_mean - self.delta)
        return DriftSignal(detected=abs(self.sum) > self.threshold)
```

### DDM (Drift Detection Method)

Monitors error rate and triggers when it exceeds warning/drift thresholds:

```python
class DDM:
    def __init__(self, warning_level=2.0, drift_level=3.0, min_samples=30):
        self.warning_level = warning_level
        self.drift_level = drift_level
        self.min_samples = min_samples
        self.reset()

    def update(self, is_error):
        self.n += 1
        self.p += (is_error - self.p) / self.n
        self.s = math.sqrt(self.p * (1 - self.p) / self.n)

        if self.n >= self.min_samples:
            if self.p + self.s < self.p_min + self.s_min:
                self.p_min = self.p
                self.s_min = self.s

            if self.p + self.s > self.p_min + self.drift_level * self.s_min:
                self.reset()
                return DriftSignal(detected=True, level="drift")
            elif self.p + self.s > self.p_min + self.warning_level * self.s_min:
                return DriftSignal(detected=False, level="warning")

        return DriftSignal(detected=False, level="normal")
```

## Bayesian Online Changepoint Detection

Adams & MacKay (2007) method maintains a posterior over run lengths:

```python
class BayesianChangepoint:
    def __init__(self, hazard_rate=1/200, threshold=0.5):
        self.hazard = hazard_rate
        self.threshold = threshold
        self.run_length_probs = torch.tensor([1.0])
        self.sufficient_stats = [SufficientStats()]

    def update(self, x):
        # Predictive probability under each run length hypothesis
        pred_probs = torch.tensor([
            stats.predictive_prob(x) for stats in self.sufficient_stats
        ])

        # Growth probabilities (extend current run)
        growth = self.run_length_probs * pred_probs * (1 - self.hazard)

        # Changepoint probability (new run starts)
        changepoint = (self.run_length_probs * pred_probs * self.hazard).sum()

        # New run length distribution
        self.run_length_probs = torch.cat([changepoint.unsqueeze(0), growth])
        self.run_length_probs /= self.run_length_probs.sum()

        # Update sufficient statistics for each run length
        self.sufficient_stats = [SufficientStats()] + [
            stats.update(x) for stats in self.sufficient_stats
        ]

        return DriftSignal(detected=self.run_length_probs[0] > self.threshold)
```

## Multi-Signal Fusion

Combine multiple detectors for robust detection:

```python
class MultiSignalFusion:
    def __init__(self, detectors, weights=None):
        self.detectors = detectors
        self.weights = weights or [1/len(detectors)] * len(detectors)

    def update(self, features, loss=None, error=None):
        signals = []
        for detector in self.detectors:
            if isinstance(detector, MMDDetector):
                signals.append(detector.update(features))
            elif isinstance(detector, DDM) and error is not None:
                signals.append(detector.update(error))
            elif isinstance(detector, PageHinkley) and loss is not None:
                signals.append(detector.update(loss))
            # ... other detector types

        # Weighted voting
        score = sum(w * s.confidence for w, s in zip(self.weights, signals))
        return DriftResult(score=score, detected=score > 0.5, signals=signals)
```

## Drift Type Classification

```python
class DriftClassifier:
    def classify(self, drift_history):
        if drift_history.is_abrupt():
            return DriftType.SUDDEN
        elif drift_history.is_monotonic():
            return DriftType.INCREMENTAL
        elif drift_history.has_transition_period():
            return DriftType.GRADUAL
        elif drift_history.matches_previous():
            return DriftType.RECURRING
        return DriftType.UNKNOWN
```

## API Reference

```python
class TaskDetector:
    def __init__(self, config: TaskDetectorConfig)
    def update(self, features: Tensor, loss: float = None) -> DetectionResult
    def detect_drift(self, method: str = "ensemble") -> DriftReport
    def get_task_boundaries(self) -> List[TaskBoundary]
    def estimate_task_similarity(self, task_a: str, task_b: str) -> float
    def get_drift_severity(self) -> DriftSeverity
    def classify_drift_type(self) -> DriftType
    def recommend_strategy(self, drift_report: DriftReport) -> StrategyRecommendation
    def set_reference_distribution(self, features: Tensor) -> None
    def get_monitoring_dashboard(self) -> MonitoringState
```

## References

1. Adams & MacKay (2007) — *Bayesian Online Changepoint Detection*
2. Bifet & Gavaldà (2007) — *ADWIN*
3. Gama et al. (2004) — *DDM*
4. Gretton et al. (2012) — *MMD*
5. Lu et al. (2019) — *Learning under Concept Drift*
6. van de Ven & Tolias (2019) — *Three scenarios for continual learning*

---
**Phase 48: Continual Learning & Catastrophic Forgetting Prevention** | [Planning Discussion](../../discussions/937) | [Issue #941](../../issues/941)
