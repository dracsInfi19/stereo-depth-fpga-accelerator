# Hardware Architecture

## 1. Top-Level Interface

Streaming interface, one pixel pair per clock when `in_valid` is asserted.

| Signal | Dir | Width | Description |
|---|---|---|---|
| clk | in | 1 | System clock |
| rst_n | in | 1 | Active-low synchronous reset |
| in_valid | in | 1 | Input pixel pair valid |
| in_sof | in | 1 | Start of frame |
| in_eol | in | 1 | End of line |
| left_pix | in | PIX_W | Left image pixel |
| right_pix | in | PIX_W | Right image pixel |
| out_valid | out | 1 | Output disparity valid |
| out_sof | out | 1 | Start of output frame |
| out_eol | out | 1 | End of output line |
| disp | out | DISP_W | Disparity value |
| disp_ok | out | 1 | Pixel passed validity checks (border, LR check) |

Pixels are delivered in raster order (left to right, top to bottom).

## 2. Dataflow

```
left_pix  -> line_buffer -> window_gen (WIN x WIN) ----------------------+
                                                                          +-> sad_array (D units) -> argmin_tree -> post_proc -> disp
right_pix -> line_buffer -> window_gen (WIN rows x (WIN + D - 1) cols) --+
```

## 3. Module Specification

| Module | Function | Key parameters |
|---|---|---|
| `line_buffer` | Stores the previous WIN-1 image rows; outputs a WIN-pixel vertical column per clock. Implemented in block RAM or shift registers. | IMG_W, WIN, PIX_W |
| `window_gen` | Shift-register array that holds a WIN x WIN window (left) or a WIN x (WIN + D - 1) window (right). | WIN, D, PIX_W |
| `abs_diff` | Combinational absolute difference of two PIX_W values. | PIX_W |
| `sad_unit` | Sum of WIN^2 absolute differences with a pipelined adder tree. | WIN, PIX_W, SAD_W |
| `sad_array` | D `sad_unit` instances, one per disparity candidate. | D, WIN |
| `argmin_tree` | Pipelined comparator tree returning minimum cost and its index; tie-break to smallest index. | D, SAD_W, DISP_W |
| `lr_check` | Left-right consistency validation (optional in first RTL version). | D, DISP_W |
| `median3x3` | 3x3 median filter on the disparity stream (optional in first RTL version). | DISP_W, IMG_W |
| `ctrl` | Frame/line counters, border validity, valid/sof/eol alignment through pipeline stages. | IMG_W, IMG_H, WIN |
| `stereo_top` | Top-level integration. | all |

Each module is developed and verified in isolation before integration.

## 4. Memory Sizing (default parameters)

| Memory | Size | Notes |
|---|---|---|
| Left line buffers | (WIN-1) * IMG_W * PIX_W = 6 * 320 * 8 = 15,360 bits | Block RAM |
| Right line buffers | 15,360 bits | Block RAM |
| Left window registers | WIN * WIN * PIX_W = 392 bits | Flip-flops |
| Right window registers | WIN * (WIN + D - 1) * PIX_W = 7 * 38 * 8 = 2,128 bits | Flip-flops |

## 5. Latency

Output for pixel (x, y) is available after the window is fully populated and the pipeline is filled:

```
latency (cycles) = (WIN/2) * IMG_W + (WIN/2)        window fill (integer division)
                 + adder-tree pipeline stages       about ceil(log2(WIN^2)) + 1
                 + argmin-tree pipeline stages      ceil(log2(D))
                 + post-processing stages
```

Throughput target: 1 pixel per clock. Frame rate = f_clk / (IMG_W * IMG_H) at no blanking.

Example: f_clk = 100 MHz, 320x240 gives 100e6 / 76,800 = 1302 frames per second (compute bound; camera interface limits real frame rate).

## 6. Design-Space Exploration

| Variant | Description | Expected tradeoff |
|---|---|---|
| A. Fully parallel direct | D sad_units, each with WIN^2 abs_diff units | Highest area, 1 pixel/clock |
| B. Column-sum incremental | Reuse column sums (algorithm.md section 5) | Lower area, extra storage and control |
| C. Time-multiplexed | Fewer sad_units reused over multiple cycles | Lowest area, throughput below 1 pixel/clock |
| D. Reduced precision | 4 to 6 bit pixels in matching | Lower area, accuracy loss to be measured |

Implement variant A first, then B. Compare variants in Phase 8.

## 7. Design Rules

- Fully synchronous, single clock domain, synchronous reset.
- Parameterized widths; no hard-coded constants outside localparams.
- Every pipeline stage carries its valid/sof/eol flags.
- Naming: modules lower_snake_case, parameters UPPER_CASE, signals suffix `_r` for registers.
- No latches; no combinational loops; lint-clean (Verilator `--lint-only -Wall`).
