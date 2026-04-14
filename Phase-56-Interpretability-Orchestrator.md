# Phase 56.5: Interpretability Orchestrator

## Overview

The InterpretabilityOrchestrator is the unified coordination layer for all XAI capabilities, providing intelligent explanation routing, multi-method ensemble explanations, user-adaptive formatting, and compliance-ready audit logging. It coordinates FeatureAttributor, ConceptExplainer, AttentionVisualizer, and CounterfactualGenerator into a coherent explainability system.

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                InterpretabilityOrchestrator                   │
├──────────────────────────────────────────────────────────────┤
│  ┌───────────────────┐  ┌─────────────────────────────────┐  │
│  │ ExplanationRouter  │  │ MethodSelector                 │  │
│  │  - model type map  │  │  - compatibility matrix        │  │
│  │  - modality detect │  │  - performance cache           │  │
│  │  - user profiling  │  │  - cost/quality trade-off      │  │
│  │  - query parsing   │  │  - fallback chains             │  │
│  └────────┬──────────┘  └──────────┬──────────────────────┘  │
│  ┌────────┴──────────┐  ┌──────────┴──────────────────────┐  │
│  │ EnsembleExplainer  │  │ ExplanationFormatter            │  │
│  │  - method fusion   │  │  - technical (researcher)       │  │
│  │  - agreement score │  │  - practitioner (developer)     │  │
│  │  - conflict resolv │  │  - layperson (end user)         │  │
│  │  - confidence aggr │  │  - regulatory (compliance)      │  │
│  └────────┬──────────┘  └──────────┬──────────────────────┘  │
│  ┌────────┴──────────┐  ┌──────────┴──────────────────────┐  │
│  │ ExplanationCache   │  │ AuditLogger                    │  │
│  │  - LRU caching     │  │  - explanation provenance      │  │
│  │  - invalidation    │  │  - reproducibility records     │  │
│  │  - batch explain   │  │  - compliance trail            │  │
│  └───────────────────┘  └─────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

## Intelligent Explanation Routing

### Model Type Detection
| Model Type | Primary Methods | Fallback |
|-----------|----------------|----------|
| Linear | Coefficients, SHAP | LIME |
| Tree Ensemble | TreeSHAP, Feature Importance | KernelSHAP |
| Neural Network | DeepSHAP, Integrated Gradients, Grad-CAM | LIME, KernelSHAP |
| Transformer | Attention Viz, Probing, Circuits, DeepSHAP | LIME |
| Black Box API | KernelSHAP, LIME | Counterfactuals |

### Modality Detection
```typescript
type Modality = 'tabular' | 'text' | 'image' | 'time_series' | 'graph' | 'multimodal';

function selectMethodsForModality(modality: Modality): ExplanationMethod[] {
  switch(modality) {
    case 'tabular': return ['shap', 'lime', 'counterfactual', 'pdp'];
    case 'text': return ['lime_text', 'attention', 'integrated_gradients', 'counterfactual'];
    case 'image': return ['grad_cam', 'lime_image', 'integrated_gradients', 'concept'];
    case 'graph': return ['gnn_explainer', 'subgraph', 'counterfactual'];
    case 'multimodal': return ['cross_modal_attention', 'modality_attribution', 'concept'];
  }
}
```

### Query Intent Parsing
| Intent | Keywords | Methods Selected |
|--------|----------|-----------------|
| Why? | "why", "reason", "because" | SHAP, LIME, concepts |
| How? | "how", "mechanism", "process" | Attention, circuits, probing |
| What-if? | "what if", "change", "instead" | Counterfactuals, recourse |
| Compare | "vs", "difference", "compare" | Contrastive, prototype |
| Debug | "wrong", "error", "fix" | All methods + conflict detection |

## Multi-Method Ensemble

### Agreement Scoring
Run multiple explanation methods and measure consensus:

```typescript
interface EnsembleResult {
  methodAgreement: number;           // Kendall's τ between method rankings
  consensusFeatures: string[];       // Top-k features all methods agree on
  conflictingFeatures: FeatureConflict[];  // Features with disagreement
  robustnessScore: number;           // Stability under method variation
}
```

### Conflict Resolution
When methods disagree:
1. **Weighted voting**: Weight by method faithfulness scores
2. **Ablation verification**: Actually ablate disputed features
3. **Consensus filtering**: Report only agreed-upon features
4. **Flag for review**: Mark disagreements for human inspection

### Robustness Assessment
```
Robustness = 1 - Var(ranking_across_methods) / max_variance
```

## User-Adaptive Formatting

### Researcher Level
- Full statistical details and confidence intervals
- Method comparison tables with faithfulness metrics
- Raw SHAP values, attention matrices, circuit diagrams
- Mathematical formulation of explanations

### Developer Level
- Actionable feature importance rankings
- Code-level attribution (which input processing step matters)
- Debugging suggestions based on attribution patterns
- Performance impact estimates

### End User Level
- Simple natural language: "Your application was declined mainly because..."
- Top 3 factors with plain language descriptions
- Visual highlights (color-coded regions for images)
- Suggested actions for recourse

### Regulatory Level
- Audit-ready documentation
- Compliance with GDPR Article 22 right-to-explanation
- Fairness metrics alongside explanations
- Reproducibility certificates with seeds and versions

## Interactive Explanation Sessions

```typescript
interface ExplanationSession {
  // Natural language questions about the prediction
  ask(question: string): Promise<ExplanationResponse>;
  
  // Drill down into specific features
  drillDown(feature: string): Promise<DetailedExplanation>;
  
  // What-if counterfactual queries
  whatIf(changes: Record<string, any>): Promise<CounterfactualExplanation>;
  
  // Compare with another instance
  compareTo(other: Tensor): Promise<ContrastiveExplanation>;
  
  // Export full session report
  exportReport(): Promise<ExplanationReport>;
}
```

### Session Flow
1. User submits prediction for explanation
2. Orchestrator auto-selects best methods
3. User can ask follow-up questions
4. Each question triggers appropriate method
5. Session history maintained for coherent conversation

## Audit & Compliance

### Provenance Tracking
Every explanation includes:
- Method used and parameters
- Model version and checkpoint hash
- Input hash and timestamp
- Random seed for reproducibility
- Explanation generation time

### Batch Explanation Reports
```typescript
interface BatchExplanationReport {
  modelId: string;
  datasetSize: number;
  explanationsGenerated: number;
  globalFeatureImportance: FeatureRanking[];
  fairnessMetrics: FairnessReport;
  consistencyScore: number;
  exportFormats: ('pdf' | 'html' | 'json')[];
}
```

## API Reference

```typescript
interface IInterpretabilityOrchestrator {
  explain(model: IModel, input: Tensor, options?: ExplainOptions): Promise<UnifiedExplanation>;
  explainWith(model: IModel, input: Tensor, method: ExplanationMethod): Promise<MethodExplanation>;
  ensembleExplain(model: IModel, input: Tensor, methods: ExplanationMethod[]): Promise<EnsembleExplanation>;
  startExplanationSession(model: IModel, input: Tensor, userProfile: UserProfile): Promise<ExplanationSession>;
  batchExplain(model: IModel, dataset: Dataset, options?: BatchExplainOptions): Promise<BatchExplanationReport>;
  registerMethod(name: string, method: IExplanationMethod, metadata: MethodMetadata): void;
}
```

## References

- Ribeiro, M. T., Singh, S., & Guestrin, C. (2016). LIME. KDD.
- Lundberg, S. M. & Lee, S. I. (2017). SHAP. NeurIPS.
- Arrieta, A. B., et al. (2020). Explainable Artificial Intelligence (XAI): Concepts, Taxonomies, Opportunities and Challenges toward Responsible AI. Information Fusion.
- Molnar, C. (2020). Interpretable Machine Learning. Online Book.
- Doshi-Velez, F. & Kim, B. (2017). Towards A Rigorous Science of Interpretable Machine Learning. arXiv.
- EU GDPR Article 22 — Automated Individual Decision-Making, Including Profiling.

## Related

- [Phase 56.1: Feature Attributor](Phase-56-Feature-Attributor)
- [Phase 56.2: Concept Explainer](Phase-56-Concept-Explainer)
- [Phase 56.3: Attention Visualizer](Phase-56-Attention-Visualizer)
- [Phase 56.4: Counterfactual Generator](Phase-56-Counterfactual-Generator)
- [Phase 55: AI Safety & Alignment](Phase-55-Reward-Modeler)
