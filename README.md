English | [简体中文](./README_cn.md)

# YOLOv13 (Official)

Supported platforms: **NX-3000-D008-M** and **NX-5000-D016-M**.

This directory provides multi-part compiled packages, conversion configs, Python/C++ stitched pipelines, and benchmark/accuracy reports for all **4 Official YOLOv13 detection models** (`yolov13n`, `yolov13s`, `yolov13l`, `yolov13x`, `640×640`).

## Overview

- **Task**: Object Detection
- **Paper**: *YOLOv13: Real-Time Object Detection with Hypergraph-Enhanced Adaptive Visual Perception* (https://arxiv.org/abs/2506.17733)
- **Official Implementation**: iMoonLab/yolov13 — https://github.com/iMoonLab/yolov13
- **Multi-Part Splitting**: Full YOLOv13 graphs have `322–541+` DAGs (exceeding `bsnn_tools 8.3.1`'s 256-DAG limit). `yolov13n/s` are split bit-exact into **2 parts** (`138 + 183` DAGs) and `yolov13l/x` into **3 parts** (`189 + 184 + 169` DAGs). On NX-3000-D008-M, `part2` uses mathematically bit-exact (`0.000e+00` diff) stride-2 Pool+`DWConv5x5` reductions and 4-column split `Softmax` to stay within NX-3000-D008-M EDP/DSP SRAM limits, and `yolov13x_part1` enables `memory_auto_management: true` (`0.51 GB -> 0.05 GB`).

## NPU inference benchmark

Each package runs with random inputs and batch size 1. After one warm-up, a monotonic clock on the board measures only `bsnn_run` and `bsnn_wait`. Input copies, explicit memory synchronization and CPU pre- and post-processing are excluded. Each of three rounds averages N calls. The reported latency is the median of the three round means. Equivalent FPS is 1000 divided by latency in milliseconds. For split models, each package contributes its independently measured latency once. This sum excludes inter-stage processing and repeated calls. It does not measure full task throughput.

| Model | Packages | NX-3000-D008-M (ms / FPS) | NX-5000-D016-M (ms / FPS) |
|---|---:|---:|---:|
| `yolov13l` | 3 | 321.189 / 3.11 ([1](benchmarks/a1000/yolov13l_part1-a1000/performance.md) [2](benchmarks/a1000/yolov13l_part2-a1000/performance.md) [3](benchmarks/a1000/yolov13l_part3-a1000/performance.md)) | 186.542 / 5.36 ([1](benchmarks/c1200/yolov13l_part1-c1200/performance.md) [2](benchmarks/c1200/yolov13l_part2-c1200/performance.md) [3](benchmarks/c1200/yolov13l_part3-c1200/performance.md)) |
| `yolov13n` | 2 | 67.484 / 14.82 ([1](benchmarks/a1000/yolov13n_part1-a1000/performance.md) [2](benchmarks/a1000/yolov13n_part2-a1000/performance.md)) | 36.923 / 27.08 ([1](benchmarks/c1200/yolov13n_part1-c1200/performance.md) [2](benchmarks/c1200/yolov13n_part2-c1200/performance.md)) |
| `yolov13s` | 2 | 119.523 / 8.37 ([1](benchmarks/a1000/yolov13s_part1-a1000/performance.md) [2](benchmarks/a1000/yolov13s_part2-a1000/performance.md)) | 63.029 / 15.87 ([1](benchmarks/c1200/yolov13s_part1-c1200/performance.md) [2](benchmarks/c1200/yolov13s_part2-c1200/performance.md)) |
| `yolov13x` | 3 | 486.565 / 2.06 ([1](benchmarks/a1000/yolov13x_part1-a1000/performance.md) [2](benchmarks/a1000/yolov13x_part2-a1000/performance.md) [3](benchmarks/a1000/yolov13x_part3-a1000/performance.md)) | 263.715 / 3.79 ([1](benchmarks/c1200/yolov13x_part1-c1200/performance.md) [2](benchmarks/c1200/yolov13x_part2-c1200/performance.md) [3](benchmarks/c1200/yolov13x_part3-c1200/performance.md)) |

Numbered links lead to individual reports. See [test conditions and reproduction commands](./evaluator/README.md).

The following demo measurements are separate references. Accuracy results are from earlier evaluations. This benchmark measured performance only. The original C++ demo includes input and output memory synchronization.

## Supported Models — Aura C1200 (`640×640`)

| Model | Parts | Sum of compiled part DAG counts | CPU Stitch | C++ E2E FPS | Quant mAP50-95 (100 imgs) |
| --- | :---: | :---: | ---: | ---: | ---: |
| `yolov13n` | 2 | 321 | 2.56 ms | 23.03 | 0.4361 |
| `yolov13s` | 2 | 321 | 0.76 ms | 14.69 | 0.5528 |
| `yolov13l` | 3 | 542 | 5.04 ms | 5.11 | 0.6069 |
| `yolov13x` | 3 | 542 | 7.50 ms | 3.63 | 0.6188 |

## Supported Models — Kalos A1000 (`640×640`)

| Model | Parts | CPU Stitch | C++ E2E FPS | Stage 301 Cosine | Quant mAP50-95 (100 imgs) |
| --- | :---: | ---: | ---: | :---: | ---: |
| `yolov13n` | 2 | 13.22 ms | 10.48 | 0.99529 | 0.4361 |
| `yolov13s` | 2 | 3.11 ms | 7.03 | 0.99808 | 0.5528 |
| `yolov13l` | 3 | 23.79 ms | 2.75 | 0.99840 | 0.6069 |
| `yolov13x` | 3 | 35.43 ms | 1.84 | 0.99759 | 0.6188 |

> [!IMPORTANT]
> Evaluate real-time requirements using full task latency for a specific platform, variant and input size. In the earlier 640×640 C++ pipeline on this page, yolov13n reached an equivalent end-to-end rate of 23.03 FPS on NX-5000-D016-M and 10.48 FPS on NX-3000-D008-M.

## Directory Structure

```text
.
├── conversion/                   # 10 NX-5000-D016-M + 10 NX-3000-D008-M sub-model YAMLs and representative ONNX assets
├── evaluator/                    # NX-5000-D016-M & NX-3000-D008-M sub-model/stitched benchmarks and 100-image COCO accuracy
├── model/c1200/                  # 10 precompiled NX-5000-D016-M 5-file sub-model packages
├── model/a1000/                  # 10 precompiled NX-3000-D008-M 5-file sub-model packages
├── runtime/python/               # PyBSNN stitched pipeline (bs_pipeline.py, pybsnn_demo.py)
├── runtime/cpp/                  # C++ stitched runtime source, build.sh, run_demo.sh
├── runtime/prebuild/             # Cross-compiled binaries (yolov13_official-c1200, yolov13_official-a1000)
└── test_data/                    # Sample input bus.jpg and verified board output
```

## Quick start

Copy the repository to the target board with its directory structure and executable permissions intact. Use `a1000` for NX-3000-D008-M and `c1200` for NX-5000-D016-M. The board needs libbsnnrt 0.13.0. The Python examples also require PyBSNN for the installed image, NumPy and OpenCV. Run each example separately from the repository root on the board.

### Python

```bash
(cd runtime/python && python3 pybsnn_demo.py)
```

### C++

Skip compilation when using the supplied binaries. The launcher selects the package for the detected board.

```bash
(cd runtime/cpp && bash run_demo.sh)
```

### Optional host cross-compilation

From the repository root in the SDK container supplied for the target board, choose one command for that platform.

```bash
# NX-5000-D016-M
(cd runtime/cpp && source /opt/bstos/c1200-jammy-arm64-sdk/environment-setup-sdk && bash build.sh c1200)
# NX-3000-D008-M
(cd runtime/cpp && source /opt/bstos/a1000b-jammy-arm64-sdk/environment-setup-sdk && bash build.sh a1000)
```

Deploy the resulting binary from `runtime/prebuild/` with the repository, including `model/`, `test_data/` and runtime dependencies. Run the C++ example above on the board.

## On-Board Visual Result

![det](./test_data/bus_det.jpg)

## Evaluation

Full NX-5000-D016-M & NX-3000-D008-M per-sub-model throughput, 4-model stitched latency, and Float vs Quant COCO mAP metrics are in [`evaluator/README.md`](./evaluator/README.md).
