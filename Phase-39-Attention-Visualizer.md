# Phase 39.4 — AttentionVisualizer

## Overview

The AttentionVisualizer makes transformer and attention-based model internals transparent through multiple visualization and analysis techniques. Implements attention rollout (Abnar & Zuidema 2020), GradCAM adapted for transformers (Selvaraju et al. 2017), Layer-wise Relevance Propagation (Bach et al. 2015), and BertViz-style multi-head visualization.

## Architecture

```
┌──────────────────────────────────────────────┐
│           AttentionVisualizer                │
│  ┌──────────┐  ┌──────────┐  ┌────────────┐ │
│  │Attention │  │ GradCAM  │  │   LRP      │ │
│  │ Rollout  │  │Transformer│  │  Engine    │ │
│  └────┬─────┘  └────┬─────┘  └─────┬──────┘ │
│       │              │              │        │
│  ┌────▼──────────────▼──────────────▼──────┐ │
│  │    Multi-Head Attention Extractor       │ │
│  │  (hook-based activation capture)        │ │
│  └────────────────┬────────────────────────┘ │
│                   │                          │
│  ┌────────────────▼────────────────────────┐ │
│  │    Visualization Renderer               │ │
│  │  (heatmap, bipartite, sankey)           │ │
│  └─────────────────────────────────────────┘ │
└──────────────────────────────────────────────┘
```

## Core Methods

| Method | Mechanism | Scope | Class-Specific? |
|--------|-----------|-------|-----------------|
| Attention Rollout | Matrix multiplication across layers | All tokens | No |
| Gradient Rollout | Gradient-weighted attention product | All tokens | Yes |
| GradCAM | Gradient × activation at target layer | Per layer | Yes |
| LRP (epsilon) | Backward relevance propagation | All layers | Yes |
| LRP (gamma) | Positive-evidence emphasis | All layers | Yes |

## API

```python
from asi_build.xai import AttentionVisualizer, VisualizationConfig

viz = AttentionVisualizer()

# Extract raw attention maps
maps = viz.extract_attention(model, input_tokens, layers=[0, 6, 11])
# maps[0].weights — (seq_len, seq_len) attention matrix

# Attention rollout
rollout = viz.compute_rollout(maps, method="standard")
# rollout.token_attributions — per-token importance

# Layer-wise Relevance Propagation
relevance = viz.compute_lrp(model, input_tokens, target_class=1, rule="epsilon")
# relevance.input_relevance — per-token relevance scores
# relevance.conservation_error — should be < 1e-4

# Render visualization
config = VisualizationConfig(render_format="heatmap")
image_bytes = viz.render(rollout, config)
```

## LRP Rules

| Rule | Formula | Use Case |
|------|---------|----------|
| epsilon | R_j = sum(a_j*w_jk / (z_k + eps*sign(z_k)) * R_k) | General purpose |
| gamma | R_j = sum(a_j*(w_jk + gamma*w_jk+) / (z_k + gamma*z_k+) * R_k) | Emphasize positive evidence |
| alpha-beta | alpha=1, beta=0: positive-only relevance propagation | Conservative attribution |

## Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `layers` | tuple | () | Layers to visualize (empty=all) |
| `heads` | tuple | () | Heads to visualize (empty=all) |
| `rollout_method` | str | "standard" | "standard" or "gradient_weighted" |
| `lrp_rule` | str | "epsilon" | "epsilon", "gamma", "alpha_beta" |
| `epsilon` | float | 1e-6 | LRP numerical stabilizer |
| `render_format` | str | "heatmap" | "heatmap", "bipartite", "sankey" |

## Conservation Property

LRP guarantees that total relevance is conserved across layers: the sum of input relevance equals the model output. The `conservation_error` field monitors this — values > 1e-4 indicate numerical issues.

## References

- Abnar & Zuidema (2020) — Quantifying Attention Flow in Transformers
- Selvaraju et al. (2017) — GradCAM: Visual Explanations from Deep Networks
- Bach et al. (2015) — On Pixel-Wise Explanations by Layer-Wise Relevance Propagation
- Vig (2019) — A Multiscale Visualization of Attention in the Transformer Model
- Chefer et al. (2021) — Transformer Interpretability Beyond Attention Visualization

## Related

- [Phase 39.1 — Feature Attributor](Phase-39-Feature-Attributor)
- [Phase 39.5 — Explainability Orchestrator](Phase-39-Explainability-Orchestrator)
- [Phase 28 — Attention Filter](Phase-28-Attention-Filter) — attention weight source
- [Phase 28 — Executive Controller](Phase-28-Executive-Controller) — cognitive attention patterns
- Issue #791 | Discussion #787
