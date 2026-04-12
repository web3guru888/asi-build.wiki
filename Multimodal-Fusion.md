# Multimodal Fusion (Planned)

> **Status**: Planned / In Design 🔮  
> **Discussion**: [#107 — Do we need a dedicated multimodal fusion layer?](https://github.com/web3guru888/asi-build/discussions/107)  
> **Issue**: [#108 — Add MultimodalFusionEngine with PerceptualState Blackboard entry](https://github.com/web3guru888/asi-build/issues/108)  
> **Related**: [Optimization Module](Optimization-Module) (existing VLA++ multimodal pipeline), [BCI](BCI), [Holographic UI](Holographic-UI)

---

## Overview

ASI:BUILD currently handles individual modalities well:

| Module | Modality | Key Output |
|--------|----------|-----------|
| `bci` | Neural (EEG) | Motor imagery class, P300 event, thought-to-text |
| `optimization` | Vision + Language + Action | VLA++ fused embedding, compressed model output |
| `holographic` | Spatial + Gesture + Gaze | 21-joint hand pose, gaze direction, scene objects |
| `consciousness` | Abstract cognitive state | IIT Φ, GWT broadcast, AST narrative |

What's missing: a **cross-modal fusion layer** that combines outputs from multiple modalities into a unified `PerceptualState` before writing to the Cognitive Blackboard.

---

## Proposed Architecture

```
bci module output ──────────────┐
                                │
optimization/VLA++ output ──────┼──→ MultimodalFusionEngine ──→ PerceptualState ──→ Blackboard
                                │         (temporal window              │
holographic gesture output ─────┘          = 50ms default)             │
                                                                        ↓
                                                          consciousness subscribes
                                                          reasoning subscribes
                                                          knowledge_graph subscribes
```

### PerceptualState

The `PerceptualState` is the unified output of the fusion layer — a single Blackboard entry that replaces multiple modality-specific events for downstream consumers:

```python
@dataclass
class PerceptualState:
    timestamp: float
    modalities_present: list[str]       # e.g. ["eeg", "vision", "gesture"]
    fused_embedding: np.ndarray         # unified 512-d representation
    modality_confidences: dict[str, float]  # per-modality quality score
    salience_score: float               # priority for GWT broadcast
    raw_inputs: dict[str, Any]          # optional: raw data for debugging
```

### Fusion Strategies

Three strategies are planned, in order of complexity:

**1. Late fusion** (simplest, MVP)
Each modality is encoded independently; fusion is a weighted average of embeddings. Weights are proportional to `modality_confidences`. No learned parameters.

**2. Attention-weighted fusion** (medium)
A cross-modal attention mechanism computes pairwise modality relevance before summing. Attention weights can be conditioned on the current `CognitiveState` from `bio_inspired` (e.g., high arousal → upweight EEG; high visual salience → upweight vision).

**3. Learned joint fusion** (advanced)
A small transformer-based model learns to fuse modalities jointly. Requires paired training data across modalities. Most expressive, least interpretable.

---

## Current Multimodal Capabilities

Until the `multimodal/` module is built, multimodal fusion is handled by the **`optimization/` module's VLA++ pipeline**:

```python
# src/asi_build/optimization/src/architecture.py
class VLAPlusPlus(nn.Module):
    """Vision-Language-Action++ multimodal model."""
    def __init__(self):
        self.vision_encoder = ...    # ResNet/ViT backbone
        self.language_encoder = ... # BERT/GPT-style
        self.action_decoder = ...   # Diffusion-based action generation
        self.bci_integration = ...  # EEG → action fusion
```

See [Optimization Module](Optimization-Module) for the existing VLA++ architecture.

---

## Neuroscience Motivation

The brain integrates modalities in the **Superior Temporal Sulcus (STS)** and **Superior Colliculus** using:

- **Temporal congruence**: stimuli within ~150ms are spatially merged
- **Inverse effectiveness**: near-threshold unimodal signals summate supralinearly
- **Predictive coding**: each modality provides evidence for a shared generative model

Key phenomenology this creates:
- McGurk effect: auditory /ga/ + visual /ba/ → perceived /da/ (impossible without cross-modal fusion)
- Rubber hand illusion: visual + tactile synchrony → body ownership transfer
- Cocktail party effect: auditory attention modulated by visual lip-reading

A neuroscience-grounded ASI:BUILD multimodal module should implement at minimum the temporal congruence rule and inverse effectiveness.

---

## Research Questions

1. **Temporal resolution**: EEG at 1KHz, camera at 30-90fps, proprioception at 100-500Hz. What's the right fusion window?
2. **Learned vs. rule-based**: Is a learned cross-modal attention worth the opacity for a research framework?
3. **CognitiveCycle placement**: Fusion belongs between `sensory` (Phase 1) and `perception` (Phase 2) in the planned [CognitiveCycle](CognitiveCycle).
4. **Blackboard schema**: One unified `PerceptualState` entry vs. multiple modality-specific entries?

---

## How to Contribute

See [Issue #108](https://github.com/web3guru888/asi-build/issues/108) for the full specification.

The minimum viable contribution:
1. Create `src/asi_build/multimodal/` with `MultimodalFusionEngine` (late fusion only)
2. Add `PerceptualState` dataclass
3. Add `MultimodalBlackboardAdapter` (50ms temporal window)
4. Write 20+ tests

Style references: [Federated-Learning](Federated-Learning), [Bio-Inspired](Bio-Inspired).

---

## Related Pages

- [Optimization Module](Optimization-Module) — existing VLA++ multimodal pipeline
- [BCI](BCI) — EEG/neural input source
- [Holographic UI](Holographic-UI) — spatial/gesture input source
- [Cognitive Blackboard](Cognitive-Blackboard) — where PerceptualState will be posted
- [CognitiveCycle](CognitiveCycle) — where fusion fits in the perception-action loop
- [Research Notes](Research-Notes) — cross-modal consciousness research direction
