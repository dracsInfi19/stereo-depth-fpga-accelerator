# Stereo Depth-Estimation Accelerator (FPGA)

Hardware accelerator in Verilog that computes a dense disparity map from a rectified stereo image pair, processing one pixel pair per clock cycle. The repository contains a Python golden model, RTL, a self-checking verification environment, an FPGA implementation flow, and a performance / area / power evaluation.

Current status: see [STATUS.md](STATUS.md).

---

## 1. Problem Statement

Stereo depth estimation compares two images captured from horizontally offset cameras. For every pixel, the horizontal offset between its positions in the two images (the disparity) is computed. Depth follows from disparity:

```
Z = (f * B) / d
Z : depth, f : focal length (pixels), B : baseline (distance between cameras), d : disparity (pixels)
```

Computational cost of block matching per frame:

```
operations = IMG_W * IMG_H * D * WIN^2
320 * 240 * 32 * 49 = 120,422,400 absolute-difference operations per frame
at 30 fps = about 3.6 x 10^9 operations per second
```

This workload is a bottleneck for general-purpose processors on power-limited embedded platforms (small UAVs, ground robots). The operation is regular, data-parallel, and streaming, which makes it well suited to a dedicated pipelined hardware datapath.

## 2. Objectives

1. Design a synthesizable, parameterized Verilog block-matching stereo accelerator.
2. Verify it bit-accurately against a Python golden model.
3. Implement it on an FPGA and measure throughput, latency, resource utilization, power, and accuracy.
4. Compare against a software baseline (NumPy and OpenCV StereoBM on CPU).
5. Document the design and results to IEEE paper standard.

## 3. Scope

| In scope (version 1) | Out of scope (version 1) |
|---|---|
| Two rectified grayscale input streams | Camera calibration and rectification hardware |
| SAD block matching, winner-take-all | Semi-global matching, deep-learning methods |
| Left-right consistency check, median filter | Color processing |
| Simulation, FPGA synthesis, FPGA demo | ASIC tape-out |
| 320x240 resolution, 32 disparity levels | Robot platform integration |

## 4. System Architecture

```mermaid
flowchart LR
  L[Left pixel stream] --> WL[Line buffers + window generator - left]
  R[Right pixel stream] --> WR[Line buffers + window generator - right]
  WL --> CC[Matching cost array: D parallel SAD units]
  WR --> CC
  CC --> WTA[Pipelined argmin tree - winner-take-all]
  WTA --> PP[Post-processing: LR consistency check, median filter]
  PP --> OUT[Disparity map stream]
```

Detailed module specification: [docs/architecture.md](docs/architecture.md).

## 5. Design Parameters

| Parameter | Default | Description |
|---|---|---|
| IMG_W | 320 | Image width in pixels |
| IMG_H | 240 | Image height in pixels |
| PIX_W | 8 | Bits per pixel (grayscale) |
| WIN | 7 | Matching window size (odd; 5, 7, 9 evaluated) |
| D | 32 | Number of disparity candidates (0 to D-1) |
| SAD_W | 14 | Bits per cost value: ceil(log2(WIN^2 * (2^PIX_W - 1) + 1)) |
| DISP_W | 5 | Bits per disparity output: ceil(log2(D)) |

## 6. Repository Structure

```
.
├── README.md             Project overview
├── STATUS.md             Phase status table and progress log
├── docs/
│   ├── algorithm.md      Stereo geometry and block-matching algorithm
│   ├── architecture.md   Hardware architecture and module specification
│   ├── build-guide.md    Phase-by-phase build procedure
│   ├── verification-plan.md
│   ├── evaluation-plan.md
│   ├── paper-plan.md     IEEE paper structure and checklist
│   ├── roadmap.md        Extension roadmap
│   ├── glossary.md
│   └── resources.md      References and learning material
├── sw/                   Python golden model and analysis scripts
├── rtl/                  Verilog source
├── tb/                   Testbenches
├── fpga/                 Constraints, synthesis scripts, reports
├── data/                 Test image instructions and generated vectors
└── results/              Measured results and plots
```

## 7. Project Phases

| Phase | Name | Deliverable | Exit criterion |
|---|---|---|---|
| 0 | Setup and planning | Repository, documentation | Documentation committed |
| 1 | Theory | Notes on stereo geometry, SAD, WTA | Can derive depth from disparity and explain each pipeline block |
| 2 | Software reference | Python block matcher on Middlebury pairs | Disparity map visually correct; bad-pixel metric computed |
| 3 | Hardware-oriented model | Fixed-point, bit-accurate Python model with post-processing | Model output exported as test vectors |
| 4 | RTL design | Synthesizable Verilog modules | Each module simulates correctly in isolation |
| 5 | Verification | Self-checking testbenches, regression script | RTL output matches golden model exactly on all test images |
| 6 | Synthesis and optimization | Resource, timing, power reports | Timing met at target clock; area and Fmax recorded |
| 7 | FPGA implementation | Bitstream, board demo | Disparity output verified on hardware |
| 8 | Evaluation | Results tables and plots | All metrics in the evaluation plan measured |
| 9 | Documentation and paper | Final README, IEEE-format paper draft | Paper draft complete |

Procedure for each phase: [docs/build-guide.md](docs/build-guide.md).

## 8. Evaluation Metrics

Throughput (frames per second), latency (clock cycles), resource utilization (LUT, FF, BRAM, DSP), power, accuracy (bad-pixel percentage against ground truth), and speedup and efficiency against the CPU baseline. Method: [docs/evaluation-plan.md](docs/evaluation-plan.md).

## 9. Extension Roadmap

Multi-view (more than two cameras) matching, cost aggregation improvements, ASIC feasibility study, and platform integration. See [docs/roadmap.md](docs/roadmap.md).

## 10. References

See [docs/resources.md](docs/resources.md).

## License

MIT. See [LICENSE](LICENSE).
