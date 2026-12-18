# yolov13 · `yolov13x_part2-c1200`

NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `yolov13x`

## Test environment

| Item | Value |
|---|---|
| Board | Aura · NX-5 (C1200) |
| System | BST OS `V2.1.1_20261210-224245_391612`, kernel `6.1.64-rt17` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.2.3`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **65.376 ms** (rounds: 65.376, 65.381, 65.362 ms, 20 inferences per round) |
| Equivalent rate | **15.30 FPS** |
| Probe latency | 65.384 ms |
| NPU memory | 245.6 MiB (weights 27.2 MiB, internal 209.9 MiB, I/O 8.5 MiB) |
| Stability | 76 inferences in 5.05 s, 0 failures |
| `yolov13x` (each package once) | **263.715 ms / 3.79 FPS** |
| Model UID | `0xe3e5c8f1` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 768 × 80 × 80 × 1 | INT8 | DWH |
| in 1 | 768 × 40 × 40 × 1 | INT8 | DWH |
| out 0 | 768 × 20 × 20 × 1 | INT8 | DWH |
| out 1 | 768 × 40 × 40 × 1 | INT16 | DWH |

## Package

Directory `model/c1200/yolov13x_part2-c1200/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 28,506,944 | `434e425d959d3545ed8b160e3b3d001ea88c6777de353aa68dc9a617fa40d653` |
| `yolov13x_part2.ModelGraph.bin` | 1,516 | `82fa2234e1bab4fa7bbce3e926fd66730208fc5ca51f83c4cdcbf5688d3df56f` |
| `yolov13x_part2.ModelGraph.bin.txt` | 27,098 | `84dbb77f1f3d469adcbf7b3045809f8ad085bdf108253f4b289a2742de388eb0` |
| `yolov13x_part2.meta` | 2,674 | `2e2f4512aca6ca01922af84184a11b74bf9f64010776f7954db8e089fe09cd8b` |
| `yolov13x_part2.sdag.bin` | 211,456 | `f557cf81cc6adb72451e4e995fbc0ce2cbd39dd79c3eea9cf9604390d0a4ce53` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/c1200/yolov13x_part2-c1200
```
