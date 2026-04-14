# Phase 63.4 — GaussianSplatRenderer

## Overview

The GaussianSplatRenderer implements 3D Gaussian Splatting (3DGS) for real-time, photorealistic novel view synthesis. Unlike NeRF's implicit neural representation, 3DGS uses explicit anisotropic 3D Gaussian primitives rasterized via differentiable tile-based splatting. This achieves real-time rendering (>30 FPS at 1080p) while maintaining state-of-the-art visual quality.

## Architecture

```mermaid
graph TB
    subgraph GaussianSplatRenderer
        INIT[SfMInitializer] --> GAUSS[GaussianPrimitives]
        
        subgraph Primitives["Gaussian Parameters"]
            POS["Position μ"]
            COV["Covariance Σ (scale + rotation)"]
            SH["SH Coefficients"]
            OPA["Opacity α"]
        end
        
        GAUSS --> PROJ[GaussianProjector]
        PROJ --> TILE[TileSorter]
        TILE --> BLEND[AlphaBlender]
        BLEND --> IMG[RenderedImage]
        
        IMG --> LOSS[L1 + SSIM Loss]
        LOSS --> GRAD[Gradient Analysis]
        GRAD --> DC[DensityControl]
        DC --> |split/clone/prune| GAUSS
    end
```

## Key Concepts

### 3D Gaussian Representation
Each Gaussian primitive is defined by:
- **Position μ** ∈ ℝ³: center in world space
- **Covariance Σ** ∈ ℝ³ˣ³: parameterized as Σ = RSSᵀRᵀ where R is rotation (quaternion) and S is diagonal scale
- **Opacity α** ∈ [0,1]: learned via sigmoid activation
- **Color**: Spherical harmonic coefficients (degree 0–3) for view-dependent appearance

### Differentiable Rasterization Pipeline

1. **Projection**: Transform 3D Gaussians to 2D screen-space using camera projection. The 2D covariance is: Σ' = J W Σ Wᵀ Jᵀ where J is the Jacobian of the projective transform and W is the view matrix.

2. **Tile Sorting**: Divide screen into 16×16 tiles. Assign each projected Gaussian to overlapping tiles. Radix sort by depth within each tile.

3. **Alpha Blending**: Front-to-back compositing per pixel:
```
C = Σᵢ cᵢ · αᵢ · ∏ⱼ₌₁ⁱ⁻¹(1 - αⱼ)
```

### Adaptive Density Control

| Operation | Trigger | Effect |
|-----------|---------|--------|
| **Clone** | Small Gaussian + large position gradient | Create copy shifted in gradient direction |
| **Split** | Large Gaussian + large position gradient | Replace with 2 smaller Gaussians |
| **Prune** | Opacity below threshold | Remove Gaussian |
| **Reset** | Periodic | Reset all opacities to force pruning |

### Spherical Harmonics
View-dependent color via SH basis functions:
- Degree 0: 1 coefficient × RGB = diffuse color
- Degree 1: 3 coefficients × RGB = linear view dependence
- Degree 2: 5 coefficients × RGB = quadratic effects
- Degree 3: 7 coefficients × RGB = higher-order specular

Total: up to 48 parameters per Gaussian for full degree-3 SH.

## Interface Definitions

```typescript
interface GaussianSplatRenderer {
  initialize(config: GaussianSplatConfig): Promise<void>;
  initFromSfM(points: PointCloud, cameras: CameraPose[]): Promise<GaussianCloud>;
  trainStep(image: ImageData, camera: CameraPose): Promise<TrainStepResult>;
  train(images: ImageData[], cameras: CameraPose[]): Promise<TrainingResult>;
  densifyAndPrune(iteration: number): Promise<DensityControlResult>;
  render(camera: CameraPose, w: number, h: number): Promise<RenderOutput>;
  extractMesh(method: string, resolution: number): Promise<TriangleMesh>;
  compress(config: GaussianCompressionConfig): Promise<GaussianCloud>;
  exportPLY(path: string): Promise<void>;
  evaluateNovelViews(testImages: ImageData[], testCameras: CameraPose[]): Promise<QualityMetrics>;
}
```

## Configuration

```yaml
gaussian_splat_renderer:
  initialization:
    method: sfm_points
    sh_degree_max: 3
  
  rasterization:
    tile_size: 16
    near_plane: 0.01
    far_plane: 100.0
    background_color: [0, 0, 0]
  
  density_control:
    densify_grad_threshold: 0.0002
    densify_interval: 100
    densify_size_threshold: 0.01
    prune_opacity_threshold: 0.005
    opacity_reset_interval: 3000
    max_gaussians: 5_000_000
  
  training:
    position_lr: 0.00016
    scale_lr: 0.005
    rotation_lr: 0.001
    sh_lr: 0.0025
    opacity_lr: 0.05
    num_iterations: 30000
    ssim_loss_weight: 0.2
    
  compression:
    method: quantization
    quantization_bits: 8
```

## NeRF vs. 3D Gaussian Splatting

| Aspect | NeRF | 3D Gaussian Splatting |
|--------|------|----------------------|
| Representation | Implicit (MLP/hash) | Explicit (Gaussian primitives) |
| Rendering | Ray marching (volume rendering) | Rasterization (splatting) |
| Speed | Slow rendering (~seconds/frame) | Real-time (>30 FPS) |
| Training | Minutes to hours | ~30 minutes |
| Quality | Excellent | Excellent (often better) |
| Editability | Difficult | Easy (explicit primitives) |
| Memory | Low (network weights) | High (millions of Gaussians) |
| Dynamic scenes | Deformation fields | Track Gaussians over time |

## Testing Strategy

- Gaussian projection math tests vs. analytical 2D Gaussians
- Tile sorting correctness and depth ordering verification
- Alpha blending tests with known configurations
- Training convergence on Blender dataset: PSNR > 33dB
- Real-time rendering benchmarks: >30 FPS at 1080p
- Density control: Gaussian count stabilization tests
- Compression quality vs. size trade-off analysis
- Novel view evaluation on Mip-NeRF 360 scenes

## References

- Kerbl et al. — *3D Gaussian Splatting for Real-Time Radiance Field Rendering* (SIGGRAPH 2023)
- Luiten et al. — *Dynamic 3D Gaussians: Tracking by Persistent Dynamic View Synthesis* (3DV 2024)
- Wu et al. — *4D Gaussian Splatting for Real-Time Dynamic Scene Rendering* (CVPR 2024)
- Fan et al. — *Tri-MipRF: Tri-Mip Representation for Efficient Anti-Aliasing Neural Radiance Fields* (ICCV 2023)
- Zwicker et al. — *EWA Splatting* (IEEE TVCG 2002)
- Niedermayr et al. — *Compressed 3D Gaussian Splatting* (CVPR 2024)

---

*Navigation: [← Phase 63.3 NeuralRadianceField](Phase-63-Neural-Radiance-Field) | [Home](Home) | [Phase 63.5 SceneReconstructionOrchestrator →](Phase-63-Scene-Reconstruction-Orchestrator)*
