# Phase 62.1 — AudioFeatureExtractor

## Overview

The AudioFeatureExtractor provides a unified interface for extracting audio features from raw waveforms. It supports classical signal-processing features (Mel spectrograms, MFCCs, log-filterbanks) alongside modern self-supervised representations (wav2vec 2.0, HuBERT). Includes SpecAugment for training-time augmentation and streaming chunk-based processing.

**Issue**: [#1162](https://github.com/web3guru888/asi-build/issues/1162)  
**Discussions**: [S&T #1167](https://github.com/web3guru888/asi-build/discussions/1167) · [Q&A #1168](https://github.com/web3guru888/asi-build/discussions/1168)  
**Phase Planning**: [#1161](https://github.com/web3guru888/asi-build/discussions/1161)

## Architecture

```mermaid
graph TB
    AFE[AudioFeatureExtractor] --> AP[AudioPreprocessor]
    AFE --> MEL[MelSpectrogramExtractor]
    AFE --> MFCC[MFCCExtractor]
    AFE --> W2V[Wav2VecEncoder]
    AFE --> HUB[HuBERTEncoder]
    AFE --> SA[SpecAugmenter]

    AP --> RS[Resample 8k/16k/22k/44.1k]
    AP --> NRM[Normalize & DC Removal]
    AP --> PE[Pre-Emphasis Filter]
    AP --> FRM[Frame & Window]

    MEL --> FFT[Short-Time FFT]
    MEL --> FB[Mel Filterbank]
    MEL --> LOG[Log Compression]

    MFCC --> MEL
    MFCC --> DCT[Discrete Cosine Transform]
    MFCC --> DLT[Delta & Delta-Delta]

    W2V --> CNN[CNN Feature Encoder]
    W2V --> QNT[Gumbel Vector Quantizer]
    W2V --> CTX[Transformer Context Network]

    HUB --> CNN2[CNN Feature Encoder]
    HUB --> KM[K-Means Clustering]
    HUB --> MSK[Masked Prediction]

    SA --> FM[Frequency Masking]
    SA --> TM[Time Masking]
    SA --> TW[Time Warping]
```

## Key Components

### AudioPreprocessor
Handles raw audio normalization, resampling to target sample rate, DC offset removal, pre-emphasis filtering (coefficient 0.97), and framing with windowing (Hann/Hamming). Supports mono downmixing from stereo.

### MelSpectrogramExtractor
Computes mel-scaled spectrograms via STFT → mel filterbank → log compression. Configurable number of mel bands (default 80), FFT size (default 512), hop length (default 10ms), and frequency range.

### MFCCExtractor
Derives Mel Frequency Cepstral Coefficients from mel spectrograms via DCT. Supports delta and delta-delta computation for capturing temporal dynamics. Typically 13 static + 13 delta + 13 delta-delta = 39 features.

### Wav2VecEncoder
Self-supervised encoder from Baevski et al. (2020). Multi-layer CNN feature encoder → Gumbel vector quantizer → Transformer context network. Produces contextualized representations through contrastive learning on masked positions.

### HuBERTEncoder
Self-supervised encoder from Hsu et al. (2021). Predicts hidden units from k-means clustering of earlier-layer features. Iterative refinement: cluster assignments from iteration k become targets for iteration k+1.

### SpecAugmenter
Implements Park et al. (2019) SpecAugment: frequency masking (F=27), time masking (T=100), and time warping (W=80). Applied during training to improve model robustness.

## Interface Definitions

```typescript
interface FeatureConfig {
  sampleRate: number;             // Target sample rate (default: 16000)
  frameLength: number;            // Frame length in ms (default: 25)
  hopLength: number;              // Hop length in ms (default: 10)
  nMels: number;                  // Number of mel bands (default: 80)
  nMfcc: number;                  // Number of MFCC coefficients (default: 13)
  nFft: number;                   // FFT size (default: 512)
  fMin: number;                   // Min frequency for mel (default: 0)
  fMax: number | null;            // Max frequency for mel (default: sr/2)
  preEmphasis: number;            // Pre-emphasis coefficient (default: 0.97)
  useEnergy: boolean;             // Append energy feature
  addDeltas: boolean;             // Compute delta and delta-delta
  wav2vecModel?: string;          // Path to wav2vec 2.0 model
  hubertModel?: string;           // Path to HuBERT model
  augmentation: AugmentationConfig;
}

interface AugmentationConfig {
  enabled: boolean;
  freqMaskParam: number;          // SpecAugment F parameter (default: 27)
  timeMaskParam: number;          // SpecAugment T parameter (default: 100)
  numFreqMasks: number;           // Number of frequency masks (default: 2)
  numTimeMasks: number;           // Number of time masks (default: 2)
  timeWarpParam: number;          // Time warp W parameter (default: 80)
}

interface AudioBuffer {
  samples: Float32Array;
  sampleRate: number;
  channels: number;
  duration: number;
}

interface FeatureMatrix {
  data: Float32Array;
  rows: number;                   // Time frames
  cols: number;                   // Feature dimension
  featureType: FeatureType;
  sampleRate: number;
  hopLength: number;
}

type FeatureType = "mel_spectrogram" | "mfcc" | "log_filterbank"
                 | "wav2vec" | "hubert" | "raw_waveform";

interface StreamingFeatures {
  features: FeatureMatrix;
  isComplete: boolean;
  bufferedFrames: number;
}
```

## Configuration

```yaml
audioFeatureExtractor:
  sampleRate: 16000
  frameLength: 25
  hopLength: 10
  nMels: 80
  nMfcc: 13
  nFft: 512
  fMin: 0
  fMax: null
  preEmphasis: 0.97
  useEnergy: true
  addDeltas: true
  augmentation:
    enabled: true
    freqMaskParam: 27
    timeMaskParam: 100
    numFreqMasks: 2
    numTimeMasks: 2
    timeWarpParam: 80
  wav2vecModel: "models/wav2vec2-base"
  hubertModel: "models/hubert-base"
```

## Testing Strategy

1. **Mel spectrogram verification** against librosa reference values
2. **MFCC validation** comparing output with scipy/librosa golden outputs
3. **Resampling fidelity** testing 8kHz→16kHz→44.1kHz round-trips
4. **SpecAugment** verifying mask dimensions and coverage statistics
5. **Streaming parity** ensuring streaming matches batch within tolerance
6. **wav2vec/HuBERT** testing feature dimensions and encoding consistency
7. **Edge cases** — empty audio, single-sample, very long recordings, DC offset

## References

- Baevski et al. (2020) — *wav2vec 2.0: Self-Supervised Learning of Speech Representations* (NeurIPS)
- Hsu et al. (2021) — *HuBERT: Self-Supervised Speech Representation Learning by Masked Prediction* (IEEE/ACM TASLP)
- Park et al. (2019) — *SpecAugment: A Simple Data Augmentation Method for ASR* (Interspeech)
- Stevens & Volkmann (1940) — *The Relation of Pitch to Frequency: A Revised Scale*
- Davis & Mermelstein (1980) — *Comparison of Parametric Representations for Monosyllabic Word Recognition*

---

[⬅️ Phase 61.5 DataCurationOrchestrator](Phase-61-Data-Curation-Orchestrator) · [➡️ Phase 62.2 SpeechRecognizer](Phase-62-Speech-Recognizer) · [🏠 Home](Home)
