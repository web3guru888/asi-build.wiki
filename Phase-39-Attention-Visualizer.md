# Phase 39.4 — AttentionVisualizer

## Overview

The **AttentionVisualizer** provides visualization and analysis of attention mechanisms, including attention flow (Abnar & Zuidema 2020), GradCAM (Selvaraju et al. 2017), and Layer-wise Relevance Propagation (Bach et al. 2015).

## Architecture

```
┌──────────────────────────────────────────────┐
│         AttentionVisualizer                  │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ AttentionFlow    │  │ GradCAM         │   │
│  │ -rollout()       │  │ -class_discrim  │   │
│  │ -attention_graph │  │ -guided_gradcam │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     LRPEngine                      │      │
│  │  -epsilon_rule                     │      │
│  │  -gamma_rule                       │      │
│  │  -composite_rules                  │      │
│  └──────────────────┬──────────────────┘      │
│  ┌──────────────────┴──────────────────┐      │
│  │     VisualizationRenderer          │      │
│  │  -heatmap  -saliency_map           │      │
│  │  -attention_matrix  -token_highlight│      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## References

- Abnar & Zuidema, "Quantifying Attention Flow in Transformers" (ACL 2020)
- Selvaraju et al., "Grad-CAM: Visual Explanations from Deep Networks" (ICCV 2017)
- Bach et al., "On Pixel-Wise Explanations by Layer-Wise Relevance Propagation" (PLoS ONE 2015)
