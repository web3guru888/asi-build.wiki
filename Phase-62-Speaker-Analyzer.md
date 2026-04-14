# Phase 62.3 — SpeakerAnalyzer

## Overview

The SpeakerAnalyzer extracts speaker embeddings (x-vectors, ECAPA-TDNN), performs speaker verification and identification, conducts speaker diarization (who spoke when), and includes voice activity detection (VAD). Designed for both offline analysis and real-time streaming speaker tracking.

**Issue**: [#1164](https://github.com/web3guru888/asi-build/issues/1164)  
**Discussions**: [S&T #1171](https://github.com/web3guru888/asi-build/discussions/1171) · [Q&A #1172](https://github.com/web3guru888/asi-build/discussions/1172)  
**Phase Planning**: [#1161](https://github.com/web3guru888/asi-build/discussions/1161)

## Architecture

```mermaid
graph TB
    SA[SpeakerAnalyzer] --> SEE[SpeakerEmbeddingExtractor]
    SA --> SV[SpeakerVerifier]
    SA --> SD[SpeakerDiarizer]
    SA --> VAD[VoiceActivityDetector]
    SA --> SDB[SpeakerEnrollmentDB]

    SEE --> XV[XVectorModel]
    SEE --> EC[ECAPATDNNModel]

    XV --> TDNN[TDNN Layers]
    XV --> SP[Statistics Pooling]
    XV --> EMB1[Embedding Layer]

    EC --> SE[SE-Res2Net Blocks]
    EC --> ASP[Attentive Stats Pooling]
    EC --> EMB2[Embedding Layer]

    SV --> COS[Cosine Similarity]
    SV --> PLDA[PLDA Scoring]
    SV --> NORM[Score Normalization]

    SD --> SEG[Segmentation]
    SD --> CLU[Clustering]
    SD --> REF[Refinement]

    CLU --> SC[Spectral Clustering]
    CLU --> AGG[Agglomerative Clustering]
    CLU --> VBH[VB-HMM Resegmentation]

    VAD --> EVAD[Energy-Based VAD]
    VAD --> NVAD[Neural VAD]
    VAD --> SMT[Decision Smoothing]

    SDB --> ENR[Enrollment]
    SDB --> SRC[Search / Retrieval]
```

## Key Components

### SpeakerEmbeddingExtractor
Extracts fixed-dimensional speaker embeddings from variable-length audio. Supports two architectures:
- **x-vectors** (Snyder et al. 2018): TDNN layers → statistics pooling → embedding layers
- **ECAPA-TDNN** (Desplanques et al. 2020): SE-Res2Net blocks → attentive statistics pooling → embedding layer (state-of-the-art)

### SpeakerVerifier
Compares speaker embeddings to determine if two audio segments are from the same speaker. Scoring methods: cosine similarity (fast, simple) or PLDA (probabilistic, more accurate). Includes score normalization (s-norm, z-norm) for calibrated decision thresholds.

### SpeakerDiarizer
Determines "who spoke when" in multi-speaker audio. Pipeline: VAD → segmentation → embedding extraction → clustering → optional resegmentation. Supports spectral clustering, agglomerative clustering, and VB-HMM resegmentation.

### VoiceActivityDetector
Detects speech vs. non-speech regions. Energy-based (fast, no model) and neural (more accurate, handles noise). Decision smoothing with minimum duration constraints for speech and silence segments.

### SpeakerEnrollmentDB
Persistent speaker enrollment database. Stores speaker profiles (centroid embedding from multiple enrollment samples). Supports nearest-neighbor search for speaker identification.

## Interface Definitions

```typescript
interface SpeakerConfig {
  embeddingModel: "x-vector" | "ecapa-tdnn";
  embeddingDim: number;           // Default: 192
  scoringMethod: "cosine" | "plda";
  verificationThreshold: number;  // Default: 0.5
  diarization: DiarizationConfig;
  vad: VADConfig;
  maxSpeakers?: number;
}

interface DiarizationConfig {
  clusteringMethod: "spectral" | "agglomerative" | "vbhmm";
  minSegmentDuration: number;     // Min segment in seconds (default: 0.5)
  overlapDetection: boolean;
  clusteringThreshold: number;    // Default: 0.7
}

interface VADConfig {
  method: "energy" | "neural" | "hybrid";
  energyThreshold: number;        // dB threshold (default: -35)
  minSpeechDuration: number;      // ms (default: 250)
  minSilenceDuration: number;     // ms (default: 300)
  speechPad: number;              // ms (default: 30)
}

interface SpeakerEmbedding {
  vector: Float32Array;
  speakerId?: string;
  quality: number;
  duration: number;
}

interface VerificationResult {
  isMatch: boolean;
  score: number;
  threshold: number;
  confidence: number;
}

interface DiarizationResult {
  segments: SpeakerSegment[];
  numSpeakers: number;
  timeline: DiarizationTimeline;
}

interface SpeakerSegment {
  speakerId: string;
  startTime: number;
  endTime: number;
  confidence: number;
  isOverlap: boolean;
}

interface VADResult {
  segments: VADSegment[];
  speechRatio: number;
}

interface VADSegment {
  startTime: number;
  endTime: number;
  isSpeech: boolean;
  energy: number;
}
```

## Configuration

```yaml
speakerAnalyzer:
  embeddingModel: ecapa-tdnn
  embeddingDim: 192
  scoringMethod: cosine
  verificationThreshold: 0.5
  diarization:
    clusteringMethod: spectral
    minSegmentDuration: 0.5
    overlapDetection: true
    clusteringThreshold: 0.7
    maxSpeakers: null
  vad:
    method: hybrid
    energyThreshold: -35
    minSpeechDuration: 250
    minSilenceDuration: 300
    speechPad: 30
  enrollment:
    minSamples: 3
    centroidUpdate: incremental
```

## Testing Strategy

1. **Embedding extraction** — verify output dimensionality and L2-normalization
2. **Verification** — same-speaker pairs above threshold, different-speaker below
3. **Diarization** — DER (Diarization Error Rate) against reference annotations
4. **VAD accuracy** — precision/recall/F1 on labeled speech/silence data
5. **Enrollment/search** — persistence and nearest-neighbor retrieval correctness
6. **Overlap detection** — multi-speaker overlap identification
7. **Edge cases** — single speaker, silence-only, very short segments, background noise

## References

- Snyder et al. (2018) — *X-Vectors: Robust DNN Embeddings for Speaker Recognition* (ICASSP)
- Desplanques et al. (2020) — *ECAPA-TDNN: Emphasized Channel Attention, Propagation and Aggregation* (Interspeech)
- Park et al. (2020) — *VoxSRC: VoxCeleb Speaker Recognition Challenge* (Interspeech)
- Bredin et al. (2020) — *pyannote.audio: Neural Building Blocks for Speaker Diarization* (ICASSP)
- Prince & Elder (2007) — *Probabilistic Linear Discriminant Analysis for Speaker Verification*

---

[⬅️ Phase 62.2 SpeechRecognizer](Phase-62-Speech-Recognizer) · [➡️ Phase 62.4 AudioSynthesizer](Phase-62-Audio-Synthesizer) · [🏠 Home](Home)
