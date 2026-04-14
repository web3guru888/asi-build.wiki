# Phase 64.3: AnomalyDetector — Temporal Anomaly Detection System

## Overview

The AnomalyDetector identifies anomalous patterns in temporal data using a multi-method ensemble combining reconstruction-based deep learning, transformer attention analysis, statistical process control, and matrix profile methods. It supports both batch and streaming detection with explainable anomaly outputs.

## Architecture

```
              Time Series Input
                    ↓
        ┌───────────┼───────────┐
        ↓           ↓           ↓
  Reconstruction  Attention  Statistical
    Methods       Methods     Methods
        ↓           ↓           ↓
  Recon Error   Assoc Disc  Control Charts
        └───────────┼───────────┘
                    ↓
           Anomaly Score Fusion
           (Weighted Ensemble)
                    ↓
        ┌───────────┼───────────┐
        ↓           ↓           ↓
    Threshold    Anomaly     Explanation
    Adaptation  Labeling     Generation
                    ↓
           AnomalyResult Output
```

## Detection Methods

### Reconstruction-Based

#### Temporal Autoencoder
- LSTM or Transformer encoder-decoder architecture
- Trained on normal data to learn reconstruction mapping
- Anomaly score = reconstruction error (MSE, MAE)
- Window-based: encode fixed-length subsequences, decode, measure error

#### Variational Autoencoder (VAE)
- Latent space modeling with KL divergence regularization
- Anomaly score = negative ELBO (reconstruction + KL divergence)
- Disentangled latent dimensions for interpretable anomaly attribution

#### USAD (Audibert et al. 2020)
- Two autoencoders with shared encoder, adversarial training
- Phase 1: Both minimize reconstruction error
- Phase 2: AE1 minimizes error, AE2 maximizes discriminability
- Anomaly score = α·||x - AE1(x)||² + β·||x - AE2(AE1(x))||²

### Transformer-Based

#### Anomaly Transformer (Xu et al. 2022)
- **Prior-Association** — Learned Gaussian kernel (adjacent-concentration inductive bias)
- **Series-Association** — Raw self-attention from data
- **Association Discrepancy** — KL divergence between prior and series associations
- Normal points → high agreement; Anomalous points → large discrepancy
- Minimax training: amplify discrepancy for anomalies, suppress for normal

#### TranAD (Tuli et al. 2022)
- Transformer encoder-decoder with adversarial training
- Self-conditioning attention for focus amplification
- Training phases alternate between reconstruction and adversarial objectives

### Statistical Process Control

| Method | Detection Type | Key Parameter |
|--------|---------------|---------------|
| CUSUM | Mean shift | Allowance k, threshold h |
| EWMA | Gradual drift | Smoothing λ, L sigma limits |
| Isolation Forest | Point anomaly | Contamination fraction |
| Spectral Residual | Visual saliency | FFT window, threshold |
| Matrix Profile | Discord/motif | Subsequence length m |

### Matrix Profile Methods
- **STOMP** — Scalable Time series Ordered-search Matrix Profile
- **SCRIMP++** — Anytime algorithm for real-time matrix profile computation
- **Discord discovery** — Top-K most unusual subsequences
- **Motif discovery** — Recurring patterns as baseline for anomaly contrast

## Anomaly Taxonomy

| Type | Description | Detection Approach |
|------|-------------|-------------------|
| Point | Single outlier value | Statistical thresholds, reconstruction error |
| Contextual | Normal value in abnormal context | Conditional models, seasonal decomposition |
| Collective | Anomalous subsequence | Matrix profile, sequence reconstruction |
| Seasonal | Deviation from seasonal pattern | STL residual analysis, seasonal baselines |
| Trend | Unexpected level shift | Changepoint detection, CUSUM |

## API Reference

```python
class AnomalyDetector:
    def __init__(self, config: AnomalyDetectorConfig)
    async def fit(self, normal_data: TimeSeriesDataset) -> TrainingResult
    async def detect(self, series: TimeSeries, threshold: float) -> AnomalyResult
    async def detect_streaming(self, stream: AsyncIterator[DataPoint]) -> AsyncIterator[AnomalyAlert]
    async def explain_anomaly(self, series: TimeSeries, anomaly_idx: int) -> AnomalyExplanation
    async def adapt_threshold(self, feedback: list[AnomalyFeedback]) -> ThresholdUpdate
    async def compute_matrix_profile(self, series: TimeSeries, m: int) -> MatrixProfile
```

## Evaluation

- **NAB Score** — Numenta Anomaly Benchmark with early detection reward
- **Point-Adjusted F1** — Credit for detecting anomaly windows (not just exact points)
- **Range-based metrics** — Precision and recall over anomaly ranges
- **Composite score** — Weighted combination of precision, recall, and detection latency

## References

- Xu et al. (2022). "Anomaly Transformer: Time Series Anomaly Detection with Association Discrepancy"
- Audibert et al. (2020). "USAD: UnSupervised Anomaly Detection on Multivariate Time Series"
- Tuli et al. (2022). "TranAD: Deep Transformer Networks for Anomaly Detection"
- Yeh et al. (2016). "Matrix Profile I: All Pairs Similarity Joins for Time Series"
- Page (1954). "Continuous Inspection Schemes" (CUSUM)

## Related

- **Issue**: [#1199](https://github.com/web3guru888/asi-build/issues/1199)
- **Discussion (S&T)**: [#1209](https://github.com/web3guru888/asi-build/discussions/1209)
- **Discussion (Q&A)**: [#1210](https://github.com/web3guru888/asi-build/discussions/1210)
- **Phase 64 Planning**: [#1193](https://github.com/web3guru888/asi-build/discussions/1193)
