# Algorithm: Stereo Block Matching

## 1. Stereo Geometry

Two cameras are mounted with parallel optical axes and a horizontal separation (baseline) B. A scene point projects to horizontal image coordinates x_L (left image) and x_R (right image). The disparity is:

```
d = x_L - x_R      (d >= 0 for points in front of the cameras)
```

Depth:

```
Z = (f * B) / d
```

Larger disparity corresponds to smaller depth. Depth resolution degrades with distance because dZ/dd = -(f * B) / d^2.

## 2. Rectification

Block matching assumes corresponding points lie on the same image row (epipolar lines are horizontal). Real camera pairs require calibration and rectification to satisfy this. Version 1 uses pre-rectified image pairs (Middlebury datasets), so the matching search is one-dimensional along the row.

## 3. Block Matching with SAD

For a left-image pixel at (x, y), with window size WIN and half-window r = (WIN - 1) / 2:

```
cost(x, y, d) = sum over i in [-r, r], j in [-r, r] of | L(x + i, y + j) - R(x + i - d, y + j) |
```

Disparity selection (winner-take-all):

```
disp(x, y) = argmin over d in [0, D-1] of cost(x, y, d)
```

Window size tradeoff:

| Window | Behavior |
|---|---|
| Small | Sharp depth edges, noisy in low-texture regions |
| Large | Smooth result in low-texture regions, blurred depth edges, higher area |

## 4. Computational Complexity

```
operations per frame = IMG_W * IMG_H * D * WIN^2
```

Direct hardware implementation instantiates D parallel SAD units, each with WIN^2 absolute-difference units and an adder tree: D * WIN^2 = 32 * 49 = 1568 absolute-difference units for default parameters.

## 5. Optimization: Incremental (Column-Sum) SAD

Adjacent windows overlap in WIN - 1 columns. For each disparity, a per-column absolute-difference sum can be computed once and reused:

```
colsum(x, d)  = sum over j in [-r, r] of | L(x, y + j) - R(x - d, y + j) |
SAD(x, d)     = SAD(x - 1, d) + colsum(x + r, d) - colsum(x - r - 1, d)
```

This reduces per-pixel work per disparity from WIN^2 to approximately 2 * WIN operations at the cost of column-sum storage. It is a design-space exploration item for Phase 6 (see docs/architecture.md, section 6).

## 6. Post-Processing

**Left-right consistency check.** Compute disparity with the left image as reference (d_L) and with the right image as reference (d_R). A pixel is valid if |d_L(x) - d_R(x - d_L(x))| <= 1. Invalid pixels are flagged. This removes occlusion and mismatch errors. The hardware cost is a second matching pass or reuse of the same cost values.

**Median filter.** A 3x3 median filter on the disparity map removes isolated outliers.

**Uniqueness / confidence (optional).** Compare the minimum cost with the second-lowest cost; reject if the ratio is above a threshold.

**Sub-pixel refinement (optional).** Fit a parabola through the costs at d-1, d, d+1 to obtain fractional disparity.

## 7. Border Handling

- For x < d, the right pixel R(x - d) does not exist. Define a policy and apply it identically in the golden model and RTL (for example, treat such candidates as invalid with maximum cost).
- Pixels within r of the image border have an incomplete window. Define a policy (output flagged invalid, or replicate edge pixels) and document it in the model.

## 8. Fixed-Point Considerations

- Pixels: 8-bit unsigned.
- Absolute difference: 8-bit unsigned.
- SAD: ceil(log2(WIN^2 * 255 + 1)) bits. For WIN = 7 this is 14 bits.
- Reduced-precision matching (4 to 6 bits per pixel) is an optional area optimization. Its accuracy effect is measured in Phase 3.
- All golden model arithmetic after Phase 3 must be integer arithmetic with explicit bit widths, so the RTL can match it exactly.

## 9. Tie-Breaking

When multiple disparities have equal minimum cost, the selected disparity must be deterministic. Default rule: select the smallest d. This rule is implemented identically in the golden model and the argmin tree.
