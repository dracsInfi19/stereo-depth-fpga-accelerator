# rtl: Verilog Source

Module list, interfaces, and parameters are specified in `docs/architecture.md`.

## Module Status

| Module | File | Status |
|---|---|---|
| abs_diff | `abs_diff.v` | Not started |
| sad_unit | `sad_unit.v` | Not started |
| line_buffer | `line_buffer.v` | Not started |
| window_gen | `window_gen.v` | Not started |
| sad_array | `sad_array.v` | Not started |
| argmin_tree | `argmin_tree.v` | Not started |
| ctrl | `ctrl.v` | Not started |
| lr_check | `lr_check.v` | Not started |
| median3x3 | `median3x3.v` | Not started |
| stereo_top | `stereo_top.v` | Not started |

## Coding Rules

- Single clock domain, synchronous active-low reset.
- Parameterized widths; constants as `localparam`.
- Pipeline flags (`valid`, `sof`, `eol`) carried with data through every stage.
- No latches, no combinational loops; lint with `verilator --lint-only -Wall`.
