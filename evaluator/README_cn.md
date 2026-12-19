[English](./README.md) | 简体中文

# YOLOv13 (Official) 性能与精度评测（C1200 & A1000）

## NPU 推理基准

2026-12-18 · libbsnnrt 0.13.0 · 固件 master-v8.0.0 · 自动选核。

| 板卡 | 系统 | 内核 | bstnpu 驱动 |
|---|---|---|---|
| NX-3000-D008-M | 2.1.0_20261117-001338_371859 | 5.10.59+2.0.0-rt52 | 0.1.5 |
| NX-5000-D016-M | V2.1.1_20261210-224245_391612 | 6.1.64-rt17 | 0.2.3 |

每个模型包使用随机输入，batch 为 1。首次预热后，在板端用单调时钟仅测量 `bsnn_run` 和 `bsnn_wait`，不计输入复制、显式内存同步及 CPU 前后处理。每轮执行 N 次并计算平均时延，取 3 轮平均时延的中位数。折算 FPS 为 1000 除以时延（毫秒）。多段模型按每个包独立测得的时延各计一次后求和，未计入段间处理和重复调用。此值不能代表完整任务吞吐量。

先独立探测两次调用的平均时延。低于 15 ms、15 至不足 80 ms、80 至不足 300 ms、300 ms 及以上分别使用 50、20、8、3 次。单包折算速率由工具使用未舍入时延计算。多包使用各段报告中的毫秒值相加。稳定性测试另行连续运行至少 5 秒，按执行状态统计调用次数。数字链接指向逐包报告。本次测试不验证精度。

| 模型 | 包数 | NX-3000-D008-M (ms / FPS) | NX-5000-D016-M (ms / FPS) |
|---|---:|---:|---:|
| `yolov13l` | 3 | 321.189 / 3.11 ([1](../benchmarks/a1000/yolov13l_part1-a1000/performance.md) [2](../benchmarks/a1000/yolov13l_part2-a1000/performance.md) [3](../benchmarks/a1000/yolov13l_part3-a1000/performance.md)) | 186.542 / 5.36 ([1](../benchmarks/c1200/yolov13l_part1-c1200/performance.md) [2](../benchmarks/c1200/yolov13l_part2-c1200/performance.md) [3](../benchmarks/c1200/yolov13l_part3-c1200/performance.md)) |
| `yolov13n` | 2 | 67.484 / 14.82 ([1](../benchmarks/a1000/yolov13n_part1-a1000/performance.md) [2](../benchmarks/a1000/yolov13n_part2-a1000/performance.md)) | 36.923 / 27.08 ([1](../benchmarks/c1200/yolov13n_part1-c1200/performance.md) [2](../benchmarks/c1200/yolov13n_part2-c1200/performance.md)) |
| `yolov13s` | 2 | 119.523 / 8.37 ([1](../benchmarks/a1000/yolov13s_part1-a1000/performance.md) [2](../benchmarks/a1000/yolov13s_part2-a1000/performance.md)) | 63.029 / 15.87 ([1](../benchmarks/c1200/yolov13s_part1-c1200/performance.md) [2](../benchmarks/c1200/yolov13s_part2-c1200/performance.md)) |
| `yolov13x` | 3 | 486.565 / 2.06 ([1](../benchmarks/a1000/yolov13x_part1-a1000/performance.md) [2](../benchmarks/a1000/yolov13x_part2-a1000/performance.md) [3](../benchmarks/a1000/yolov13x_part3-a1000/performance.md)) | 263.715 / 3.79 ([1](../benchmarks/c1200/yolov13x_part1-c1200/performance.md) [2](../benchmarks/c1200/yolov13x_part2-c1200/performance.md) [3](../benchmarks/c1200/yolov13x_part3-c1200/performance.md)) |

### 复测步骤

在目标板安装 g++（C++17）、libbsnnrt 和 libbsrpc 开发文件。从仓库根目录在 Bash 中执行，按板卡选择一个平台。

```bash
CHIP=c1200  # NX-5000-D016-M: c1200, NX-3000-D008-M: a1000
sh tools/bench/build.sh
for pkg in model/"$CHIP"/*/; do
    [ -f "$pkg/weights.bin" ] || continue
    printf "%s\n" "$pkg"
    sh tools/benchmark.sh "$pkg" || break
done
```

> 以下运行示例和历史测量仅作单独参考。精度数据沿用此前的评测结果，本轮仅测试性能。原 C++ 示例计入输入与输出内存同步。

本目录汇总 YOLOv13 全系列 4 个检测模型（10 个子模型）在 SesameX **NX-5000-D016-M** 与 **NX-3000-D008-M** 上的板端拼接吞吐与 100 张独立 COCO `val2017` 浮点 vs 量化 ONNX 精度指标。

## 1. Aura C1200 端到端多段拼接性能（C++ `libbsnnrt`，`640×640`）

测试条件：NX-5000-D016-M（`libbsnnrt.so.0.13.0`），预热 10 轮后 50 轮均值。

| 模型 | 段数 | `-p 1` 各段和 (ms / FPS) | C++ NPU Mean (ms) | C++ NPU Med (ms) | C++ NPU FPS | CPU 拼接 (ms) | C++ Infer 总计 (ms / FPS) | Prep / Post (ms) | C++ E2E (ms / FPS) | `bus.jpg` 检出 |
|---|:---:|:---:|---:|---:|---:|---:|:---:|---:|:---:|:---:|
| `yolov13n` | 2 | 38.39 / 26.05 | **37.35** | 37.31 | **26.77** | 2.56 | 39.91 / 25.06 | 2.55 / 0.95 | **43.41 / 23.03** | 6 |
| `yolov13s` | 2 | 63.85 / 15.66 | **63.53** | 63.47 | **15.74** | 0.76 | 64.29 / 15.55 | 2.82 / 0.95 | **68.07 / 14.69** | 5 |
| `yolov13l` | 3 | 188.52 / 5.30 | **187.05** | 187.04 | **5.35** | 5.04 | 192.10 / 5.21 | 2.50 / 0.95 | **195.54 / 5.11** | 5 |
| `yolov13x` | 3 | 266.16 / 3.76 | **264.87** | 264.83 | **3.78** | 7.50 | 272.38 / 3.67 | 2.40 / 0.95 | **275.73 / 3.63** | 5 |

---

## 2. Kalos A1000 端到端多段拼接性能（C++ `libbsnnrt`，`640×640`）

测试条件：NX-3000-D008-M（`libbsnnrt.so.0.13.0`），`bus.jpg` 预热 3 轮后 10 轮均值。全部 4 个拼接模型均正确检出 5 个目标（`1 bus + 4 persons`）。

| 模型 | 段数 | `-p 1` 各段和 (ms / FPS) | C++ NPU Mean (ms) | C++ NPU Med (ms) | C++ NPU FPS | CPU 拼接 (ms) | C++ Infer 总计 (ms / FPS) | Prep / Post (ms) | C++ E2E (ms / FPS) | `bus.jpg` 检出 |
|---|:---:|:---:|---:|---:|---:|---:|:---:|---:|:---:|:---:|
| `yolov13n` | 2 | 70.40 / 14.20 | **69.38** | 69.26 | **14.41** | 13.22 | 82.60 / 12.11 | 10.10 / 2.67 | **95.38 / 10.48** | 5 |
| `yolov13s` | 2 | 122.63 / 8.15 | **123.39** | 123.24 | **8.10** | 3.11 | 126.50 / 7.91 | 13.09 / 2.71 | **142.30 / 7.03** | 5 |
| `yolov13l` | 3 | 329.34 / 3.04 | **326.63** | 326.23 | **3.06** | 23.79 | 350.43 / 2.85 | 10.35 / 2.70 | **363.48 / 2.75** | 5 |
| `yolov13x` | 3 | 496.53 / 2.01 | **494.15** | 494.19 | **2.02** | 35.43 | 529.58 / 1.89 | 9.84 / 2.71 | **542.13 / 1.84** | 5 |

Python PyBSNN 板端验证（NX-3000-D008-M）：`pybsnn_demo.py`（`yolov13n` 2 段拼接，`147.93 ms`，检出 5 个目标）。

---

## 3. 浮点 vs 量化 ONNX 精度评测（100 张独立 COCO `val2017`）

采用与 `yolov8_official` / `yolov9_official` 完全相同的 100 张独立 COCO `val2017` 图像及 Ultralytics `DetectionValidator`（`with_postprocess=False`，`640×640`）。NX-3000-D008-M 的 `part2` 数学逐位等价（`0.000e+00` 差值）Pool+`DWConv5x5` 与 4 列分片 `Softmax` 改写在相同校准集与量化策略下取得更高的 Stage 301 检测头余弦相似度（`0.9953–0.9984`）：

| 模型 | 整图 DAG 数 / 部署段数 | NX-5000-D016-M / NX-3000-D008-M Stage 301 Cosine | Float mAP50-95 | Quant mAP50-95 | Δ mAP50-95 | Float mAP50 | Quant mAP50 | Δ mAP50 | Float P / R | Quant P / R |
|---|---|:---:|---:|---:|---:|---:|---:|---:|:---:|:---:|
| `yolov13n` | 322 / 2 | 0.99076 / **0.99529** | 0.5308 | 0.4361 | -0.0947 | 0.6991 | 0.5923 | -0.1068 | 0.6132 / 0.6374 | 0.6364 / 0.5024 |
| `yolov13s` | 322 / 2 | 0.99541 / **0.99808** | 0.5972 | 0.5528 | **-0.0444** | 0.7542 | 0.7106 | -0.0436 | 0.7371 / 0.6667 | 0.7321 / 0.6133 |
| `yolov13l` | 541 / 3 | 0.99603 / **0.99840** | 0.6581 | 0.6069 | -0.0512 | 0.8224 | 0.7846 | -0.0378 | 0.7937 / 0.7287 | 0.7271 / 0.6637 |
| `yolov13x` | 541+ / 3 | 0.99629 / **0.99759** | 0.6693 | 0.6188 | -0.0505 | 0.8300 | 0.8041 | **-0.0259** | 0.8042 / 0.7408 | 0.7990 / 0.6832 |

---

## 4. 架构瓶颈与跨系列对比

评估实时性时应选定平台、模型规模和输入尺寸，以完整任务时延为准。以本页早期 640×640 C++ 流程为例，yolov13n 的端到端折算速率在 NX-5000-D016-M 为 23.03 FPS，在 NX-3000-D008-M 为 10.48 FPS。
