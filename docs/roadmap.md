# Extension Roadmap

Version 1 (this repository's baseline) is a two-camera block-matching accelerator. The extensions below build on the verified version 1 datapath and are ordered by dependency.

## Stage 1: Algorithmic Improvements

| Item | Description |
|---|---|
| Cost aggregation | Semi-global matching style path aggregation (4 or 8 directions); evaluate area versus accuracy |
| Sub-pixel refinement | Parabola fit on neighboring costs |
| Confidence output | Uniqueness ratio between best and second-best cost |
| Census transform cost | Illumination-robust matching cost; compare with SAD |

## Stage 2: Multi-View Extension

Generalize the matching core from two views to N views arranged with overlapping fields of view (linear or arc-shaped camera array, analogous to a compound-eye layout).

| Item | Description |
|---|---|
| Multi-baseline matching | Combine cost volumes from camera pairs with different baselines to improve depth range and reduce ambiguity |
| Parameterized view count | N parallel input streams, per-pair cost units, cost fusion block |
| Per-camera geometry table | Stored calibration (baseline, orientation) per view pair |
| Evaluation | Accuracy and resource scaling versus N |

## Stage 3: 3D Reconstruction

| Item | Description |
|---|---|
| Disparity-to-depth conversion | Fixed-point reciprocal unit for Z = f * B / d |
| Point cloud generation | Back-projection of depth to 3D coordinates |
| Frame-to-frame fusion | Pose-aware accumulation (host-side first, hardware assist later) |

## Stage 4: Silicon Path

| Item | Description |
|---|---|
| ASIC feasibility study | Area and power estimate using an open-source flow on a reduced configuration (small window and disparity range) |
| Memory optimization | On-chip SRAM budget for line buffers at target resolution |
| Low-power techniques | Clock gating, reduced precision, operand isolation; measure effect |

## Stage 5: Platform Integration

| Item | Description |
|---|---|
| Camera interface | Synchronized dual-camera capture with rectification stage |
| Host interface | Output of disparity or depth to a processor over a standard interface |
| Demonstration platform | Wheeled or legged robot, or a fixed camera rig, as a test bed for the accelerator |
| Environmental testing | Low-light, textureless, and motion-blur test sets |

## Application Context

Target use cases for a low-power depth accelerator include navigation and mapping on small unmanned platforms in GPS-denied environments. Application requirements (resolution, range, frame rate, power budget) are defined per use case before Stage 2 begins.
