# Phase 39.2 — ConceptExplainer

## Overview

The **ConceptExplainer** implements concept-based interpretability methods including Testing with Concept Activation Vectors (TCAV, Kim et al. 2018) and Concept Bottleneck Models (Koh et al. 2020). Provides human-aligned explanations in terms of high-level concepts rather than raw features.

## Architecture

```
┌──────────────────────────────────────────────┐
│           ConceptExplainer                   │
│  ┌─────────────────┐  ┌──────────────────┐   │
│  │ TCAVAnalyzer     │  │ ConceptBottleneck│   │
│  │ -learn_CAV()     │  │ -concept_layer   │   │
│  │ -directional_drv │  │ -joint_training  │   │
│  │ -statistical_test│  │ -intervention    │   │
│  └────────┬────────┘  └────────┬─────────┘   │
│  ┌────────┴─────────────────────┴──────┐      │
│  │     ConceptDiscovery               │      │
│  │  -ACE (Automated Concept Expl.)    │      │
│  │  -NetDissect                       │      │
│  │  -Concept clustering               │      │
│  └──────────────────┬──────────────────┘      │
│  ┌──────────────────┴──────────────────┐      │
│  │     ConceptLibrary                 │      │
│  │  -predefined_concepts              │      │
│  │  -user_defined_concepts            │      │
│  │  -concept_hierarchy                │      │
│  └─────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## References

- Kim et al., "Interpretability Beyond Feature Attribution: TCAV" (ICML 2018)
- Koh et al., "Concept Bottleneck Models" (ICML 2020)
- Ghorbani et al., "Towards Automatic Concept-based Explanations" (NeurIPS 2019)
