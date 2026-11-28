# Build Guide

Each phase lists: goal, concepts to study, tasks, deliverables, and an exit check. The design and code are written by the project owner; this guide specifies what to build and how to confirm it is correct. Update [STATUS.md](../STATUS.md) at the end of each phase.

---

## Phase 1: Theory

**Goal:** Understand stereo geometry and block matching well enough to explain each hardware block.

**Concepts:** pinhole camera model, baseline, disparity, rectification, SAD cost, winner-take-all, occlusion.

**Tasks:**
1. Derive Z = f * B / d from similar triangles.
2. Work one SAD example by hand on two 5x5 arrays with D = 3.
3. Read [algorithm.md](algorithm.md) fully and write a one-page summary in your own words.

**Deliverable:** `docs/notes-theory.md` (own words, with the hand-worked example).

**Exit check:** Can state the effect of window size and disparity range on accuracy and area without referring to notes.

---

## Phase 2: Software Reference

**Goal:** A working floating-point or integer block matcher in Python.

**Concepts:** NumPy array indexing, image loading, evaluation against ground truth.

**Tasks:**
1. Download one Middlebury stereo pair and its ground-truth disparity (see [data/README.md](../data/README.md)). Convert to grayscale.
2. Implement SAD block matching with explicit loops first (correctness), then vectorize (speed).
3. Produce a disparity map and display it.
4. Sweep WIN in {3, 5, 7, 9, 11} and D in {16, 32, 64}. Record bad-pixel percentage (threshold 1 pixel and 2 pixels) for each.
5. Compare against OpenCV StereoBM on the same pair.

**Deliverables:** `sw/block_matching.py`, `sw/evaluate.py`, a results table in `results/software_baseline.md`.

**Exit check:** Disparity map is visually correct (near objects bright, far objects dark) and the sweep table is complete.

---

## Phase 3: Hardware-Oriented Model

**Goal:** A bit-accurate integer model identical in arithmetic to the planned RTL.

**Concepts:** fixed-point widths, overflow, tie-breaking, border policy.

**Tasks:**
1. Rewrite the matcher with only integer arithmetic and explicit bit widths (use NumPy integer types or Python integers with masking).
2. Implement the border policy and tie-break rule from [algorithm.md](algorithm.md) sections 7 and 9.
3. Add the left-right consistency check and 3x3 median filter as separate functions.
4. Choose the first RTL parameters (suggested: 320x240, WIN = 7, D = 32) from the Phase 2 sweep.
5. Write a script that exports input pixel streams and expected outputs as hex files for `$readmemh`.

**Deliverables:** `sw/golden_model.py`, `sw/export_vectors.py`, vectors under `data/vectors/`.

**Exit check:** Integer model accuracy is within 1 percentage point of the Phase 2 floating-point result.

---

## Phase 4: RTL Design

**Goal:** Synthesizable Verilog for each module in [architecture.md](architecture.md).

**Concepts:** synchronous design, shift registers, block RAM inference, pipelining, valid-flag propagation, adder trees, comparator trees.

**Tasks (in this order, one module at a time):**
1. `abs_diff`: test with exhaustive 8-bit input pairs.
2. `sad_unit`: single window, pipelined adder tree. Compare against the golden model for random windows.
3. `line_buffer`: verify the output column against the expected image rows.
4. `window_gen`: verify window contents cycle by cycle against the model.
5. `sad_array`: D instances; verify all D costs for a given window position.
6. `argmin_tree`: verify minimum, index, and tie-break on random and constructed inputs.
7. `ctrl`: frame/line counters, border validity, flag alignment.
8. `stereo_top`: integrate; run one full image.
9. Add `lr_check` and `median3x3` after the core path matches the model.

**Deliverables:** `rtl/*.v`, one testbench per module in `tb/`.

**Exit check:** Every module passes its own testbench; lint (`verilator --lint-only -Wall`) reports no warnings.

---

## Phase 5: Verification

**Goal:** Prove RTL equals the golden model on the full image set.

**Tasks:**
1. Write a self-checking top-level testbench that reads input hex vectors, drives the stream, captures the output, and compares each pixel to the expected vector.
2. Report the first mismatch (x, y, expected, actual) and stop on error.
3. Write a regression script that runs all testbenches and prints a pass/fail summary.
4. Add directed tests: image border, d = 0 and d = D-1 matches, equal-cost ties, constant (textureless) image, back-to-back frames, `in_valid` gaps.
5. Add randomized stimulus with fixed seeds.

**Deliverables:** `tb/tb_stereo_top.v`, `tb/run_all.sh` (or Makefile), waveform review notes.

**Exit check:** Regression passes with zero mismatches across all directed, random, and Middlebury image tests.

---

## Phase 6: Synthesis and Optimization

**Goal:** Measured area, timing, and power; optimized design.

**Tasks:**
1. Synthesize with the target tool (Vivado or Quartus). Add a clock constraint.
2. Record LUT, FF, BRAM, DSP, and worst negative slack.
3. If timing fails, locate the critical path and add pipeline stages; re-verify after every change.
4. Implement variant B (column-sum) from [architecture.md](architecture.md) section 6 and compare area and Fmax.
5. Record power from the tool estimate.

**Deliverables:** `fpga/reports/`, a variant comparison table in `results/`.

**Exit check:** Timing met at the target clock; regression still passes after every optimization.

---

## Phase 7: FPGA Implementation

**Goal:** Disparity output verified on hardware.

**Tasks:**
1. Create pin constraints and a board-level wrapper.
2. Stage 1: load a stored image pair from on-chip memory and output the disparity over a debug interface (UART, VGA, or HDMI).
3. Stage 2 (optional): camera input.
4. Compare the hardware output with the golden model output.

**Deliverables:** bitstream, `fpga/README.md` with build and run steps, photo or capture of the output.

**Exit check:** Hardware output matches the golden model for the stored test pair.

---

## Phase 8: Evaluation

**Goal:** Complete measured results per [evaluation-plan.md](evaluation-plan.md).

**Tasks:** Measure all listed metrics for each variant, generate plots, fill `results/README.md`.

**Exit check:** Every cell in the results tables is populated with a measured value.

---

## Phase 9: Documentation and Paper

**Goal:** Final documentation and an IEEE-format draft per [paper-plan.md](paper-plan.md).

**Tasks:** Update README and architecture diagrams to match the final design; write the paper; tag release `v1.0`.

**Exit check:** A reader can reproduce the simulation results from the README alone.

---

## Working Rules

- Commit after each completed module or script, with a message of the form `rtl: add sad_unit` or `sw: add golden model`.
- Never modify the golden model to match failing RTL without first determining which is wrong.
- Keep every parameter change reflected in both the model and the RTL.
