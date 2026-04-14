# Phase 64.2: SequenceForecaster — Advanced Temporal Forecasting Engine

## Overview

The SequenceForecaster implements state-of-the-art forecasting architectures supporting both autoregressive and non-autoregressive prediction, with built-in probabilistic outputs, multi-horizon capability, and automated model selection.

## Architecture

```
              Historical Time Series + Covariates
                           ↓
              ┌────────────────────────┐
              │   Model Selection      │
              │   (Auto / Manual)      │
              └────────────┬───────────┘
                           ↓
    ┌──────────┬──────────┬──────────┬──────────┐
    ↓          ↓          ↓          ↓          ↓
  TFT     Informer   PatchTST   N-BEATS    DeepAR
    ↓          ↓          ↓          ↓          ↓
    └──────────┴──────────┴──────────┴──────────┘
                           ↓
              ┌────────────────────────┐
              │  Ensemble / Selection  │
              │  + Conformal Intervals │
              └────────────┬───────────┘
                           ↓
              Probabilistic Forecast Output
              (Point + Quantiles + Intervals)
```

## Core Models

### Temporal Fusion Transformer (TFT)
Lim et al. (2021) — Interpretable multi-horizon forecasting:
- **Variable Selection Networks** — Learned importance weights for each input feature
- **Gated Residual Networks (GRN)** — Non-linear processing with skip connections
- **Static Enrichment** — Static covariate integration via context vectors
- **Temporal Self-Attention** — Interpretable multi-head attention over temporal dimension
- **Quantile Outputs** — Direct quantile regression for probabilistic forecasts

### Informer
Zhou et al. (2021) — Efficient long-sequence forecasting:
- **ProbSparse Self-Attention** — O(L log L) complexity via KL-divergence query selection
- **Self-Attention Distilling** — Progressive dimensionality reduction through layers
- **Generative Decoder** — Direct multi-step prediction without autoregressive decoding

### PatchTST
Nie et al. (2023) — Patching-based Transformer:
- **Channel Independence** — Each variate processed independently (prevents cross-variate overfitting)
- **Patching** — Subsequences as tokens (reduces sequence length, captures local patterns)
- **Instance Normalization** — RevIN for distribution shift handling
- **Self-supervised pre-training** — Masked patch prediction for representation learning

### N-BEATS / N-HiTS
Oreshkin et al. (2020) — Neural basis expansion:
- **Doubly Residual Architecture** — Forecast and backcast residual connections
- **Interpretable Stacks** — Polynomial (trend) and Fourier (seasonality) basis functions
- **Generic Stacks** — Fully connected basis for maximum flexibility
- **N-HiTS Extension** — Hierarchical interpolation with multi-rate sampling

### DeepAR
Salinas et al. (2020) — Probabilistic autoregressive:
- **Global Model** — Single model across all related time series
- **Learned Likelihood** — Gaussian, Student-t, negative binomial, or mixture distributions
- **Autoregressive Sampling** — Monte Carlo rollouts for forecast distribution
- **Covariate Handling** — Known future covariates and observed past covariates

### State-Space Models
- **S4-Forecaster** — Structured state spaces (HiPPO initialization) for ultra-long dependencies
- **Mamba-TS** — Selective scan mechanism for efficient temporal sequence processing

## Probabilistic Forecasting

### Conformal Prediction
- Distribution-free prediction intervals with finite-sample coverage guarantees
- Adaptive Conformal Inference (ACI) for non-exchangeable temporal data
- Conformalized quantile regression combining flexibility with coverage

### Evaluation Metrics
| Metric | Type | Formula |
|--------|------|---------|
| CRPS | Probabilistic | ∫(F(y) - 1{y ≤ x})²dy |
| MASE | Scale-free | MAE / naive_MAE |
| sMAPE | Symmetric | 2|y-ŷ|/(|y|+|ŷ|) |
| Winkler | Interval | Width + 2/α × miss penalty |
| Coverage | Calibration | % observations in PI |

## API Reference

```python
class SequenceForecaster:
    def __init__(self, config: ForecasterConfig)
    async def fit(self, train_data: TimeSeriesDataset, val_data: TimeSeriesDataset) -> TrainingResult
    async def predict(self, context: TimeSeries, horizon: int, quantiles: list[float]) -> ForecastResult
    async def predict_batch(self, contexts: list[TimeSeries], horizon: int) -> list[ForecastResult]
    async def backtest(self, series: TimeSeries, strategy: BacktestStrategy) -> BacktestResult
    async def select_model(self, data: TimeSeriesDataset, candidates: list[str]) -> ModelSelectionResult
```

## References

- Lim et al. (2021). "Temporal Fusion Transformers for Interpretable Multi-horizon Time Series Forecasting"
- Zhou et al. (2021). "Informer: Beyond Efficient Transformer for Long Sequence Time-Series Forecasting"
- Nie et al. (2023). "A Time Series is Worth 64 Words: Long-term Forecasting with Transformers"
- Oreshkin et al. (2020). "N-BEATS: Neural Basis Expansion Analysis"
- Salinas et al. (2020). "DeepAR: Probabilistic Forecasting with Autoregressive Recurrent Networks"
- Romano et al. (2019). "Conformalized Quantile Regression"

## Related

- **Issue**: [#1196](https://github.com/web3guru888/asi-build/issues/1196)
- **Discussion (S&T)**: [#1207](https://github.com/web3guru888/asi-build/discussions/1207)
- **Discussion (Q&A)**: [#1208](https://github.com/web3guru888/asi-build/discussions/1208)
- **Phase 64 Planning**: [#1193](https://github.com/web3guru888/asi-build/discussions/1193)
