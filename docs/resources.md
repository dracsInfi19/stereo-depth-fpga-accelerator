# Resources

## Stereo Vision and Algorithms

- D. Scharstein, R. Szeliski, "A Taxonomy and Evaluation of Dense Two-Frame Stereo Correspondence Algorithms," International Journal of Computer Vision, 2002. Defines the standard evaluation methodology.
- R. Szeliski, *Computer Vision: Algorithms and Applications* (author's online edition), stereo correspondence chapter.
- H. Hirschmuller, "Stereo Processing by Semiglobal Matching and Mutual Information," IEEE Transactions on Pattern Analysis and Machine Intelligence, 2008. Basis for the Stage 1 extension.
- R. Hartley, A. Zisserman, *Multiple View Geometry in Computer Vision*. Reference for epipolar geometry and rectification.

## Datasets

- Middlebury Stereo Datasets (vision.middlebury.edu/stereo): image pairs with ground-truth disparity. Primary dataset for this project.
- KITTI Stereo Benchmark: outdoor driving scenes; optional additional evaluation.

## Hardware Design

- P. P. Chu, *FPGA Prototyping by Verilog Examples*. Synchronous design, FSMs, and board-level practice.
- HDLBits (hdlbits.01xz.net): Verilog exercises for practice.
- Vendor documentation for the target FPGA family: block RAM inference guidelines, timing closure guides, power estimator user guide.
- Related-work search terms: see [paper-plan.md](paper-plan.md), section 5.

## Tools

| Purpose | Tool |
|---|---|
| Simulation | Icarus Verilog, Verilator |
| Waveforms | GTKWave |
| Lint | Verilator (`--lint-only -Wall`) |
| Python | NumPy, OpenCV, Matplotlib |
| Python testbench (optional) | cocotb |
| FPGA synthesis | Vivado (Xilinx) or Quartus (Intel) |
| Open-source flow (optional) | Yosys and nextpnr, for supported devices |

## Additional Reading to Collect During Phase 8 and 9

Peer-reviewed FPGA stereo accelerator papers found through the search procedure in the paper plan. Record each in a comparison table (algorithm, resolution, disparity range, device, resources, fps, power, accuracy).
