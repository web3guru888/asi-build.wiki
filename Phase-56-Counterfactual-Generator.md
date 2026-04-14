# Phase 56.4: Counterfactual Generator

## Overview

The CounterfactualGenerator produces minimal input modifications that change model predictions, enabling contrastive "what-if" explanations and algorithmic recourse. It implements Wachter counterfactuals, DiCE diverse counterfactuals, prototype-based contrastive reasoning, and causal recourse.

## Architecture

```
┌──────────────────────────────────────────────────────┐
│               CounterfactualGenerator                 │
├──────────────────────────────────────────────────────┤
│  ┌─────────────────────┐  ┌────────────────────────┐ │
│  │ WachterOptimizer     │  │ DiCEGenerator          │ │
│  │  - gradient descent  │  │  - diversity objective │ │
│  │  - distance penalty  │  │  - proximity + sparsity│ │
│  │  - validity constraint│  │  - random/genetic/kd  │ │
│  └──────────┬──────────┘  └───────────┬────────────┘ │
│  ┌──────────┴──────────┐  ┌───────────┴────────────┐ │
│  │ PrototypeEngine      │  │ RecourseEngine         │ │
│  │  - class prototypes  │  │  - actionable features │ │
│  │  - contrastive pairs │  │  - causal constraints  │ │
│  │  - similarity search │  │  - sequential actions  │ │
│  └──────────┬──────────┘  └───────────┬────────────┘ │
│             └──────────┬──────────────┘              │
│                ┌───────┴──────────┐                  │
│                │ FeasibilityCheck │                  │
│                │  - data manifold │                  │
│                │  - causal valid  │                  │
│                │  - actionability │                  │
│                │  - plausibility  │                  │
│                └──────────────────┘                  │
└──────────────────────────────────────────────────────┘
```

## Wachter Counterfactuals

Wachter et al. (2017) formalize counterfactual explanations as an optimization problem.

### Objective
```
argmin_x' λ(f(x') - y')² + d(x, x')
```
Where:
- x' is the counterfactual
- y' is the desired outcome
- d(x, x') is a distance function
- λ balances validity vs proximity

### Distance Metrics
| Metric | Formula | Best For |
|--------|---------|----------|
| L1 (Manhattan) | Σ|xᵢ - x'ᵢ| | Sparse changes |
| L2 (Euclidean) | √(Σ(xᵢ - x'ᵢ)²) | Continuous features |
| Elastic Net | αL1 + (1-α)L2 | Mixed features |
| MAD-weighted | Σ|xᵢ - x'ᵢ|/MADᵢ | Scale-normalized |

### Optimization
- Gradient descent with Adam optimizer
- Early stopping when prediction crosses decision boundary
- Feature-specific learning rates based on feature scale
- Projection steps for feature range constraints

## DiCE (Diverse Counterfactual Explanations)

Mothilal et al. (2020) generate diverse sets of counterfactuals.

### Objective
```
C = argmin_{c₁,...,cₖ} (1/k)Σᵢ yloss(f(cᵢ), y') 
    + (λ₁/k)Σᵢ dist(cᵢ, x) 
    - λ₂ dpp_diversity(c₁,...,cₖ)
```

### Generation Methods
- **Random**: Sample random perturbations and filter valid ones
- **Genetic**: Evolutionary optimization with crossover and mutation
- **KD-Tree**: Nearest-neighbor search in feature space
- **Gradient**: Differentiable optimization with diversity regularization

### Diversity Metric
Determinantal Point Process (DPP) kernel for diversity:
```
det(L_S) where L_ij = exp(-dist(cᵢ, cⱼ) / σ²)
```

## Prototype-Based Contrastive Explanations

### Pertinent Positives and Negatives (Dhurandhar et al., 2018)
- **Pertinent Positive (PP)**: Minimal features sufficient for the current prediction
- **Pertinent Negative (PN)**: Minimal features whose absence changes the prediction

### Prototype Selection
1. Compute class prototypes via k-medoids or mean embedding
2. Find nearest prototype of the target class
3. Identify distinguishing features between input and prototype
4. Generate contrastive explanation: "You were classified as A instead of B because..."

## Algorithmic Recourse

Ustun et al. (2019) and Karimi et al. (2021) compute actionable paths to desired outcomes.

### Constraints
```typescript
interface RecourseConstraints {
  immutableFeatures: string[];           // Cannot change (race, age)
  directionConstraints: Map<string, 'increase' | 'decrease' | 'any'>;
  causalGraph?: CausalGraph;             // Structural causal model
  maxCost?: number;                      // Total budget
  maxChanges?: number;                   // Sparsity constraint
  costFunction?: (feature: string, delta: number) => number;
}
```

### Causal Recourse
When a causal graph is available:
1. Respect causal ordering (downstream effects propagate)
2. Intervene only on root causes, not symptoms
3. Account for indirect effects through causal pathways
4. Validate recourse under causal model interventions

### Sequential Recourse
For complex cases, generate step-by-step action plans:
```
Step 1: Increase education level (cost: $X, time: Y months)
Step 2: Gain 2 years experience (cost: Z months)
Step 3: → Model now predicts "approved"
```

## Feasibility Checking

### On-Manifold Validation
- Train VAE/normalizing flow on training data
- Check counterfactual log-likelihood under learned distribution
- Reject counterfactuals that are off-manifold (unrealistic)

### Plausibility Score
```
plausibility(x') = p_data(x') / p_data(x)
```
Ratio of data density at counterfactual vs original.

## Natural Language Generation

Convert counterfactual changes to human-readable narratives:
```
"If your annual income had been $65,000 instead of $45,000, 
and your credit history had been 5 years instead of 2 years, 
your loan application would have been approved."
```

## API Reference

```typescript
interface ICounterfactualGenerator {
  generate(model: IModel, input: Tensor, target: string, options?: CFOptions): Promise<CounterfactualExplanation>;
  generateDiverse(model: IModel, input: Tensor, target: string, count: number): Promise<DiverseCounterfactualSet>;
  contrastiveExplanation(model: IModel, input: Tensor, fact: string, foil: string): Promise<ContrastiveExplanation>;
  computeRecourse(model: IModel, input: Record<string, any>, desired: string, constraints: RecourseConstraints): Promise<RecourseAction[]>;
}
```

## References

- Wachter, S., Mittelstadt, B., & Russell, C. (2017). Counterfactual Explanations without Opening the Black Box. Harvard JL & Tech.
- Mothilal, R. K., Sharma, A., & Tan, C. (2020). Explaining Machine Learning Classifiers through Diverse Counterfactual Explanations. FAT*.
- Dhurandhar, A., et al. (2018). Explanations Based on the Missing: Towards Contrastive Explanations with Pertinent Negatives. NeurIPS.
- Karimi, A. H., et al. (2021). Algorithmic Recourse: From Counterfactual Explanations to Interventions. FAccT.
- Ustun, B., Spangher, A., & Liu, Y. (2019). Actionable Recourse in Linear Classification. FAT*.

## Related

- [Phase 56.1: Feature Attributor](Phase-56-Feature-Attributor)
- [Phase 56.2: Concept Explainer](Phase-56-Concept-Explainer)
- [Phase 56.5: Interpretability Orchestrator](Phase-56-Interpretability-Orchestrator)
- [Phase 40: Causal Reasoning](Phase-40-Causal-Graph-Builder)
