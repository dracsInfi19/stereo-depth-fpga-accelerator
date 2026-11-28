# results: Measured Results

All entries are measured values. Empty cells are filled as phases complete. Method: `docs/evaluation-plan.md`.

## Test Configuration

| Item | Value |
|---|---|
| Image pairs | To be listed |
| Resolution | 320x240 |
| Conversion method | To be documented |
| CPU baseline machine | To be recorded |
| FPGA device and tool version | To be recorded |

## E1: Accuracy versus Window Size (software, D = 32)

| WIN | Bad-pixel % (>1 px) | Bad-pixel % (>2 px) | Mean abs error | CPU time per frame |
|---|---|---|---|---|
| 3 | | | | |
| 5 | | | | |
| 7 | | | | |
| 9 | | | | |
| 11 | | | | |

## E2: Accuracy versus Disparity Range (software, WIN = 7)

| D | Bad-pixel % (>1 px) | Bad-pixel % (>2 px) | Mean abs error |
|---|---|---|---|
| 16 | | | |
| 32 | | | |
| 64 | | | |

## E5: Architecture Variants (FPGA)

| Variant | LUT | FF | BRAM | DSP | Fmax (MHz) | Power (W) | Throughput (fps) | Latency (cycles) |
|---|---|---|---|---|---|---|---|---|
| A: fully parallel | | | | | | | | |
| B: column-sum | | | | | | | | |
| C: time-multiplexed | | | | | | | | |

## E7: Hardware versus CPU

| Platform | Time per frame | Power | Frames per joule |
|---|---|---|---|
| CPU (NumPy) | | | |
| CPU (OpenCV StereoBM) | | | |
| FPGA (best variant) | | | |
