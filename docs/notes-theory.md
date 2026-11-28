# Phase 1 Notes: Stereo Theory

Complete each section in your own words. Add diagrams (hand-drawn photos are acceptable) where noted. Answers are written by the project owner; do not copy from `algorithm.md`.

## 1. Depth from Disparity

1. Draw the top view of two parallel cameras (baseline B, focal length f) observing one scene point at depth Z. Mark x_L and x_R.
2. Derive Z = f * B / d from similar triangles.
3. Which gives larger disparity: a near object or a far object? Why?
4. Effect of increasing B on depth resolution at long range. Effect on the maximum measurable disparity.

## 2. Matching

1. Why must a pixel be matched using a window, not a single pixel value?
2. Why does rectification reduce the search from 2D to 1D?
3. Define SAD in one formula. What does a low value mean?
4. Effect of a small window versus a large window on (a) noise, (b) depth edges, (c) hardware area.

## 3. Worked Example

Given two 5x5 grayscale arrays (L and R) with D = 3 and a 3x3 window, compute SAD for the center pixel of L at d = 0, 1, 2. State the selected disparity.

| d | SAD | 
|---|---|
| 0 | |
| 1 | |
| 2 | |

Selected disparity: 

## 4. Failure Cases

For each, state why block matching fails and one mitigation:

| Case | Why it fails | Mitigation |
|---|---|---|
| Textureless region (blank wall) | | |
| Occlusion (visible in one image only) | | |
| Repeated pattern (fence, tiles) | | |
| Different brightness between cameras | | |

## 5. Hardware Mapping

1. Estimate operations per frame for 320x240, D = 32, WIN = 7. State the result per second at 30 fps.
2. Why is this operation suited to a pipelined hardware datapath?
3. What does a line buffer store, and why is it needed in a streaming design?
4. How many absolute-difference units does the fully parallel design need for D = 32, WIN = 7?

## 6. Open Questions

List anything unclear. These are discussed before starting Phase 2.
