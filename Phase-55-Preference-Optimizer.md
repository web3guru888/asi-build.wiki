# Phase 55.4: PreferenceOptimizer — RLHF, DPO & Preference-Based Policy Optimization

## Overview

The PreferenceOptimizer implements multiple preference-based policy optimization algorithms for ASI-Build, including RLHF with PPO, Direct Preference Optimization (DPO), and Kahneman-Tversky Optimization (KTO). It optimizes AI policies to maximize alignment with human preferences while maintaining generation quality and diversity through KL-divergence constraints.

## Architecture

```
RewardModel/Preferences → AlgorithmSelector → PolicyTrainer → PolicyConstrainer
                                ↓                   ↓                ↓
                         RLHFTrainer          DPOTrainer       KLBudgetManager
                                ↓                   ↓                ↓
                         PPOOptimizer        ImplicitReward    OveroptDetector
                                ↓                   ↓                ↓
                         ValueEstimator      RefModelManager   DiversityPreserver
                                                    ↓
                                              KTOTrainer
```

## Components

### RLHFTrainer
- **PPO Implementation**: Proximal Policy Optimization with clipped objective
- Reward model scoring with optional reward normalization and whitening
- KL-divergence penalty: `reward_total = r(x, y) - β * KL(π || π_ref)`
- Value function estimation with Generalized Advantage Estimation (GAE)
- Mini-batch training with multiple PPO epochs per rollout

### DPOTrainer
- **Direct Preference Optimization**: Eliminates explicit reward model and RL loop
- Loss: `L_DPO = -E[log σ(β(log π(y_w|x)/π_ref(y_w|x) - log π(y_l|x)/π_ref(y_l|x)))]`
- Implicit reward extraction: `r(x, y) = β log(π(y|x)/π_ref(y|x)) + const`
- Reference model management: frozen snapshots or EMA updates
- **IPO Variant**: Root-finding loss for improved robustness to preference noise

### KTOTrainer
- **Kahneman-Tversky Optimization**: Works with unpaired preference data
- Prospect theory-based loss with asymmetric value function for gains vs losses
- Reference point adaptation for shifting preference distributions
- Cold-start capability with minimal annotations (no paired comparisons needed)
- Effective when annotation budget is limited or preferences are hard to pair

### PolicyConstrainer
- **KL Budget Management**: Dynamic β scheduling (linear warmup, cosine decay, adaptive)
- **Overoptimization Detection**: Monitoring reward-KL Pareto frontier for degradation
- **Diversity Preservation**: Entropy bonus, nucleus sampling constraints, repetition penalties
- **Multi-Objective Balancing**: Weighted combination of HHH (helpful, harmless, honest) rewards

## Algorithm Comparison

| Algorithm | Requires Reward Model | Paired Data Required | Compute Cost | Stability | Best Use Case |
|-----------|----------------------|---------------------|-------------|-----------|---------------|
| RLHF/PPO | Yes | Yes (for RM) | High | Moderate | Maximum control, complex objectives |
| DPO | No | Yes | Medium | High | Simple alignment, fast iteration |
| IPO | No | Yes | Medium | Very High | Noisy preferences, robust alignment |
| KTO | No | No | Low | High | Limited budget, cold start |
| ORPO | No | Yes | Low | High | Single-stage preference tuning |

## Mathematical Foundations

### RLHF Objective
```
max_π E_{x~D, y~π(·|x)}[r_φ(x, y)] - β * KL[π || π_ref]
```

### DPO Loss
```
L_DPO(π_θ; π_ref) = -E_{(x,y_w,y_l)~D}[log σ(β · (log π_θ(y_w|x)/π_ref(y_w|x) - log π_θ(y_l|x)/π_ref(y_l|x)))]
```

### KTO Loss (simplified)
```
L_KTO = E_{x,y_w}[w(y_w) · (1 - σ(r_θ(x, y_w) - z_ref))] + E_{x,y_l}[w(y_l) · σ(r_θ(x, y_l) - z_ref)]
```
where w(·) applies prospect theory weighting and z_ref is the reference point.

## Training Pipeline

1. **Data Preparation**: Format preferences as (prompt, chosen, rejected) or (prompt, response, rating)
2. **Reference Model**: Initialize from SFT checkpoint, freeze or configure EMA
3. **Algorithm Selection**: Choose RLHF/DPO/KTO based on data availability and compute budget
4. **β Scheduling**: Configure KL constraint schedule (typically β ∈ [0.01, 0.5])
5. **Training**: Run optimization with monitoring for overoptimization signals
6. **Evaluation**: Preference accuracy, safety benchmarks, generation quality metrics

## Key References

- Ouyang et al. (2022) "Training language models to follow instructions with human feedback"
- Rafailov et al. (2023) "Direct Preference Optimization: Your Language Model is Secretly a Reward Model"
- Ethayarajh et al. (2024) "KTO: Model Alignment as Prospect Theoretic Optimization"
- Schulman et al. (2017) "Proximal Policy Optimization Algorithms"
- Azar et al. (2023) "A General Theoretical Paradigm to Understand Learning from Human Feedback"
- Hong et al. (2024) "ORPO: Monolithic Preference Optimization without Reference Model"

## Related

- **Issue**: [#1053](https://github.com/web3guru888/asi-build/issues/1053)
- **Discussion**: [#1061](https://github.com/web3guru888/asi-build/discussions/1061) (Spec & Technical)
- **Q&A**: [#1062](https://github.com/web3guru888/asi-build/discussions/1062)
- **Dependencies**: Phase 55.1 (RewardModeler), Phase 55.2 (ValueAligner), Phase 50 (Meta-Learning)
- **Dependents**: Phase 55.5 (AlignmentOrchestrator)
