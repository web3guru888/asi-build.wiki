# Phase 64.4: TimeSeriesClassifier — Temporal Pattern Classification Engine

## Overview

The TimeSeriesClassifier implements state-of-the-art temporal pattern classification algorithms for categorizing time series into predefined classes. It supports deep learning (InceptionTime), random convolution (ROCKET), shapelet-based, and dictionary-based methods with interpretable attention-based explanations.

## Architecture

```
              Time Series Input
                    ↓
           ┌────────┼────────┐
           ↓        ↓        ↓
       Deep       ROCKET   Classical
      Learning   Family    Methods
           ↓        ↓        ↓
     InceptionTime  MiniRocket  Shapelets
     ResNet-TS     MultiRocket  BOSS/TDE
     LSTM-FCN                   WEASEL
     Attention
           └────────┼────────┘
                    ↓
           Ensemble / Selection
                    ↓
           ClassificationResult
         (Label + Confidence + Explanation)
```

## Core Methods

### InceptionTime (Fawaz et al. 2020)
- Ensemble of 5 Inception networks with varying random initializations
- **Inception module**: Parallel 1D convolutions with filters of size 10, 20, 40 + bottleneck + MaxPool branch
- Residual connections every 3 Inception modules
- Global Average Pooling → fully connected output layer
- Near-SOTA accuracy across UCR archive with reasonable training time

### ROCKET Family

#### ROCKET (Dempster et al. 2020)
- Generate 10,000 random convolutional kernels (varying length, dilation, padding, weights, bias)
- Apply each kernel to input, compute 2 features per kernel: max value + proportion of positive values (PPV)
- 20,000-dimensional feature vector → Ridge regression classifier
- **Key insight**: Random features are surprisingly effective; no training of kernels needed

#### MiniRocket (Dempster et al. 2021)
- Fixed kernel weights ∈ {-1, 2} (nearly deterministic)
- PPV features only (not max), with multiple dilation values
- ~75x faster than ROCKET with equivalent accuracy
- 9,996 features with fixed, non-random kernel configurations

#### MultiRocket
- Extended pooling: max, PPV, mean of positive values, longest stretch of positive values
- Multiple feature types per kernel for richer representation

### Shapelet Methods
- **Shapelet Transform** — Extract top-K discriminative subsequences ranked by information gain, transform to distance-feature space
- **Learning Shapelets** (Grabocka et al. 2014) — Differentiable shapelet learning via soft-minimum distance, jointly optimized with classifier
- **Interpretability**: Shapelets directly show *which temporal pattern* distinguishes classes

### Dictionary Methods
- **BOSS** (Schäfer 2015) — Sliding window → DFT → SFA symbols → word histograms → 1-NN classification
- **TDE** — Temporal Dictionary Ensemble with parameter search over window size, word length, normalization
- **WEASEL** (Schäfer & Leser 2017) — Feature selection via chi-squared test for scalability

### Temporal Attention Classifier
- Multi-head self-attention over temporal positions
- Attention weights as interpretability mechanism (which time regions matter most)
- Positional + temporal embeddings from Phase 64.1

## Few-Shot Classification

- **Prototypical Networks** — Compute class prototypes in embedding space, classify by nearest prototype
- **Matching Networks** — Attention-based comparison with support set examples
- **Fine-tuning pre-trained encoders** — PatchTST/TimeGPT encoder → few labeled examples → linear probe

## API Reference

```python
class TimeSeriesClassifier:
    def __init__(self, config: ClassifierConfig)
    async def fit(self, train_data: LabeledTimeSeriesDataset, val_data: LabeledTimeSeriesDataset) -> TrainingResult
    async def predict(self, series: TimeSeries) -> ClassificationResult
    async def predict_batch(self, series_list: list[TimeSeries]) -> list[ClassificationResult]
    async def explain_prediction(self, series: TimeSeries) -> ClassificationExplanation
    async def few_shot_classify(self, query: TimeSeries, support_set: LabeledTimeSeriesDataset) -> ClassificationResult
    async def evaluate(self, test_data: LabeledTimeSeriesDataset) -> EvaluationResult
```

## Benchmark Datasets

| Dataset | Series | Classes | Length | Domain |
|---------|--------|---------|--------|--------|
| UCR Archive | 128 datasets | 2-60 | 15-2844 | Various |
| UEA Archive | 30 datasets | 2-39 | Multivariate | Various |
| PhonemeSpectra | 6,668 | 39 | 217 | Audio |
| ElectricDevices | 16,637 | 7 | 96 | Energy |

## References

- Fawaz et al. (2020). "InceptionTime: Finding AlexNet for Time Series Classification"
- Dempster et al. (2020). "ROCKET: Exceptionally Fast and Accurate Time Series Classification"
- Dempster et al. (2021). "MiniRocket: A Very Fast (Almost) Deterministic Transform"
- Schäfer (2015). "The BOSS is concerned with time series classification"
- Grabocka et al. (2014). "Learning Time-Series Shapelets"
- Middlehurst et al. (2024). "bake off redux: a review and experimental evaluation"

## Related

- **Issue**: [#1201](https://github.com/web3guru888/asi-build/issues/1201)
- **Discussion (S&T)**: [#1212](https://github.com/web3guru888/asi-build/discussions/1212)
- **Discussion (Q&A)**: [#1213](https://github.com/web3guru888/asi-build/discussions/1213)
- **Phase 64 Planning**: [#1193](https://github.com/web3guru888/asi-build/discussions/1193)
