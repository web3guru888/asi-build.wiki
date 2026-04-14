# Phase 56.2: Concept Explainer

## Overview

The ConceptExplainer provides high-level concept-based explanations for model behavior using Testing with Concept Activation Vectors (TCAV), Concept Bottleneck Models, and automated concept discovery. Instead of raw feature attribution, it explains predictions in terms of human-understandable concepts.

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                  ConceptExplainer                    │
├─────────────────────────────────────────────────────┤
│  ┌───────────────────┐  ┌─────────────────────────┐ │
│  │ TCAVEngine         │  │ ConceptBottleneck       │ │
│  │  - concept probes  │  │  - concept predictors   │ │
│  │  - CAV training    │  │  - bottleneck layer     │ │
│  │  - sensitivity     │  │  - concept interventions│ │
│  └────────┬──────────┘  └────────────┬────────────┘ │
│  ┌────────┴──────────┐  ┌────────────┴────────────┐ │
│  │ ConceptDiscovery   │  │ SemanticMapper          │ │
│  │  - ACE clustering  │  │  - concept taxonomy     │ │
│  │  - NetDissect      │  │  - NL descriptions      │ │
│  │  - concept search  │  │  - concept hierarchy    │ │
│  └────────┬──────────┘  └────────────┬────────────┘ │
│           └──────────┬───────────────┘              │
│              ┌───────┴────────┐                     │
│              │ConceptEvaluator │                     │
│              │  - completeness │                     │
│              │  - coherence    │                     │
│              │  - fidelity     │                     │
│              └────────────────┘                     │
└─────────────────────────────────────────────────────┘
```

## TCAV (Testing with Concept Activation Vectors)

Kim et al. (2018) introduced TCAV for quantifying model sensitivity to high-level concepts.

### Algorithm
1. **Collect concept examples**: Gather positive and negative examples for concept C
2. **Extract activations**: Pass examples through model, collect activations at layer l
3. **Train CAV**: Fit linear classifier separating concept from non-concept activations
4. **Compute sensitivity**: Calculate directional derivative of prediction along CAV direction
5. **Statistical test**: Compare TCAV score against random concept null distribution

### TCAV Score
```
TCAV_Q,C,k,l = |{x ∈ X_k : S_{C,k,l}(x) > 0}| / |X_k|
```
Where S is the directional derivative of class k prediction in the direction of concept C at layer l.

### Configuration
```typescript
interface TCAVConfig {
  layers: string[];              // Target layers for CAV training
  numRandomConcepts: number;     // For statistical testing (default: 500)
  cavClassifier: 'linear_svm' | 'logistic_regression';
  significanceLevel: number;     // p-value threshold (default: 0.05)
  minConceptAccuracy: number;    // CAV quality threshold (default: 0.6)
}
```

## Concept Bottleneck Models

Koh et al. (2020) introduce models that predict intermediate concept labels before making final predictions.

### Architecture
```
Input → Concept Predictor → [c₁, c₂, ..., cₙ] → Task Predictor → Output
```

### Modes
- **Independent**: Concept predictor and task predictor trained separately
- **Sequential**: Task predictor trained on ground-truth concepts
- **Joint**: End-to-end training with concept supervision
- **Hybrid**: Combine concept predictions with residual features

### Concept Interventions
At inference time, experts can correct concept predictions to observe the effect on final output, enabling interactive debugging and explanation.

```typescript
interface ConceptIntervention {
  conceptName: string;
  originalPrediction: number;
  correctedValue: number;
  impactOnOutput: PredictionDelta;
}
```

## Automated Concept-based Explanations (ACE)

Ghorbani et al. (2019) discover concepts automatically without human-defined concept sets.

### Pipeline
1. **Segment**: Break input images into multi-resolution segments
2. **Embed**: Extract activations for all segments
3. **Cluster**: Group similar activation patterns (k-means, DBSCAN)
4. **Filter**: Remove outlier and incoherent clusters
5. **Score**: Compute TCAV importance for each discovered concept
6. **Name**: Map clusters to human-readable descriptions

## Network Dissection

Bau et al. (2017) quantify neuron-concept alignment by measuring IoU between neuron activation maps and concept annotations.

### Metrics
- **IoU Score**: Intersection over Union of neuron activation vs concept mask
- **Concept Purity**: How specifically a neuron responds to a single concept
- **Concept Coverage**: Fraction of concepts that have aligned neurons

## Concept Evaluation Metrics

| Metric | Description | Formula |
|--------|-------------|---------|
| Completeness | Do concepts suffice to predict output? | Accuracy using only concept predictions |
| Coherence | Are concept examples semantically similar? | Intra-cluster similarity score |
| Fidelity | Does concept explanation match model behavior? | Correlation of concept importance with ablation effect |
| Separability | Can concepts be linearly separated? | CAV classifier accuracy |

## API Reference

```typescript
interface IConceptExplainer {
  defineConcept(name: string, positive: Tensor[], negative: Tensor[], layer?: string): Promise<ConceptDefinition>;
  computeTCAV(model: IModel, concept: ConceptDefinition, targetClass: string): Promise<TCAVResult>;
  discoverConcepts(model: IModel, dataset: Dataset, options?: ConceptDiscoveryOptions): Promise<DiscoveredConcept[]>;
  explainWithConcepts(model: IModel, input: Tensor, concepts: ConceptDefinition[]): Promise<ConceptExplanation>;
}
```

## References

- Kim, B., et al. (2018). Interpretability Beyond Feature Attribution: Quantitative Testing with Concept Activation Vectors (TCAV). ICML.
- Koh, P. W., et al. (2020). Concept Bottleneck Models. ICML.
- Ghorbani, A., Wexler, J., Zou, J., & Kim, B. (2019). Towards Automatic Concept-based Explanations. NeurIPS.
- Bau, D., et al. (2017). Network Dissection: Quantifying Interpretability of Deep Visual Representations. CVPR.
- Yeh, C. K., et al. (2020). On Completeness-aware Concept-Based Explanations in Deep Neural Networks. NeurIPS.

## Related

- [Phase 56.1: Feature Attributor](Phase-56-Feature-Attributor)
- [Phase 56.3: Attention Visualizer](Phase-56-Attention-Visualizer)
- [Phase 56.5: Interpretability Orchestrator](Phase-56-Interpretability-Orchestrator)
