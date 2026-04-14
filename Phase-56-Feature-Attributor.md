# Phase 56.1: Feature Attributor

## Overview

The FeatureAttributor provides model-agnostic and gradient-based feature attribution methods for explaining individual predictions. It implements LIME, SHAP (KernelSHAP, TreeSHAP, DeepSHAP), Integrated Gradients, and saliency map generation across tabular, text, and image modalities.

## Architecture

```
┌─────────────────────────────────────────────────┐
│                FeatureAttributor                 │
├─────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────────────────┐ │
│  │ LIMEExplainer│  │ SHAPExplainer            │ │
│  │  - tabular   │  │  - KernelSHAP            │ │
│  │  - text      │  │  - TreeSHAP              │ │
│  │  - image     │  │  - DeepSHAP              │ │
│  └──────┬───────┘  │  - GradientSHAP          │ │
│         │          └──────────┬───────────────┘ │
│  ┌──────┴───────┐  ┌─────────┴───────────────┐ │
│  │IntegratedGrad │  │ SaliencyMapper          │ │
│  │  - baseline   │  │  - vanilla gradient     │ │
│  │  - path integ │  │  - smooth grad          │ │
│  │  - convergence│  │  - Grad-CAM / Grad-CAM++│ │
│  └──────┬───────┘  └─────────┬───────────────┘ │
│         └─────────┬───────────┘                 │
│          ┌────────┴────────┐                    │
│          │ AttributionAggr │                    │
│          │  - global agg   │                    │
│          │  - feature rank │                    │
│          │  - interaction  │                    │
│          └─────────────────┘                    │
└─────────────────────────────────────────────────┘
```

## LIME (Local Interpretable Model-agnostic Explanations)

LIME (Ribeiro et al., 2016) generates explanations by fitting interpretable surrogate models in the local neighborhood of a prediction.

### Algorithm
1. **Perturb**: Generate neighborhood samples around the input
2. **Predict**: Query the black-box model on perturbed samples
3. **Weight**: Apply exponential kernel to weight samples by proximity
4. **Fit**: Train interpretable model (linear, decision tree) on weighted samples
5. **Extract**: Read feature importances from the surrogate model

### Modality Support
- **Tabular**: Perturb feature values via Gaussian noise or discretized bins
- **Text**: Remove words/tokens and observe prediction changes
- **Image**: Segment into superpixels (SLIC, quickshift) and mask regions

### Configuration
```typescript
interface LIMEConfig {
  numPerturbations: number;      // Default: 5000
  kernelWidth: number;           // Exponential kernel bandwidth
  surrogateModel: 'linear' | 'decision_tree' | 'bayesian_ridge';
  featureSelection: 'auto' | 'forward' | 'lasso' | 'none';
  segmentationAlgorithm?: 'slic' | 'quickshift' | 'felzenszwalb';  // For images
  numFeatures: number;           // Max features to show
}
```

## SHAP (SHapley Additive exPlanations)

SHAP (Lundberg & Lee, 2017) unifies several attribution methods under the Shapley value framework from cooperative game theory.

### Variants

| Variant | Model Type | Complexity | Exactness |
|---------|-----------|-----------|-----------|
| KernelSHAP | Any | O(TLD²) | Approximate |
| TreeSHAP | Tree ensembles | O(TLD) | Exact |
| DeepSHAP | Neural networks | O(N) | Approximate |
| GradientSHAP | Differentiable | O(NK) | Approximate |

### Properties (Shapley Axioms)
- **Efficiency**: Attributions sum to f(x) - E[f(x)]
- **Symmetry**: Equal features get equal attribution
- **Dummy**: Zero-contribution features get zero attribution
- **Linearity**: Consistent across linear model combinations

### Visualization
- Force plots (waterfall diagrams)
- Summary plots (beeswarm)
- Dependence plots
- Interaction plots

## Integrated Gradients

Sundararajan et al. (2017) provide axiomatic attribution satisfying sensitivity and implementation invariance.

### Algorithm
```
IG_i(x) = (x_i - x'_i) × ∫₀¹ (∂F(x' + α(x - x')) / ∂x_i) dα
```

Where x' is the baseline input and α interpolates from baseline to input.

### Baseline Selection
- **Zero baseline**: Standard default for images
- **Gaussian baseline**: Sample from data distribution
- **Max-distance baseline**: Maximize input-baseline distance
- **Expected gradients**: Average over multiple baselines (DeepLIFT connection)

### Convergence Check
The completeness axiom requires: `∑ᵢ IG_i(x) ≈ F(x) - F(x')`
Convergence delta should be < 0.01 for reliable attributions.

## Saliency Maps

### Vanilla Gradient
Simple gradient of output with respect to input: ∂F/∂x

### SmoothGrad
Average gradients over noisy copies: `(1/N) ∑ₙ ∂F(x + εₙ)/∂x` where εₙ ~ N(0, σ²)

### Grad-CAM
Selvaraju et al. (2017): Use gradients flowing into the last convolutional layer to produce a coarse localization map.

```
L_GradCAM = ReLU(∑_k α_k × A_k)
where α_k = (1/Z) ∑ᵢ ∑ⱼ (∂y_c / ∂A_k_ij)
```

### Grad-CAM++
Improved weighting for better multi-object localization using second and third-order gradients.

## Global Attribution

### Methods
- **Mean absolute SHAP values**: Average |SHAP(feature)| across dataset
- **Permutation importance**: Measure accuracy drop when feature is shuffled
- **Partial dependence plots**: Marginalize other features to show feature effect
- **SHAP interaction values**: Second-order Shapley effects

## API Reference

```typescript
interface IFeatureAttributor {
  attributeLocal(model: IModel, input: Tensor, options?: AttributionOptions): Promise<LocalAttribution>;
  attributeGlobal(model: IModel, dataset: Dataset, options?: GlobalAttributionOptions): Promise<GlobalAttribution>;
  compareAttributions(model: IModel, input: Tensor, methods: AttributionMethod[]): Promise<AttributionComparison>;
}
```

## References

- Ribeiro, M. T., Singh, S., & Guestrin, C. (2016). "Why Should I Trust You?": Explaining the Predictions of Any Classifier. KDD.
- Lundberg, S. M., & Lee, S. I. (2017). A Unified Approach to Interpreting Model Predictions. NeurIPS.
- Sundararajan, M., Taly, A., & Yan, Q. (2017). Axiomatic Attribution for Deep Networks. ICML.
- Selvaraju, R. R., et al. (2017). Grad-CAM: Visual Explanations from Deep Networks. ICCV.
- Smilkov, D., et al. (2017). SmoothGrad: Removing Noise by Adding Noise. ICML Workshop.

## Related

- [Phase 56.2: Concept Explainer](Phase-56-Concept-Explainer)
- [Phase 56.3: Attention Visualizer](Phase-56-Attention-Visualizer)
- [Phase 56.5: Interpretability Orchestrator](Phase-56-Interpretability-Orchestrator)
- [Phase 55: AI Safety & Alignment](Phase-55-Reward-Modeler)
