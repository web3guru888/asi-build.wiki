# Phase 56.3: Attention Visualizer

## Overview

The AttentionVisualizer provides deep inspection tools for transformer-based models, implementing attention rollout, probing classifiers, activation patching, and mechanistic interpretability techniques. It enables circuit discovery, superposition analysis, and neuron-level understanding of model internals.

## Architecture

```
┌────────────────────────────────────────────────────────┐
│                  AttentionVisualizer                    │
├────────────────────────────────────────────────────────┤
│  ┌──────────────────┐  ┌────────────────────────────┐  │
│  │ AttentionAnalyzer │  │ ActivationInspector        │  │
│  │  - raw attention  │  │  - activation extraction   │  │
│  │  - attention roll │  │  - activation patching     │  │
│  │  - effective attn │  │  - causal tracing          │  │
│  │  - head pruning   │  │  - path patching           │  │
│  └────────┬─────────┘  └──────────┬─────────────────┘  │
│  ┌────────┴─────────┐  ┌──────────┴─────────────────┐  │
│  │ProbingClassifier  │  │ CircuitDiscovery           │  │
│  │  - linear probes  │  │  - edge attribution        │  │
│  │  - MLP probes     │  │  - circuit extraction      │  │
│  │  - layer analysis │  │  - motif identification    │  │
│  │  - selectivity    │  │  - superposition analysis  │  │
│  └────────┬─────────┘  └──────────┬─────────────────┘  │
│           └──────────┬─────────────┘                   │
│              ┌───────┴──────────┐                      │
│              │ NeuronAnalyzer   │                      │
│              │  - activation max│                      │
│              │  - feature viz   │                      │
│              │  - polysemanticity│                     │
│              │  - sparse autoenc│                      │
│              └──────────────────┘                      │
└────────────────────────────────────────────────────────┘
```

## Attention Analysis

### Raw Attention Extraction
Extract per-head, per-layer attention weight matrices from transformer forward pass.

### Attention Rollout (Abnar & Zuidema, 2020)
Recursively compute effective attention across layers by multiplying attention matrices:

```
R(l) = 0.5 × A(l) × R(l-1) + 0.5 × I
```

Where A(l) is the attention matrix at layer l, averaged across heads, and I is the identity matrix (residual connection).

### Effective Attention
Weight attention by gradient information to distinguish attended-to from actually-used information:

```
EffAttn = ∇_A L ⊙ A
```

### Head Importance
- **Gradient-based**: |∂L/∂head_output| averaged over dataset
- **Ablation-based**: Performance drop when head is zeroed out
- **Confidence-based**: Entropy of attention distributions

## Activation Patching & Causal Tracing

### Activation Patching (Vig et al., 2020; Meng et al., 2022)
Identifies causally important model components by swapping activations between clean and corrupted runs.

#### Algorithm
1. Run model on clean input → store all activations
2. Run model on corrupted input → observe changed output
3. For each component (layer, head, MLP): replace corrupted activation with clean
4. Measure recovery: how much does the output return toward clean?

### Path Patching (Goldowsky-Dill et al., 2023)
Extends activation patching to edges (information flow between components):
- Patch only the connection from component A to component B
- Isolates the specific computation path being tested

### Logit Lens (nostalgebraist, 2020)
Project intermediate layer representations to vocabulary space:
```
logits_l = LayerNorm(h_l) × W_unembed
```
Reveals how predictions form across layers.

## Probing Classifiers

### Linear Probes (Alain & Bengio, 2017)
Train linear classifiers on frozen intermediate representations to test for information content.

### Properties to Probe
- **Syntactic**: POS tags, constituency parse, dependency relations
- **Semantic**: word sense, semantic role, coreference
- **World knowledge**: entity types, factual associations
- **Positional**: absolute position, relative distance

### Selectivity (Hewitt & Liang, 2019)
```
Selectivity = Probe_accuracy - Control_accuracy
```
Control task uses randomly assigned labels to measure memorization capacity.

## Mechanistic Interpretability

### Circuit Discovery

Circuits are minimal computational subgraphs that implement specific behaviors (Olah et al., 2020).

#### ACDC Algorithm (Conmy et al., 2023)
Automatic Circuit DisCovery:
1. Start with full model graph
2. Iteratively remove edges with minimal effect on task performance
3. Result: minimal circuit with specified faithfulness threshold

#### Common Circuit Motifs
| Motif | Description | Example |
|-------|-------------|---------|
| Induction head | Copy patterns from context | "A B ... A" → predict B |
| Previous token head | Attend to previous position | Bigram statistics |
| Duplicate token head | Find repeated tokens | Entity tracking |
| Name mover head | Move name information | IOI (Indirect Object Identification) |

### Superposition Analysis (Elhage et al., 2022)

Models represent more features than they have dimensions through superposition — features are stored as near-orthogonal directions in activation space.

#### Sparse Autoencoders (Anthropic, 2024)
Decompose model activations into interpretable features:
```
h = decoder(ReLU(encoder(h - b_dec) + b_enc)) + b_dec
```
With sparsity penalty: L = ||h - h_reconstructed||² + λ × ||z||₁

#### Feature Properties
- **Monosemanticity**: Feature responds to single concept
- **Polysemanticity**: Neuron responds to multiple unrelated concepts
- **Feature splitting**: One concept splits across training into finer features
- **Feature absorption**: Feature meaning absorbed by related features

## API Reference

```typescript
interface IAttentionVisualizer {
  analyzeAttention(model: ITransformerModel, input: TokenSequence): Promise<AttentionAnalysis>;
  patchActivation(model: ITransformerModel, clean: TokenSequence, corrupt: TokenSequence, spec: PatchSpec): Promise<PatchingResult>;
  probe(model: ITransformerModel, dataset: ProbingDataset, layer: number, property: string): Promise<ProbingResult>;
  discoverCircuit(model: ITransformerModel, task: CircuitTask): Promise<Circuit>;
  analyzeNeuron(model: ITransformerModel, layer: number, neuron: number, dataset: Dataset): Promise<NeuronAnalysis>;
}
```

## References

- Abnar, S. & Zuidema, W. (2020). Quantifying Attention Flow in Transformers. ACL.
- Meng, K., et al. (2022). Locating and Editing Factual Associations in GPT. NeurIPS.
- Conmy, A., et al. (2023). Towards Automated Circuit Discovery for Mechanistic Interpretability. NeurIPS.
- Olah, C., et al. (2020). Zoom In: An Introduction to Circuits. Distill.
- Elhage, N., et al. (2022). Toy Models of Superposition. Anthropic.
- Bills, S., et al. (2023). Language Models Can Explain Neurons in Language Models. OpenAI.
- Anthropic (2024). Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet.
- Hewitt, J. & Liang, P. (2019). Designing and Interpreting Probes with Control Tasks. EMNLP.

## Related

- [Phase 56.1: Feature Attributor](Phase-56-Feature-Attributor)
- [Phase 56.2: Concept Explainer](Phase-56-Concept-Explainer)
- [Phase 56.5: Interpretability Orchestrator](Phase-56-Interpretability-Orchestrator)
