# Phase 63.2 — DepthEstimator

## Overview

The DepthEstimator provides monocular, stereo, and multi-view depth estimation capabilities using state-of-the-art neural networks. It implements MiDaS, DPT, and Depth Anything architectures for single-image depth prediction, stereo matching algorithms, and multi-view stereo (MVSNet) for geometry-based reconstruction. The module handles metric depth recovery, depth completion, and depth-aware feature extraction.

## Architecture

```mermaid
graph TB
    subgraph DepthEstimator
        IN[ImageInput] --> MON[MonocularEstimator]
        IN --> ST[StereoMatcher]
        IN --> MVS[MultiViewStereo]
        
        subgraph MonocularModels
            MON --> MIDAS[MiDaS v3.1]
            MON --> DPT_M[DPT ViT-Large]
            MON --> DA[DepthAnything v2]
        end
        
        subgraph StereoModels
            ST --> SGBM[SemiGlobalMatching]
            ST --> RAFT_S[RAFT-Stereo]
            ST --> CRE[CREStereo]
        end
        
        subgraph MVSModels
            MVS --> MVSN[MVSNet]
            MVS --> CAS[CascadeMVS]
        end
        
        MON --> DC[DepthCompletion]
        ST --> DC
        MVS --> FUSE[DepthFusion]
        DC --> MET[MetricRecovery]
    end
```

## Key Components

### Monocular Depth Models

| Model | Backbone | Training Data | Metric Depth | Speed |
|-------|----------|--------------|--------------|-------|
| MiDaS v3.1 | EfficientNet/ViT | 12 datasets mixed | Relative | Fast |
| DPT | ViT-Large/Hybrid | Multi-dataset | Relative | Medium |
| Depth Anything v2 | ViT-L/B/S | 62M unlabeled + labeled | Both | Variable |

**MiDaS**: Pioneered mixing multiple depth datasets with scale-and-shift invariant loss for zero-shot generalization across diverse scenes.

**DPT**: Vision Transformer backbone with reassemble tokens and fusion modules for dense prediction at multiple scales.

**Depth Anything**: Self-supervised pretraining on 62M unlabeled images followed by fine-tuning, achieving state-of-the-art zero-shot transfer. V2 adds metric depth support.

### Stereo Depth
- **SGBM**: Semi-Global Matching using 8/16 path aggregation with mutual information cost
- **RAFT-Stereo**: Iterative refinement with 4D correlation volumes and GRU update operator
- **CREStereo**: Cascaded recurrent network with adaptive correlation for practical stereo

### Multi-View Stereo (MVSNet)
Cost volume-based approach: 1) Extract image features, 2) Build 3D cost volume via differentiable homography warping, 3) Regularize with 3D CNN, 4) Regress depth via soft argmin. CascadeMVS uses coarse-to-fine for memory efficiency.

### Depth Completion
Sparse-to-dense completion using:
- **IP-Basic**: Iterative morphological closing + bilateral filtering
- **Normalized Convolutions**: Propagate confidence through network layers
- **Guided Diffusion**: RGB-guided anisotropic diffusion for edge-preserving completion

## Interface Definitions

```typescript
interface DepthMap {
  data: Float32Array;         // [H * W] depth values
  width: number;
  height: number;
  minDepth: number;
  maxDepth: number;
  isMetric: boolean;
  confidence?: Float32Array;
}

interface DepthEstimator {
  estimateMonocular(image: ImageData, config: MonocularDepthConfig): Promise<DepthMap>;
  estimateMetricDepth(image: ImageData, intrinsics?: CameraIntrinsics): Promise<DepthMap>;
  estimateStereo(left: ImageData, right: ImageData, config: StereoConfig): Promise<DepthMap>;
  estimateMultiView(images: ImageData[], cameras: CameraPose[]): Promise<DepthMap[]>;
  completeSparseDepth(config: DepthCompletionConfig): Promise<DepthMap>;
  depthToPointCloud(depth: DepthMap, intrinsics: CameraIntrinsics): PointCloud;
  alignScaleAndShift(predicted: DepthMap, groundTruth: DepthMap): DepthMap;
  evaluateDepth(predicted: DepthMap, groundTruth: DepthMap): DepthMetrics;
}
```

## Configuration

```yaml
depth_estimator:
  monocular:
    default_model: depth_anything_v2
    backbone: vitl
    input_resolution: [518, 518]
    use_metric_depth: false
    ensemble_steps: 1
  
  stereo:
    default_method: raft_stereo
    max_disparity: 256
    confidence_threshold: 0.8
  
  multi_view_stereo:
    method: cascade_mvsnet
    num_depth_planes: 48
    num_source_views: 4
    fusion_method: tsdf
  
  depth_completion:
    method: guided_diffusion
    iterations: 500
  
  evaluation:
    metrics: [abs_rel, sq_rel, rmse, rmse_log, delta1, delta2, delta3]
```

## Testing Strategy

- Monocular depth tests with reference images and expected depth distributions
- Stereo matching on Middlebury benchmark pairs (EPE < 1px target)
- MVSNet tests on DTU dataset (completeness > 90% at 2mm threshold)
- Depth completion accuracy vs. sparse input density curves
- Metric depth alignment tests with ground-truth LiDAR
- Point cloud projection geometric consistency checks
- Performance: 640×480 monocular depth in <50ms on GPU

## References

- Ranftl et al. — *Towards Robust Monocular Depth Estimation* (T-PAMI 2020) [MiDaS]
- Ranftl et al. — *Vision Transformers for Dense Prediction* (ICCV 2021) [DPT]
- Yang et al. — *Depth Anything: Unleashing the Power of Large-Scale Unlabeled Data* (CVPR 2024)
- Yao et al. — *MVSNet: Depth Inference for Unstructured Multi-view Stereo* (ECCV 2018)
- Teed & Deng — *RAFT-Stereo* (3DV 2021)
- Li et al. — *Practical Stereo Matching via Cascaded Recurrent Network* (CVPR 2022) [CREStereo]
- Hirschmüller — *Stereo Processing by Semi-Global Matching* (T-PAMI 2008)

---

*Navigation: [← Phase 63.1 PointCloudProcessor](Phase-63-Point-Cloud-Processor) | [Home](Home) | [Phase 63.3 NeuralRadianceField →](Phase-63-Neural-Radiance-Field)*
