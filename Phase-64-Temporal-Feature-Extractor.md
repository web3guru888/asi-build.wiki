# Phase 64.1: TemporalFeatureExtractor — Multi-Scale Temporal Feature Extraction

## Overview

The TemporalFeatureExtractor provides comprehensive temporal feature extraction capabilities, combining classical signal processing techniques with modern deep learning approaches to capture patterns at multiple time scales. It serves as the shared feature computation backbone for all Phase 64 temporal intelligence components.

## Architecture

```
                    Raw Time Series Input
                           ↓
              ┌────────────┼────────────┐
              ↓            ↓            ↓
        Wavelet       STL/MSTL      Spectral
      Decomposition  Decomposition   Analysis
              ↓            ↓            ↓
        Multi-scale    Trend +      Frequency
        Coefficients  Seasonality    Features
              └────────────┼────────────┘
                           ↓
                  Statistical Features
              (Rolling stats, ACF, Entropy)
                           ↓
                  Temporal Embeddings
                (Time2Vec, Calendar, Positional)
                           ↓
              ┌────────────────────────┐
              │   Feature Aggregator   │
              │   & Selection Engine   │
              └────────────┬───────────┘
                           ↓
                  TemporalFeatures Output
```

## Core Components

### Wavelet Decomposition Engine
- **Discrete Wavelet Transform (DWT)** with configurable wavelet families (Daubechies, Haar, Symlets, Coiflets)
- **Continuous Wavelet Transform (CWT)** for time-frequency scalograms
- **Wavelet Packet Decomposition** for complete frequency band analysis
- **MODWT** (Maximal Overlap DWT) for shift-invariant analysis
- Multi-level decomposition with automatic level selection based on series length

### Seasonal-Trend Decomposition
- **STL** (Cleveland et al. 1990) — Iterative robust locally-weighted regression
- **MSTL** — Multiple seasonality handling (e.g., hourly + daily + weekly)
- **X-13ARIMA-SEATS** — Production-grade seasonal adjustment
- **Changepoint detection** — PELT, Binary Segmentation for structural breaks
- Configurable seasonal periods with automatic period detection via autocorrelation

### Learnable Temporal Embeddings
- **Time2Vec** (Kazemi et al. 2019) — Learnable periodic and linear temporal representations: `t2v(τ) = [ωτ + φ, sin(ωτ + φ)]`
- **Sinusoidal positional encoding** — Fixed encodings from Transformer architecture
- **Calendar features** — One-hot and cyclic encodings for temporal attributes
- **Relative position embeddings** — Learnable relative temporal distances

### Statistical Feature Extraction
- **Rolling statistics** — Mean, variance, skewness, kurtosis, min, max over configurable windows
- **Autocorrelation** — ACF and PACF at multiple lags, Ljung-Box test statistics
- **Spectral features** — FFT-based PSD, dominant frequencies, spectral entropy, band power
- **Entropy measures** — Sample entropy, approximate entropy, permutation entropy, multiscale entropy
- **Complexity measures** — Hurst exponent, fractal dimension, Lempel-Ziv complexity

## API Reference

```python
class TemporalFeatureExtractor:
    def __init__(self, config: TemporalFeatureConfig)
    async def extract_features(self, series: TimeSeries, scales: list[TimeScale]) -> TemporalFeatures
    async def decompose(self, series: TimeSeries, method: str = "stl") -> DecompositionResult
    async def compute_wavelet_features(self, series: TimeSeries, wavelet: str, levels: int) -> WaveletFeatures
    async def embed_temporal(self, timestamps: list[datetime], method: str) -> TemporalEmbeddings
    async def compute_spectral_features(self, series: TimeSeries) -> SpectralFeatures
    async def detect_seasonality(self, series: TimeSeries) -> SeasonalityResult
    async def compute_stationarity(self, series: TimeSeries) -> StationarityResult
```

## Configuration

```yaml
temporal_feature_extractor:
  wavelet:
    family: "db4"
    max_levels: 8
    packet_decomposition: false
  decomposition:
    method: "mstl"
    seasonal_periods: [24, 168, 8766]  # hourly, weekly, yearly
    robust: true
  embeddings:
    method: "time2vec"
    dimension: 64
    learnable: true
  statistics:
    windows: [12, 24, 48, 168]
    acf_lags: 50
    entropy_methods: ["sample", "permutation"]
  caching:
    enabled: true
    max_cache_size_mb: 1024
    ttl_seconds: 3600
```

## References

- Cleveland et al. (1990). "STL: A Seasonal-Trend Decomposition Procedure Based on Loess"
- Kazemi et al. (2019). "Time2Vec: Learning a General-Purpose Representation of Time"
- Mallat (1989). "A Theory for Multiresolution Signal Decomposition"
- Bandt & Pompe (2002). "Permutation Entropy: A Natural Complexity Measure for Time Series"

## Related

- **Issue**: [#1194](https://github.com/web3guru888/asi-build/issues/1194)
- **Discussion (S&T)**: [#1205](https://github.com/web3guru888/asi-build/discussions/1205)
- **Discussion (Q&A)**: [#1206](https://github.com/web3guru888/asi-build/discussions/1206)
- **Phase 64 Planning**: [#1193](https://github.com/web3guru888/asi-build/discussions/1193)
