# Phase 62.2 — SpeechRecognizer

## Overview

The SpeechRecognizer implements end-to-end automatic speech recognition (ASR) supporting CTC decoding, attention-based sequence-to-sequence models, Conformer architecture, and Whisper-style multilingual recognition. Includes language model rescoring, beam search, and streaming recognition with partial hypotheses.

**Issue**: [#1163](https://github.com/web3guru888/asi-build/issues/1163)  
**Discussions**: [S&T #1169](https://github.com/web3guru888/asi-build/discussions/1169) · [Q&A #1170](https://github.com/web3guru888/asi-build/discussions/1170)  
**Phase Planning**: [#1161](https://github.com/web3guru888/asi-build/discussions/1161)

## Architecture

```mermaid
graph TB
    SR[SpeechRecognizer] --> AE[AudioEncoder]
    SR --> AD[ASRDecoder]
    SR --> CTC[CTCDecoder]
    SR --> LMR[LanguageModelRescorer]
    SR --> TOK[SpeechTokenizer]
    SR --> STR[StreamingController]

    AE --> SUB[Conv Subsampling 4x]
    AE --> CB1[Conformer Block 1]
    AE --> CB2[Conformer Block 2]
    AE --> CBN[Conformer Block N]

    CB1 --> FF1[Feed-Forward 1]
    CB1 --> MHSA[Multi-Head Self-Attention]
    CB1 --> CONV[Convolution Module]
    CB1 --> FF2[Feed-Forward 2]

    AD --> TFD[Transformer Decoder]
    AD --> PROJ[Output Projection]
    AD --> BS[Beam Search]

    CTC --> GD[Greedy Decode]
    CTC --> PBS[Prefix Beam Search]

    LMR --> SF[Shallow Fusion]
    LMR --> RS[N-best Rescoring]

    STR --> EP[Endpoint Detector]
    STR --> CB[Chunk Buffer]
    STR --> PH[Partial Hypotheses]
```

## Key Components

### AudioEncoder (Conformer)
Stack of Conformer blocks (Gulati et al. 2020) with convolution subsampling. Each block: Feed-Forward → Multi-Head Self-Attention → Convolution Module → Feed-Forward, with half-step residuals. Captures both local and global dependencies.

### CTCDecoder
Connectionist Temporal Classification (Graves et al. 2006). Supports greedy decoding (O(T)) and prefix beam search (O(T·B·V)). Handles blank token collapsing and repeated character merging.

### ASRDecoder
Transformer-based autoregressive decoder with cross-attention to encoder output. Joint CTC-Attention decoding (Kim et al. 2017) combines CTC prefix score with attention score for improved accuracy.

### LanguageModelRescorer
External language model integration via shallow fusion (interpolating LM scores during beam search) or N-best rescoring (re-ranking completed hypotheses). Supports n-gram and neural LMs.

### StreamingController
Manages chunk-based streaming ASR with configurable left/right context. Implements endpoint detection based on silence duration and energy thresholds. Produces stable (finalized) and unstable (tentative) partial transcriptions.

### SpeechTokenizer
BPE-based or character-level tokenization for ASR output vocabulary. Handles multi-language vocabularies for Whisper-style models.

## Interface Definitions

```typescript
interface ASRConfig {
  modelType: "ctc" | "attention" | "hybrid" | "whisper";
  encoderLayers: number;          // Conformer blocks (default: 12)
  encoderDim: number;             // Hidden dimension (default: 256)
  decoderLayers: number;          // Decoder layers (default: 6)
  numHeads: number;               // Attention heads (default: 4)
  convKernelSize: number;         // Conformer conv kernel (default: 31)
  vocabSize: number;
  ctcWeight: number;              // CTC weight in hybrid (default: 0.3)
  beamSize: number;               // Beam width (default: 10)
  language?: string;              // ISO 639-1 code
  streaming: StreamingConfig;
  lmConfig?: LMRescoringConfig;
}

interface StreamingConfig {
  enabled: boolean;
  chunkSizeMs: number;            // Chunk size (default: 640ms)
  leftContext: number;
  rightContext: number;
  endpointingConfig: EndpointingConfig;
}

interface TranscriptionResult {
  text: string;
  tokens: TokenInfo[];
  confidence: number;
  language?: string;
  duration: number;
  processingTime: number;
  alternatives?: AlternativeTranscription[];
}

interface PartialTranscription {
  stableText: string;
  unstableText: string;
  isFinal: boolean;
  confidence: number;
}

interface TokenInfo {
  token: string;
  startTime: number;
  endTime: number;
  confidence: number;
}

interface LanguageDetection {
  language: string;
  confidence: number;
  topK: Array<{ language: string; probability: number }>;
}
```

## Configuration

```yaml
speechRecognizer:
  modelType: hybrid
  encoderLayers: 12
  encoderDim: 256
  decoderLayers: 6
  numHeads: 4
  convKernelSize: 31
  ctcWeight: 0.3
  beamSize: 10
  streaming:
    enabled: true
    chunkSizeMs: 640
    leftContext: 64
    rightContext: 8
    endpointing:
      silenceDurationMs: 700
      maxUtteranceDurationMs: 30000
  lm:
    enabled: true
    type: "ngram"
    weight: 0.5
    path: "models/lm-4gram.arpa"
```

## Testing Strategy

1. **CTC decoding** — verify greedy and beam search against known logit sequences
2. **Conformer forward pass** — test output dimensions and attention masking
3. **Streaming parity** — streaming vs. batch WER within 1% relative
4. **Beam search** — verify LM rescoring improves hypotheses
5. **Language detection** — multilingual identification accuracy
6. **Timestamp alignment** — word-level timestamps vs. forced alignment reference
7. **Edge cases** — empty audio, noise-only, very short utterances, code-switching

## References

- Graves et al. (2006) — *Connectionist Temporal Classification* (ICML)
- Gulati et al. (2020) — *Conformer: Convolution-augmented Transformer for Speech Recognition* (Interspeech)
- Radford et al. (2023) — *Robust Speech Recognition via Large-Scale Weak Supervision* (Whisper, ICML)
- Chan et al. (2016) — *Listen, Attend and Spell* (LAS, ICASSP)
- Kim et al. (2017) — *Joint CTC-Attention Based End-to-End Speech Recognition* (IEEE/ACM TASLP)
- Graves (2012) — *Sequence Transduction with Recurrent Neural Networks* (RNN-T)

---

[⬅️ Phase 62.1 AudioFeatureExtractor](Phase-62-Audio-Feature-Extractor) · [➡️ Phase 62.3 SpeakerAnalyzer](Phase-62-Speaker-Analyzer) · [🏠 Home](Home)
