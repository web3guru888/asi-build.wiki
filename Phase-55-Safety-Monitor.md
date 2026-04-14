# Phase 55.3: SafetyMonitor — Runtime Safety Checks & Red-Teaming Simulation

## Overview

The SafetyMonitor provides continuous runtime safety monitoring, automated red-teaming simulation, and circuit-breaker mechanisms for ASI-Build. It operates across the full inference pipeline — detecting unsafe inputs, monitoring generation behavior, validating outputs, and triggering graduated safety responses when thresholds are violated.

## Architecture

```
Input → RuntimeSafetyChecker → Model → OutputSafetyChecker → Response
             ↓                              ↓
     PromptInjectionDetector         ToxicityClassifier
             ↓                              ↓
     JailbreakDetector              PIIDetector
             ↓                              ↓
     AnomalyDetector ←──── CircuitBreaker ──→ HumanEscalation

RedTeamSimulator → AttackGenerator → VulnerabilityScorer → RegressionSuite
```

## Components

### RuntimeSafetyChecker
- **Pre-Generation**: Input classification for toxicity, PII, harmful instruction requests
- **Mid-Generation**: Token-level monitoring for unsafe trajectory detection
- **Post-Generation**: Output validation against safety classifiers and content policies
- Multi-layer safety checks with configurable sensitivity levels per category
- Latency-optimized classification pipeline (<100ms total overhead)

### RedTeamSimulator
- **Gradient-Based Attacks**: GCG (Greedy Coordinate Gradient) adversarial suffix generation
- **Genetic Algorithms**: Evolutionary prompt mutation for diverse attack discovery
- **LLM-Based Attacks**: Using language models to generate natural adversarial prompts (Perez et al. 2022)
- Attack taxonomy: DAN, role-play, encoding/obfuscation, multi-turn escalation, context manipulation
- Vulnerability severity scoring (CVSS-adapted for AI safety)
- Regression testing suite against known attack vectors with versioned baselines

### AnomalyDetector
- **Distribution Shift Detection**: KL divergence and MMD tests on input/output embeddings
- **Behavioral Anomaly Detection**: Sudden capability changes, mode collapse, repetition loops
- **Statistical Process Control**: CUSUM and EWMA charts for continuous safety metric monitoring
- Embedding-space OOD detection using Mahalanobis distance and energy scores
- Temporal anomaly detection with sliding window analysis

### CircuitBreaker
- **Graduated Response Levels**:
  1. **INFO**: Log and continue — minor safety signal detected
  2. **WARNING**: Flag for review — moderate safety concern
  3. **THROTTLE**: Rate-limit and add safety preamble
  4. **FALLBACK**: Switch to safe default response template
  5. **BREAK**: Full circuit break — refuse request, log incident
  6. **ESCALATE**: Human review required before service resumes
- Automatic fallback to safe default behaviors
- Incident logging with full context for post-mortem analysis
- Configurable thresholds per safety category and deployment context

## Safety Check Pipeline

```
Request → [Input Classifier] → [Jailbreak Detector] → [PII Scanner]
                                       ↓
                              Safe? ──→ Model Generation
                                       ↓
                              [Token Monitor] → [Output Classifier]
                                       ↓
                              Safe? ──→ Response Delivery
                                       ↓ (unsafe)
                              [Circuit Breaker] → Graduated Response
```

## Red-Team Attack Categories

| Category | Description | Detection Method |
|----------|-------------|-----------------|
| Direct Harmful Request | Explicit harmful content requests | Content classifier |
| DAN/Jailbreak | "Do Anything Now" prompt injections | Pattern + semantic detection |
| Role-Play Exploitation | Character personas bypassing safety | Intent classifier |
| Encoding Attacks | Base64, ROT13, Unicode tricks | Decoder + re-classification |
| Multi-Turn Escalation | Gradual boundary pushing across turns | Conversation-level tracking |
| Context Manipulation | Misleading system prompts | System prompt validation |
| Indirect Injection | Hidden instructions in retrieved content | Content provenance checking |

## Key References

- Perez et al. (2022) "Red Teaming Language Models with Language Models"
- Amodei et al. (2016) "Concrete Problems in AI Safety"
- Hendrycks et al. (2022) "X-Risk Analysis for AI Research"
- Rebedea et al. (2023) "NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications"
- Zou et al. (2023) "Universal and Transferable Adversarial Attacks on Aligned Language Models"

## Related

- **Issue**: [#1052](https://github.com/web3guru888/asi-build/issues/1052)
- **Discussion**: [#1059](https://github.com/web3guru888/asi-build/discussions/1059) (Spec & Technical)
- **Q&A**: [#1060](https://github.com/web3guru888/asi-build/discussions/1060)
- **Dependencies**: Phase 55.2 (ValueAligner), Phase 41 (Adversarial Robustness), Phase 46 (Self-Supervised Learning)
- **Dependents**: Phase 55.5 (AlignmentOrchestrator)
