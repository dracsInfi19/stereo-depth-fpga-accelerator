# Verification Plan

## 1. Strategy

The Python golden model (`sw/golden_model.py`) is the reference. The RTL is correct when its output is bit-identical to the model for every test stimulus. Verification is self-checking: testbenches compare against expected vectors and report pass/fail without manual waveform inspection.

## 2. Levels

| Level | Scope | Method |
|---|---|---|
| Unit | Each module (`abs_diff`, `sad_unit`, `line_buffer`, `window_gen`, `sad_array`, `argmin_tree`, `ctrl`, `lr_check`, `median3x3`) | Dedicated testbench; expected values from the model or exhaustive enumeration |
| Integration | `stereo_top` | Full-image streams through the complete pipeline |
| System | FPGA board | Hardware output compared with the model output |

## 3. Test Categories

| Category | Cases |
|---|---|
| Exhaustive | `abs_diff`: all 65,536 input pairs |
| Directed | Image borders, d = 0, d = D-1, equal-cost ties, constant image, maximum-cost saturation (all-255 versus all-0), back-to-back frames, `in_valid` deassertion mid-line |
| Random | Random pixel windows and images with fixed seeds (seed recorded in log) |
| Real data | Middlebury pairs at the project resolution |
| Reset | Reset asserted mid-frame, then a clean frame |

## 4. Checking Mechanism

1. `sw/export_vectors.py` writes `left.hex`, `right.hex`, `expected_disp.hex`, and `expected_valid.hex`.
2. Testbench loads the files with `$readmemh`, drives the stream, and captures `disp` and `disp_ok` when `out_valid` is high.
3. Each captured pixel is compared with the expected value. The first mismatch prints x, y, expected, and actual, then the simulation ends with a failure status.
4. Output pixel count is checked against IMG_W * IMG_H, and `out_sof` / `out_eol` positions are checked.

## 5. Assertions

- `out_valid` count per frame equals IMG_W * IMG_H.
- No `X` or `Z` on outputs while `out_valid` is high.
- Pipeline flags (`valid`, `sof`, `eol`) stay aligned with data at every stage.

## 6. Regression

`tb/run_all.sh` runs every testbench and prints a summary table (test name, pass/fail, cycle count). A change is accepted only when the full regression passes.

## 7. Coverage Targets

- All disparity values 0 to D-1 observed at the output across the test set.
- Border conditions (first and last row, first and last column, x < d) exercised.
- Tie-break path exercised in `argmin_tree`.
- Statement and branch coverage reported by the simulator where supported.

## 8. Debug Procedure

1. Reproduce on the smallest failing stimulus.
2. Compare model and RTL intermediate values (window contents, cost array, argmin) at the failing pixel.
3. Determine whether the model or the RTL deviates from the specification in `docs/`.
4. Fix, then re-run the full regression.

## 9. Tools

Icarus Verilog or Verilator for simulation, GTKWave for waveforms, Python for vector generation and comparison. Optional: cocotb for Python-based testbenches.
