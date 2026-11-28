# Evaluation Plan

## 1. Metrics

| Metric | Definition | Tool / method |
|---|---|---|
| Throughput | Frames per second = f_clk / (IMG_W * IMG_H + blanking cycles) | Post-route Fmax, simulation cycle count |
| Latency | Clock cycles from first input pixel to first valid output pixel | Simulation |
| Resource utilization | LUTs, flip-flops, BRAM, DSP slices | Synthesis report |
| Maximum frequency | 1 / (clock period - worst negative slack) | Timing report |
| Power | Estimated dynamic and static power | Vendor power estimator at stated clock and activity |
| Accuracy | Bad-pixel percentage: share of pixels with |d - d_gt| > threshold (thresholds 1 and 2 pixels); also mean absolute error | `sw/evaluate.py` against Middlebury ground truth |
| Speedup | CPU time per frame / hardware time per frame | CPU baseline timing |
| Energy efficiency | Frames per joule, or pixels-times-disparities per second per watt | Throughput divided by power |

## 2. Baselines

| Baseline | Purpose |
|---|---|
| NumPy block matcher (`sw/block_matching.py`) | Algorithm-equivalent reference for accuracy and CPU time |
| OpenCV `StereoBM` | Optimized CPU reference |
| Floating-point model versus integer model | Isolates accuracy loss from fixed-point conversion |

CPU baseline conditions (processor model, clock, thread count, compiler flags or library version) are recorded with each measurement.

## 3. Experiments

| ID | Experiment | Variable |
|---|---|---|
| E1 | Accuracy versus window size | WIN in {3, 5, 7, 9, 11} |
| E2 | Accuracy versus disparity range | D in {16, 32, 64} |
| E3 | Accuracy versus pixel precision | 8, 6, 4 bits in matching |
| E4 | Effect of post-processing | none, LR check, LR check + median |
| E5 | Area and Fmax by architecture variant | A (direct), B (column-sum), C (time-multiplexed) |
| E6 | Area and Fmax versus WIN and D | parameter scaling |
| E7 | Hardware versus CPU | throughput and energy |

## 4. Dataset

Middlebury stereo pairs with ground truth (see `data/README.md`). Use a fixed list of image pairs for all experiments; list them in `results/README.md`. Downscale to the project resolution with a documented method.

## 5. Results Reporting

- One table per experiment in `results/README.md`, with units, parameters, tool versions, and target device.
- Plots saved under `results/` (accuracy versus window size, area versus D, Fmax per variant).
- Every reported number is reproducible from a script or a report file committed to the repository.

## 6. Acceptance Criteria (version 1)

- RTL output equals the integer golden model on all test images.
- Timing met at the target clock after place and route.
- Hardware demonstration output matches the model.
- All experiments E1 to E7 populated with measured data.
