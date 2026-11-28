# IEEE Paper Plan

## 1. Candidate Paper Types

| Type | Requirement | Status |
|---|---|---|
| Implementation paper | Working FPGA design with measured results (Phases 5 to 8) | Primary target |
| Survey paper | Structured review of FPGA/ASIC stereo and multi-view depth accelerators, with taxonomy, comparison table, and identified gaps | Can be drafted in parallel; supplies the related-work section |

## 2. Working Title (provisional)

Pipelined FPGA Architecture for Real-Time Stereo Disparity Estimation Using Parameterized Block Matching

## 3. Paper Structure

| Section | Content |
|---|---|
| Abstract | Problem, method, key measured results (fps, resources, power, accuracy) |
| I. Introduction | Motivation, problem, contribution list |
| II. Related Work | Stereo algorithms; hardware stereo accelerators; gap statement |
| III. Algorithm | SAD block matching, LR check, median filter, fixed-point model |
| IV. Architecture | Block diagram, module descriptions, memory organization, pipeline, latency |
| V. Implementation and Verification | Toolchain, device, verification method |
| VI. Results | Accuracy, resources, Fmax, power, throughput, comparison with CPU and prior work |
| VII. Conclusion | Summary, limitations, future work (multi-view extension) |
| References | IEEE format |

## 4. Contribution Statement (to be finalized from results)

Contributions must be specific and supported by data. Candidate items:
1. A parameterized pipelined architecture with an area/throughput design-space comparison (variants A, B, C).
2. A bit-accurate verification flow against a golden model.
3. Measured accuracy, resource, and power results on a stated FPGA device.
4. A quantified accuracy-versus-precision tradeoff.

## 5. Related-Work Procedure

1. Search IEEE Xplore and Google Scholar with: `FPGA stereo vision disparity`, `real-time stereo matching hardware accelerator`, `SAD block matching FPGA`, `semi-global matching FPGA`, `multi-view stereo hardware`.
2. For each paper, record in a table: algorithm, resolution, disparity range, device, resources, fps, power, accuracy metric.
3. Identify what is not covered; state the gap in one sentence.

## 6. Checklist Before Submission

- Contribution is specific and supported by measured data.
- Comparison with prior work uses comparable resolution, disparity range, and metrics (state any differences).
- Results are reproducible from the repository.
- Figures: architecture diagram, pipeline diagram, accuracy plot, resource table, example disparity maps.
- Guide or faculty review completed.
- Target venue is IEEE-sponsored and indexed; verify on the conference's official IEEE page and on IEEE Xplore before submitting. Check the formatting template and page limit.
- Plagiarism check passed; all figures are original or properly credited.
