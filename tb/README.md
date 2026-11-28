# tb: Testbenches

One testbench per RTL module plus a top-level self-checking testbench. Verification method: `docs/verification-plan.md`.

## Planned Files

| File | Target |
|---|---|
| `tb_abs_diff.v` | Exhaustive test of all input pairs |
| `tb_sad_unit.v` | Random windows against model |
| `tb_line_buffer.v` | Row/column output check |
| `tb_window_gen.v` | Window contents cycle by cycle |
| `tb_sad_array.v` | All D costs per window position |
| `tb_argmin_tree.v` | Minimum, index, tie-break |
| `tb_stereo_top.v` | Full-image comparison with expected vectors |
| `run_all.sh` | Regression runner with pass/fail summary |

## Run (to be completed in Phase 5)

```
./run_all.sh
```
