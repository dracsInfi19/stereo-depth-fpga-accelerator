# sw: Python Golden Model and Analysis

| File | Purpose | Phase |
|---|---|---|
| `block_matching.py` | Floating-point / straightforward SAD block matcher | 2 |
| `evaluate.py` | Bad-pixel percentage and mean absolute error against ground truth | 2 |
| `golden_model.py` | Bit-accurate integer model matching the RTL | 3 |
| `export_vectors.py` | Writes `.hex` input and expected-output files for testbenches | 3 |
| `plot_results.py` | Generates plots for `results/` | 8 |

## Environment

```
python -m venv .venv
pip install numpy opencv-python matplotlib
```

## Rules

- The golden model uses integer arithmetic with explicit bit widths.
- Border policy and tie-breaking follow `docs/algorithm.md` sections 7 and 9.
- Any parameter change is applied to the model and the RTL together.
