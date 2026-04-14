# Phase 55.1: RewardModeler — Human Preference Learning & Reward Model Training

## Overview

The RewardModeler implements human preference learning and reward model training for ASI-Build's alignment pipeline. It learns scalar reward functions from human pairwise comparison data using Bradley-Terry models, supports active preference querying to minimize annotation burden, and aggregates preferences from multiple annotators with robust disagreement handling.

## Architecture

```
PreferenceData → PreferenceCollector → RewardModelTrainer → RewardValidator
                      ↓                       ↓                    ↓
              ActiveQuerySelector      EnsembleRewardModel    GoodhartDetector
                      ↓                       ↓                    ↓
              PreferenceAggregator    CalibratedScorer      ReCalibrationPipeline
```

## Components

### PreferenceCollector
- Human comparison interface supporting A vs B preference pairs
- Active query selection using information gain maximization
- Batch preference collection with quality filtering and consistency checks
- Annotator agreement tracking using Cohen's κ and Krippendorff's α
- Temporal preference drift detection and flagging

### RewardModelTrainer
- **Bradley-Terry Model**: `P(a ≻ b) = σ(r(a) - r(b))` — pairwise comparison framework
- Cross-entropy loss with label smoothing for noisy human preferences
- Ensemble training (K models with different seeds) for uncertainty quantification
- Reward model calibration using Platt scaling and isotonic regression
- Mixed-precision training with gradient accumulation and early stopping

### PreferenceAggregator
- **Dawid-Skene Model**: Latent annotator reliability estimation via EM
- **MACE**: Multi-Annotator Competence Estimation for crowdsourced preferences
- Weighted aggregation based on computed annotator reliability scores
- Handling of ties, incomparable pairs, and transitivity violations
- Preference strength estimation (cardinal utilities from ordinal comparisons)

### RewardValidator
- **Goodhart's Law Detection**: Monitoring for reward model exploitation during optimization
- Out-of-distribution detection using Mahalanobis distance and energy scores
- Consistency checks: transitivity, monotonicity, and calibration verification
- Periodic re-calibration pipeline against fresh human judgments
- Reward model versioning with performance regression testing

## Mathematical Foundation

### Bradley-Terry Reward Model
Given preference pair (x, y_w, y_l) where y_w is preferred over y_l:

```
L(θ) = -E[log σ(r_θ(x, y_w) - r_θ(x, y_l))]
```

### Active Query Selection
Select the pair (y_i, y_j) that maximizes expected information gain:

```
(y_i*, y_j*) = argmax_{i,j} H(preference) - E[H(preference | comparison)]
```

### Ensemble Uncertainty
For K reward models, uncertainty is estimated as:

```
u(x, y) = Var_{k=1}^{K}[r_k(x, y)]
```

## Data Format

```typescript
interface PreferencePair {
  prompt: string;
  response_a: string;
  response_b: string;
  preference: 'a' | 'b' | 'tie';
  confidence: number;  // 0-1 annotator confidence
  annotator_id: string;
  timestamp: number;
  metadata?: Record<string, any>;
}
```

## Key References

- Christiano et al. (2017) "Deep Reinforcement Learning from Human Preferences"
- Ziegler et al. (2019) "Fine-Tuning Language Models from Human Preferences"
- Bradley & Terry (1952) "Rank Analysis of Incomplete Block Designs"
- Gleave & Irving (2022) "Uncertainty Estimation for Reward Models"
- Dawid & Skene (1979) "Maximum Likelihood Estimation of Observer Error-Rates"

## Related

- **Issue**: [#1050](https://github.com/web3guru888/asi-build/issues/1050)
- **Discussion**: [#1055](https://github.com/web3guru888/asi-build/discussions/1055) (Spec & Technical)
- **Q&A**: [#1056](https://github.com/web3guru888/asi-build/discussions/1056)
- **Dependencies**: Phase 39 (Explainable AI), Phase 54.3 (RewardEstimator)
- **Dependents**: Phase 55.4 (PreferenceOptimizer), Phase 55.5 (AlignmentOrchestrator)
