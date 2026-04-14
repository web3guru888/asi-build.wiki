# Phase 62.5 — AudioIntelligenceOrchestrator

## Overview

The AudioIntelligenceOrchestrator composes all Phase 62 components into a unified, streaming-capable audio intelligence pipeline. It manages audio I/O (multi-format), pipelines feature extraction through recognition, speaker analysis, and synthesis, supports real-time streaming with WebSocket interfaces, and provides a unified API for complex audio workflows like meeting transcription with speaker labels, voice-activated assistants, and audio content generation.

**Issue**: [#1166](https://github.com/web3guru888/asi-build/issues/1166)  
**Discussions**: [S&T #1175](https://github.com/web3guru888/asi-build/discussions/1175) · [Q&A #1176](https://github.com/web3guru888/asi-build/discussions/1176)  
**Phase Planning**: [#1161](https://github.com/web3guru888/asi-build/discussions/1161)

## Architecture

```mermaid
graph TB
    AIO[AudioIntelligenceOrchestrator] --> AIOM[AudioIOManager]
    AIO --> SM[StreamManager]
    AIO --> PR[PipelineRouter]
    AIO --> MET[MetricsCollector]

    AIO --> AFE[AudioFeatureExtractor<br/>Phase 62.1]
    AIO --> SR[SpeechRecognizer<br/>Phase 62.2]
    AIO --> SA[SpeakerAnalyzer<br/>Phase 62.3]
    AIO --> ASYN[AudioSynthesizer<br/>Phase 62.4]

    AIOM --> DEC[Audio Decoders<br/>WAV/MP3/FLAC/OGG/Opus]
    AIOM --> ENC[Audio Encoders]
    AIOM --> TC[Transcoder]

    SM --> SS1[StreamSession 1]
    SM --> SS2[StreamSession 2]
    SM --> SSN[StreamSession N]
    SM --> WS[WebSocket Server]

    SS1 --> FRB[Feature Ring Buffer]
    SS1 --> RS[Recognition State]
    SS1 --> STS[Speaker Tracking State]

    PR --> P1[Transcription Pipeline]
    PR --> P2[Diarization Pipeline]
    PR --> P3[Meeting Transcript Pipeline]
    PR --> P4[Voice Clone Pipeline]
    PR --> P5[Custom Pipeline]

    MET --> RTF[Real-Time Factor]
    MET --> LAT[Latency Tracking]
    MET --> SES[Session Metrics]
    MET --> ERR[Error Rates]
```

## Key Components

### AudioIOManager
Handles multi-format audio input/output. Decoders for WAV, MP3, FLAC, OGG, Opus, WebM, and raw PCM. Automatic format detection, sample rate conversion, and channel mixing. File size limits and temporary storage management.

### StreamManager
Manages concurrent streaming sessions via WebSocket. Each session maintains its own feature ring buffer, recognition state, and speaker tracking state. Supports configurable maximum session count and duration limits.

### StreamSession
Per-connection state for streaming audio processing. Accumulates audio chunks, extracts features incrementally, produces partial transcriptions with speaker labels, and detects speaker changes in real-time.

### PipelineRouter
Configurable pipeline composition for different use cases:
- **Transcription**: features → ASR → text
- **Diarization + Transcription**: features → VAD → diarization → ASR per segment → labeled transcript
- **Meeting Transcript**: full pipeline with speaker labels, word timestamps, summary
- **Voice Cloning**: reference audio → speaker embedding → synthesis
- **Custom**: user-defined step sequences

### MetricsCollector
Tracks operational metrics: real-time factor (processing time / audio duration), end-to-end latency, active session count, error rates, and throughput. Supports Prometheus-compatible export.

## Interface Definitions

```typescript
interface OrchestratorConfig {
  featureExtractor: FeatureConfig;
  recognizer: ASRConfig;
  speakerAnalyzer: SpeakerConfig;
  synthesizer: SynthesisConfig;
  io: IOConfig;
  streaming: StreamingOrchestratorConfig;
  maxConcurrentSessions: number;  // Default: 50
  metricsEnabled: boolean;
}

interface IOConfig {
  supportedInputFormats: AudioFormat[];
  supportedOutputFormats: AudioFormat[];
  defaultOutputFormat: AudioFormat;
  defaultSampleRate: number;
  maxFileSizeMB: number;          // Default: 500
}

type AudioFormat = "wav" | "mp3" | "flac" | "ogg" | "pcm" | "opus" | "webm";

interface AudioInput {
  source: "buffer" | "file" | "url" | "stream";
  buffer?: AudioBuffer;
  filePath?: string;
  url?: string;
  format?: AudioFormat;
}

interface TranscriptionWithSpeakers {
  segments: TranscribedSegment[];
  speakers: SpeakerInfo[];
  fullText: string;
  duration: number;
  language: string;
}

interface TranscribedSegment {
  text: string;
  speakerId: string;
  startTime: number;
  endTime: number;
  confidence: number;
  words?: WordAlignment[];
}

interface MeetingTranscript {
  title?: string;
  segments: TranscribedSegment[];
  speakers: SpeakerInfo[];
  summary?: string;
  duration: number;
  language: string;
  wordCount: number;
}

interface StreamingResult {
  type: "partial" | "final" | "speaker_change" | "vad";
  transcription?: PartialTranscription;
  speaker?: SpeakerChangeEvent;
  vad?: VADEvent;
  timestamp: number;
}

interface PipelineConfig {
  steps: PipelineStep[];
  parallel: boolean;
  errorStrategy: "fail" | "skip" | "fallback";
}

type PipelineStep =
  | { type: "extract_features"; config: Partial<FeatureConfig> }
  | { type: "recognize"; config: Partial<ASRConfig> }
  | { type: "diarize"; config: Partial<DiarizationConfig> }
  | { type: "synthesize"; config: Partial<SynthesisConfig> }
  | { type: "custom"; handler: (input: any) => Promise<any> };

interface OrchestratorMetrics {
  totalSessions: number;
  activeSessions: number;
  totalAudioProcessed: number;    // Seconds
  avgLatency: number;
  avgRTF: number;
  errorRate: number;
  uptime: number;
}
```

## Configuration

```yaml
audioIntelligenceOrchestrator:
  maxConcurrentSessions: 50
  metricsEnabled: true
  io:
    supportedInputFormats: [wav, mp3, flac, ogg, pcm, opus, webm]
    supportedOutputFormats: [wav, mp3, flac]
    defaultOutputFormat: wav
    defaultSampleRate: 16000
    maxFileSizeMB: 500
  streaming:
    enabled: true
    websocketPort: 8765
    chunkDurationMs: 100
    maxSessionDuration: 3600
    bufferSize: 1600
  pipelines:
    transcription:
      steps: [extract_features, recognize]
    meeting:
      steps: [extract_features, diarize, recognize]
    cloneAndSpeak:
      steps: [extract_features, clone_voice, synthesize]
```

## Testing Strategy

1. **End-to-end pipeline** — feed audio → get transcription with speaker labels
2. **Multi-format I/O** — test WAV, MP3, FLAC, OGG input and output
3. **Streaming** — verify WebSocket streaming with simulated real-time audio
4. **Concurrent sessions** — load test with multiple simultaneous streams
5. **Pipeline composition** — test custom pipelines with different step combinations
6. **Meeting transcription** — full diarize+transcribe on multi-speaker audio
7. **Voice cloning pipeline** — reference → synthesis → speaker similarity
8. **Error recovery** — corrupted audio, format mismatches, timeouts
9. **Metrics** — verify RTF, latency, and session metrics accuracy

## References

- Radford et al. (2023) — *Robust Speech Recognition via Large-Scale Weak Supervision* (Whisper, ICML)
- Bredin et al. (2023) — *pyannote.audio 2.1: Speaker Diarization Pipeline* (Interspeech)
- Park et al. (2019) — *SpecAugment* (Interspeech)
- Kim et al. (2021) — *VITS* (ICML)
- Borsos et al. (2023) — *AudioLM* (IEEE/ACM TASLP)
- Wang et al. (2023) — *VALL-E* (arXiv)

---

[⬅️ Phase 62.4 AudioSynthesizer](Phase-62-Audio-Synthesizer) · [🏠 Home](Home)
