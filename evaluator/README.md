English | [简体中文](./README_cn.md)

# YOLOv13 (Official) Evaluation & Benchmarks (C1200 & A1000)

## NPU inference benchmark

2026-12-18 · libbsnnrt 0.13.0 · firmware master-v8.0.0 · automatic engine selection.

| Board | System | Kernel | bstnpu driver |
|---|---|---|---|
| NX-3000-D008-M | 2.1.0_20261117-001338_371859 | 5.10.59+2.0.0-rt52 | 0.1.5 |
| NX-5000-D016-M | V2.1.1_20261210-224245_391612 | 6.1.64-rt17 | 0.2.3 |

Each package runs with random inputs and batch size 1. After one warm-up, a monotonic clock on the board measures only `bsnn_run` and `bsnn_wait`. Input copies, explicit memory synchronization and CPU pre- and post-processing are excluded. Each of three rounds averages N calls. The reported latency is the median of the three round means. Equivalent FPS is 1000 divided by latency in milliseconds. For split models, each package contributes its independently measured latency once. This sum excludes inter-stage processing and repeated calls. It does not measure full task throughput.

An independent two-call probe sets N to 50 below 15 ms, 20 from 15 to under 80 ms, 8 from 80 to under 300 ms, or 3 at 300 ms and above. Single-package rates use unrounded latency. Split estimates add the reported millisecond values. A separate stability test runs for at least five seconds and counts calls by completion status. Numbered links lead to the reports. Timing does not verify accuracy.

| Model | Packages | NX-3000-D008-M (ms / FPS) | NX-5000-D016-M (ms / FPS) |
|---|---:|---:|---:|
| `yolov13l` | 3 | 321.189 / 3.11 ([1](../benchmarks/a1000/yolov13l_part1-a1000/performance.md) [2](../benchmarks/a1000/yolov13l_part2-a1000/performance.md) [3](../benchmarks/a1000/yolov13l_part3-a1000/performance.md)) | 186.542 / 5.36 ([1](../benchmarks/c1200/yolov13l_part1-c1200/performance.md) [2](../benchmarks/c1200/yolov13l_part2-c1200/performance.md) [3](../benchmarks/c1200/yolov13l_part3-c1200/performance.md)) |
| `yolov13n` | 2 | 67.484 / 14.82 ([1](../benchmarks/a1000/yolov13n_part1-a1000/performance.md) [2](../benchmarks/a1000/yolov13n_part2-a1000/performance.md)) | 36.923 / 27.08 ([1](../benchmarks/c1200/yolov13n_part1-c1200/performance.md) [2](../benchmarks/c1200/yolov13n_part2-c1200/performance.md)) |
| `yolov13s` | 2 | 119.523 / 8.37 ([1](../benchmarks/a1000/yolov13s_part1-a1000/performance.md) [2](../benchmarks/a1000/yolov13s_part2-a1000/performance.md)) | 63.029 / 15.87 ([1](../benchmarks/c1200/yolov13s_part1-c1200/performance.md) [2](../benchmarks/c1200/yolov13s_part2-c1200/performance.md)) |
| `yolov13x` | 3 | 486.565 / 2.06 ([1](../benchmarks/a1000/yolov13x_part1-a1000/performance.md) [2](../benchmarks/a1000/yolov13x_part2-a1000/performance.md) [3](../benchmarks/a1000/yolov13x_part3-a1000/performance.md)) | 263.715 / 3.79 ([1](../benchmarks/c1200/yolov13x_part1-c1200/performance.md) [2](../benchmarks/c1200/yolov13x_part2-c1200/performance.md) [3](../benchmarks/c1200/yolov13x_part3-c1200/performance.md)) |

### Reproduce on the board

Install g++ with C++17 support and the libbsnnrt and libbsrpc development files on the board. Start Bash at the repository root and select the target platform.

```bash
CHIP=c1200  # NX-5000-D016-M: c1200, NX-3000-D008-M: a1000
sh tools/bench/build.sh
for pkg in model/"$CHIP"/*/; do
    [ -f "$pkg/weights.bin" ] || continue
    printf "%s\n" "$pkg"
    sh tools/benchmark.sh "$pkg" || break
done
```

> The following demo measurements are separate references. Accuracy results are from earlier evaluations. This benchmark measured performance only. The original C++ demo includes input and output memory synchronization.

This document reports NX-5000-D016-M and NX-3000-D008-M on-board stitched pipeline benchmarks and 100-image held-out COCO `val2017` Float vs Quant ONNX accuracy across all 4 YOLOv13 models (10 sub-models).

## 1. Aura C1200 Stitched C++ Pipeline Benchmarks (`libbsnnrt`, `640×640`)

Measured on NX-5000-D016-M (`libbsnnrt.so.0.13.0`), 10 warmup + 50 timed iterations.

| Model | Parts | Sum `-p 1` (ms / FPS) | C++ NPU Mean (ms) | C++ NPU Med (ms) | C++ NPU FPS | CPU Stitch (ms) | C++ Infer Total (ms / FPS) | Prep / Post (ms) | C++ E2E (ms / FPS) | `bus.jpg` Objs |
|---|:---:|:---:|---:|---:|---:|---:|:---:|---:|:---:|:---:|
| `yolov13n` | 2 | 38.39 / 26.05 | **37.35** | 37.31 | **26.77** | 2.56 | 39.91 / 25.06 | 2.55 / 0.95 | **43.41 / 23.03** | 6 |
| `yolov13s` | 2 | 63.85 / 15.66 | **63.53** | 63.47 | **15.74** | 0.76 | 64.29 / 15.55 | 2.82 / 0.95 | **68.07 / 14.69** | 5 |
| `yolov13l` | 3 | 188.52 / 5.30 | **187.05** | 187.04 | **5.35** | 5.04 | 192.10 / 5.21 | 2.50 / 0.95 | **195.54 / 5.11** | 5 |
| `yolov13x` | 3 | 266.16 / 3.76 | **264.87** | 264.83 | **3.78** | 7.50 | 272.38 / 3.67 | 2.40 / 0.95 | **275.73 / 3.63** | 5 |

---

## 2. Kalos A1000 Stitched C++ Pipeline Benchmarks (`libbsnnrt`, `640×640`)

Measured on NX-3000-D008-M (`libbsnnrt.so.0.13.0`), 3 warmup + 10 timed iterations on `bus.jpg`. All 4 stitched models detect 5 objects (`1 bus + 4 persons`).

| Model | Parts | Sum `-p 1` (ms / FPS) | C++ NPU Mean (ms) | C++ NPU Med (ms) | C++ NPU FPS | CPU Stitch (ms) | C++ Infer Total (ms / FPS) | Prep / Post (ms) | C++ E2E (ms / FPS) | `bus.jpg` Objs |
|---|:---:|:---:|---:|---:|---:|---:|:---:|---:|:---:|:---:|
| `yolov13n` | 2 | 70.40 / 14.20 | **69.38** | 69.26 | **14.41** | 13.22 | 82.60 / 12.11 | 10.10 / 2.67 | **95.38 / 10.48** | 5 |
| `yolov13s` | 2 | 122.63 / 8.15 | **123.39** | 123.24 | **8.10** | 3.11 | 126.50 / 7.91 | 13.09 / 2.71 | **142.30 / 7.03** | 5 |
| `yolov13l` | 3 | 329.34 / 3.04 | **326.63** | 326.23 | **3.06** | 23.79 | 350.43 / 2.85 | 10.35 / 2.70 | **363.48 / 2.75** | 5 |
| `yolov13x` | 3 | 496.53 / 2.01 | **494.15** | 494.19 | **2.02** | 35.43 | 529.58 / 1.89 | 9.84 / 2.71 | **542.13 / 1.84** | 5 |

Python PyBSNN demo verified on NX-3000-D008-M: `pybsnn_demo.py` (`yolov13n`, 2-part stitched, `147.93 ms`, 5 objects detected).

---

## 3. Float vs Quant ONNX Accuracy (100 Held-Out COCO `val2017` Images)

Evaluated on the exact same 100 held-out COCO `val2017` images as `yolov8_official` and `yolov9_official` using Ultralytics `DetectionValidator` (`with_postprocess=False`, `640×640`). On NX-3000-D008-M, the mathematically bit-exact (`0.000e+00` diff) `part2` Pool+`DWConv5x5` & 4-col Split-Softmax rewrites yield even higher Stage 301 final-head cosine similarity (`0.9953–0.9984`) under identical calibration and quantization policies:

| Model | Full graph DAGs / deployment stages | NX-5000-D016-M / NX-3000-D008-M Stage 301 Cosine | Float mAP50-95 | Quant mAP50-95 | Δ mAP50-95 | Float mAP50 | Quant mAP50 | Δ mAP50 | Float P / R | Quant P / R |
|---|---|:---:|---:|---:|---:|---:|---:|---:|:---:|:---:|
| `yolov13n` | 322 / 2 | 0.99076 / **0.99529** | 0.5308 | 0.4361 | -0.0947 | 0.6991 | 0.5923 | -0.1068 | 0.6132 / 0.6374 | 0.6364 / 0.5024 |
| `yolov13s` | 322 / 2 | 0.99541 / **0.99808** | 0.5972 | 0.5528 | **-0.0444** | 0.7542 | 0.7106 | -0.0436 | 0.7371 / 0.6667 | 0.7321 / 0.6133 |
| `yolov13l` | 541 / 3 | 0.99603 / **0.99840** | 0.6581 | 0.6069 | -0.0512 | 0.8224 | 0.7846 | -0.0378 | 0.7937 / 0.7287 | 0.7271 / 0.6637 |
| `yolov13x` | 541+ / 3 | 0.99629 / **0.99759** | 0.6693 | 0.6188 | -0.0505 | 0.8300 | 0.8041 | **-0.0259** | 0.8042 / 0.7408 | 0.7990 / 0.6832 |

---

## 4. Bottleneck & Cross-Family Analysis

Evaluate real-time requirements using full task latency for a specific platform, variant and input size. In the earlier 640×640 C++ pipeline on this page, yolov13n reached an equivalent end-to-end rate of 23.03 FPS on NX-5000-D016-M and 10.48 FPS on NX-3000-D008-M.
