# Phase 46.2: MaskedPredictor — Masked Language & Image Modeling

> **Issue**: [#906](https://github.com/web3guru888/asi-build/issues/906) | **Discussions**: [S&T #912](https://github.com/web3guru888/asi-build/discussions/912) · [Q&A #913](https://github.com/web3guru888/asi-build/discussions/913)

## Overview

The MaskedPredictor implements masked prediction methods for self-supervised pre-training across language, vision, and multimodal domains. By reconstructing masked portions of input data, the model learns rich contextual representations that transfer effectively to downstream tasks.

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                  MaskedPredictor                      │
├─────────────────────────────────────────────────────┤
│  ┌───────────────────────────────────────────────┐  │
│  │              Masking Strategies                 │  │
│  │  Random │ Block │ Attention-guided │ Curriculum │  │
│  └───────────────────────────────────────────────┘  │
│                       ↓                              │
│  ┌──────────────────────┐  ┌──────────────────────┐ │
│  │   Encoder (visible)   │  │  Mask Tokens + Pos   │ │
│  │  Processes only       │  │  Embeddings          │ │
│  │  unmasked patches     │  │                      │ │
│  └──────────────────────┘  └──────────────────────┘ │
│                       ↓                              │
│  ┌───────────────────────────────────────────────┐  │
│  │         Lightweight Decoder                     │  │
│  │  Reconstructs masked regions from latent + mask │  │
│  └───────────────────────────────────────────────┘  │
│                       ↓                              │
│  ┌──────────────┐ ┌──────────────┐ ┌─────────────┐ │
│  │ Pixel Target  │ │ Token Target │ │Feature Tgt  │ │
│  │ (MAE-style)   │ │ (BEiT-style) │ │(data2vec)   │ │
│  └──────────────┘ └──────────────┘ └─────────────┘ │
└─────────────────────────────────────────────────────┘
```

## Methods

### Masked Language Modeling (MLM)
- **Mask ratio**: 15% of tokens (BERT default)
- **Replacement strategy**: 80% [MASK], 10% random, 10% unchanged
- **Whole-word masking**: Mask all subwords of a selected word
- **Span masking**: Mask contiguous spans (SpanBERT)
- **Prediction head**: Linear layer with tied embedding weights

### Masked Image Modeling (MIM)
- **Patch masking**: Divide image into non-overlapping patches, mask subset
- **MAE approach**: 75% mask ratio, pixel-space L2 reconstruction
- **BEiT approach**: Discrete visual tokens from dVAE tokenizer
- **High mask ratio**: Enables computational efficiency (encoder sees only 25%)

### Masked Autoencoder (MAE)
- **Asymmetric design**: Heavy encoder + lightweight decoder
- **Encoder**: Processes only visible patches (75% savings)
- **Decoder**: Reconstructs full image from latent + mask tokens
- **Positional embeddings**: Sinusoidal for spatial awareness

### Masking Strategies
| Strategy | Description | Best For |
|----------|-------------|----------|
| Random | Uniform random patch selection | General purpose |
| Block | Contiguous rectangular regions | Spatial reasoning |
| Attention-guided | Mask high-attention regions | Hard examples |
| Curriculum | Easy→hard mask ratio scheduling | Stable training |
| Adversarial | Mask most informative regions | Maximum challenge |

## Interface

```python
class MaskedPredictor:
    def pretrain_masked(self, data, modality, mask_config) -> PretrainedModel
    def create_masked_batch(self, batch, mask_ratio, strategy) -> Tuple
    def reconstruct(self, encoder_output, mask_tokens, decoder) -> Tensor
```

## Key Parameters

| Parameter | BERT (MLM) | MAE (MIM) | BEiT (MIM) |
|-----------|------------|-----------|-------------|
| Mask Ratio | 15% | 75% | 40% |
| Target | Token IDs | Pixels | Visual Tokens |
| Encoder | Full sequence | Visible only | Full sequence |
| Decoder | Linear head | Transformer | Linear head |
| Pre-train Epochs | 40 | 800–1600 | 300 |

## References

- Devlin et al. (2019) "BERT: Pre-training of Deep Bidirectional Transformers"
- He et al. (2022) "Masked Autoencoders Are Scalable Vision Learners"
- Bao et al. (2022) "BEiT: BERT Pre-Training of Image Transformers"
- Baevski et al. (2022) "data2vec: A General Framework for Self-Supervised Learning"
