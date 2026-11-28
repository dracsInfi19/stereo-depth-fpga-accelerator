# data: Test Images and Vectors

## Dataset

Middlebury Stereo Datasets (vision.middlebury.edu/stereo). Each scene provides a left image, a right image, and ground-truth disparity.

## Procedure

1. Download a small set of scenes (suggested: 3 to 5) from the Middlebury stereo site.
2. Place them under `data/raw/<scene_name>/` (left image, right image, ground-truth disparity). This directory is not committed.
3. Convert to grayscale and downscale to the project resolution (default 320x240) with a documented method. Scale ground-truth disparity values by the same horizontal factor.
4. Record the scene list and conversion method in `results/README.md`.

## Layout

```
data/
├── raw/        original downloads (git-ignored)
├── processed/  grayscale, resized pairs and ground truth (git-ignored)
└── vectors/    .hex files for testbenches (committed when small)
```

## Vector Files

| File | Content |
|---|---|
| `left.hex`, `right.hex` | One pixel per line, hex, raster order |
| `expected_disp.hex` | Expected disparity per output pixel |
| `expected_valid.hex` | Expected validity flag per output pixel |

## Licensing

Follow the Middlebury dataset usage terms. Do not redistribute the raw images through this repository.
