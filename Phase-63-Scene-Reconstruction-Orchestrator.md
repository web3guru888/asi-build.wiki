# Phase 63.5 — SceneReconstructionOrchestrator

## Overview

The SceneReconstructionOrchestrator provides an end-to-end 3D reconstruction pipeline that coordinates point cloud processing (63.1), depth estimation (63.2), neural radiance fields (63.3), and Gaussian splatting (63.4) into a unified system. It handles multi-modal input fusion, automatic pipeline selection, scene export in multiple formats, and comprehensive quality assessment.

## Architecture

```mermaid
graph TB
    subgraph SceneReconstructionOrchestrator
        INPUT[InputManager] --> PIPE[PipelineSelector]
        
        subgraph Inputs
            IMG[Images + Poses]
            VID[Video]
            PC[Point Cloud]
            RGBD[RGB-D]
            LIDAR[LiDAR]
        end
        
        IMG --> INPUT
        VID --> INPUT
        PC --> INPUT
        RGBD --> INPUT
        LIDAR --> INPUT
        
        PIPE --> SFM[SfM Pipeline]
        PIPE --> DEPTH[Depth Pipeline]
        PIPE --> NERF[NeRF Pipeline]
        PIPE --> GS[Gaussian Pipeline]
        
        SFM --> |cameras + sparse| NERF
        SFM --> |cameras + sparse| GS
        DEPTH --> FUSION[TSDF Fusion]
        
        NERF --> EXPORT[SceneExporter]
        GS --> EXPORT
        FUSION --> EXPORT
        
        EXPORT --> MESH[Mesh glTF/OBJ]
        EXPORT --> PLY[Point Cloud PLY]
        EXPORT --> SPLAT[Gaussian .splat]
        
        EXPORT --> QA[QualityAnalyzer]
    end
```

## Pipeline Selection Logic

```
Input Analysis → Feature Extraction → Method Selection

If input is images only:
  1. Run SfM for camera poses + sparse points
  2. If real-time needed → Gaussian Splatting
  3. If quality priority → NeRF (Mip-NeRF 360)
  4. If many images + geometry needed → MVS + TSDF

If input is RGB-D:
  1. Direct TSDF fusion for mesh
  2. Optional NeRF/GS refinement for novel views

If input is point cloud:
  1. PointCloudProcessor for preprocessing
  2. Poisson surface reconstruction for mesh
  3. Optional Gaussian initialization from points

If input is video:
  1. Frame extraction + SfM
  2. Dynamic NeRF or 4D Gaussians for temporal scenes
```

## Key Components

### InputManager
Unified handler for diverse 3D data sources with automatic format detection, validation, and conversion between representations.

### PipelineSelector
Automatic method selection based on:
- Input modality (images, depth, point cloud, video)
- Scene characteristics (indoor/outdoor, static/dynamic, bounded/unbounded)
- Quality requirements (draft/standard/high/ultra)
- Hardware constraints (GPU memory, time budget)

### SfM Pipeline
Structure-from-Motion integration for camera pose estimation:
- Feature detection: SuperPoint, SIFT, DISK
- Feature matching: SuperGlue, LightGlue, nearest-neighbor
- Bundle adjustment: COLMAP, hloc, GLOMAP

### TSDF Fusion
Truncated Signed Distance Function volumetric fusion:
- Integrate multiple depth maps into unified volume
- Marching cubes for mesh extraction
- Configurable voxel resolution and truncation distance

### QualityAnalyzer
Comprehensive assessment metrics:

| Metric | Type | Measures |
|--------|------|----------|
| PSNR | Image | Peak signal-to-noise ratio |
| SSIM | Image | Structural similarity |
| LPIPS | Image | Perceptual similarity (learned) |
| Chamfer Distance | Geometry | Symmetric point cloud distance |
| Hausdorff Distance | Geometry | Maximum nearest-neighbor distance |
| F-Score | Geometry | Precision-recall at distance threshold |
| FPS | Performance | Rendering frames per second |

### SceneExporter
Multi-format export supporting:
- **glTF/GLB**: Textured mesh for web viewers and game engines
- **OBJ + MTL**: Universal mesh format with materials
- **PLY**: Point cloud with colors/normals
- **Splat**: 3D Gaussian Splatting native format
- **USD**: Universal Scene Description for VFX pipelines

## Interface Definitions

```typescript
interface SceneReconstructionOrchestrator {
  initialize(config: ReconstructionConfig): Promise<void>;
  selectPipeline(input: SceneInput): Promise<string>;
  reconstruct(input: SceneInput, config: ReconstructionConfig): Promise<ReconstructionResult>;
  reconstructIncremental(frame: SceneFrame): Promise<IncrementalUpdate>;
  runSfM(images: ImageData[]): Promise<SfMResult>;
  trainNeRF(images: ImageData[], cameras: CameraPose[]): Promise<NeuralRadianceField>;
  trainGaussians(images: ImageData[], cameras: CameraPose[]): Promise<GaussianCloud>;
  exportMesh(result: ReconstructionResult, config: MeshExportConfig): Promise<void>;
  exportGLTF(result: ReconstructionResult, path: string): Promise<void>;
  evaluateReconstruction(result: ReconstructionResult, gt?: SceneInput): Promise<ReconstructionMetrics>;
  renderOrbit(result: ReconstructionResult, numFrames: number): AsyncGenerator<ImageData>;
  cleanup(): Promise<void>;
}
```

## Configuration

```yaml
scene_reconstruction:
  pipeline:
    default_method: auto
    quality: standard
    
  sfm:
    backend: colmap
    feature_type: superpoint
    matcher_type: lightglue
    
  scene_bounds:
    auto_detect: true
    
  export:
    formats: [mesh, gaussian]
    mesh_resolution: 256
    texture_resolution: 2048
    
  resources:
    max_gpu_memory: 8192  # MB
    max_training_time: 1800  # seconds
    checkpoint_interval: 5000
    
  quality_assessment:
    compute_psnr: true
    compute_ssim: true
    compute_lpips: true
    compute_chamfer: true
    holdout_ratio: 0.1
```

## Testing Strategy

- Full pipeline integration tests: images → SfM → NeRF/Gaussians → mesh
- Pipeline selector tests for different input types and quality settings
- SfM accuracy tests with calibrated camera rigs
- TSDF fusion tests with synthetic depth maps
- Quality metric validation against reference implementations
- End-to-end benchmarks: NeRF-Synthetic, Mip-NeRF 360, Tanks and Temples
- Memory management: GPU usage within configured limits
- Export format validation (glTF validator, PLY parser)

## References

- Schönberger & Frahm — *Structure-from-Motion Revisited* (CVPR 2016) [COLMAP]
- Sarlin et al. — *SuperGlue: Learning Feature Matching with Graph Neural Networks* (CVPR 2020)
- Curless & Levoy — *A Volumetric Method for Building Complex Models from Range Images* (SIGGRAPH 1996)
- Newcombe et al. — *KinectFusion: Real-Time Dense Surface Mapping and Tracking* (ISMAR 2011)
- Mildenhall et al. — *NeRF* (ECCV 2020)
- Kerbl et al. — *3D Gaussian Splatting* (SIGGRAPH 2023)
- Knapitsch et al. — *Tanks and Temples* (SIGGRAPH 2017)
- Zhang — *A Flexible New Technique for Camera Calibration* (T-PAMI 2000)

---

*Navigation: [← Phase 63.4 GaussianSplatRenderer](Phase-63-Gaussian-Splat-Renderer) | [Home](Home) | [Phase 64.1 →](Phase-64)*
