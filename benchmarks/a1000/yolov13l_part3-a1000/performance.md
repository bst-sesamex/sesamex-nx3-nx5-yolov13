# yolov13 · `yolov13l_part3-a1000`

NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `yolov13l`

## Test environment

| Item | Value |
|---|---|
| Board | Kalos · NX-3 (A1000) |
| System | BST OS `2.1.0_20261117-001338_371859`, kernel `5.10.59+2.0.0-rt52` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.1.5`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **24.508 ms** (rounds: 24.496, 24.508, 24.572 ms, 20 inferences per round) |
| Equivalent rate | **40.80 FPS** |
| Probe latency | 24.490 ms |
| NPU memory | 117.9 MiB (weights 14.5 MiB, internal 97.3 MiB, I/O 6.0 MiB) |
| Stability | 192 inferences in 5.02 s, 0 failures |
| `yolov13l` (each package once) | **321.189 ms / 3.11 FPS** |
| Model UID | `0x116a18cb` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 512 × 80 × 80 × 1 | INT8 | DWH |
| in 1 | 512 × 40 × 40 × 1 | INT8 | DWH |
| in 2 | 512 × 20 × 20 × 1 | INT8 | DWH |
| in 3 | 512 × 40 × 40 × 1 | INT8 | DWH |
| out 0 | 144 × 80 × 80 × 1 | INT8 | DWH |
| out 1 | 144 × 40 × 40 × 1 | INT8 | DWH |
| out 2 | 144 × 20 × 20 × 1 | INT8 | DWH |

## Package

Directory `model/a1000/yolov13l_part3-a1000/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 15,252,224 | `cc80f7920ecbeee6180635f4c68089d0dea3f3d1940d8d923e4a5bf95d0269e0` |
| `yolov13l_part3.ModelGraph.bin` | 1,400 | `d85ad23711c5710e81ff8bbfbf586e901387daf9aab9dae92d16b637190b345a` |
| `yolov13l_part3.ModelGraph.bin.txt` | 24,926 | `c1db36b9d17a11a56b6cdbbbeb9c6edf80676cee2770663f75cdd9bcd1c6b93f` |
| `yolov13l_part3.meta` | 10,308 | `e1f74c60ddfdef189559db86b18a9c77d70faaa69f5f7e25100df36bd74d64b5` |
| `yolov13l_part3.sdag.bin` | 118,016 | `650bd1af131b799f329e1577a7d3b4a3e9db36fb53a6feda2010f03fd5895abd` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/a1000/yolov13l_part3-a1000
```
