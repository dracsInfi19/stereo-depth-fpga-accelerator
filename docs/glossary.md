# Glossary

| Term | Definition |
|---|---|
| Stereo vision | Estimating depth from two images taken from different horizontal positions |
| Baseline (B) | Distance between the two camera centers |
| Focal length (f) | Distance from lens center to image sensor, expressed in pixels for depth formulas |
| Disparity (d) | Horizontal pixel offset of the same scene point between the left and right images |
| Depth (Z) | Distance from the camera plane to the scene point; Z = f * B / d |
| Rectification | Image transformation that makes corresponding points lie on the same row |
| Epipolar line | Line in the second image on which the match of a first-image point must lie; horizontal after rectification |
| Block matching | Finding the match of a pixel by comparing the window around it with windows at candidate positions |
| Window | Square pixel neighborhood (WIN x WIN) used for comparison |
| SAD | Sum of Absolute Differences; matching cost, lower means more similar |
| WTA | Winner-take-all; choose the candidate with the lowest cost |
| Occlusion | Scene point visible in one image only; has no valid match |
| LR check | Left-right consistency check; validates a match by matching in the reverse direction |
| Bad-pixel percentage | Share of pixels whose disparity error exceeds a threshold against ground truth |
| Line buffer | Memory holding previous image rows so a vertical neighborhood is available while pixels stream in |
| Pipeline | Division of a datapath into registered stages so a new input is accepted every clock cycle |
| Latency | Clock cycles between an input and its corresponding output |
| Throughput | Results produced per unit time (here, pixels per clock) |
| RTL | Register-transfer level; hardware description in Verilog |
| Golden model | Software reference whose outputs the hardware must reproduce exactly |
| Testbench | Simulation code that drives inputs to a design and checks outputs |
| Synthesis | Translation of RTL into logic elements of the target device |
| Place and route | Assignment of logic to physical device locations and wiring |
| LUT, FF, BRAM, DSP | FPGA resources: look-up table, flip-flop, block RAM, digital signal processing slice |
| Fmax | Maximum clock frequency at which timing is met |
| WNS | Worst negative slack; negative value means timing is violated |
| PPA | Power, performance, area |
