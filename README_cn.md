[English](./README.md) | 简体中文

# YOLOv13 (Official) 模型说明

适用平台为 **NX-3000-D008-M** 和 **NX-5000-D016-M**。

本目录提供 **YOLOv13 官方权重** 全系列 **4 个目标检测模型**（`yolov13n`, `yolov13s`, `yolov13l`, `yolov13x`，`640×640`）的完整多段拆分部署包、转换配置、Python / C++ 拼接推理管线与实测性能精度报告。

## 算法概述

- **任务**：目标检测（Detect）
- **论文**：*YOLOv13: Real-Time Object Detection with Hypergraph-Enhanced Adaptive Visual Perception*（https://arxiv.org/abs/2506.17733）
- **官方实现**：iMoonLab/yolov13 —— https://github.com/iMoonLab/yolov13
- **多段拆分部署**：完整 YOLOv13 图包含 `322–541+` 个 DAG（超过 `bsnn_tools 8.3.1` 256-DAG 上限）。我们将 `yolov13n/s` 无损拆分为 **2 段**（`138 + 183` DAG），`yolov13l/x` 无损拆分为 **3 段**（`189 + 184 + 169` DAG）。在 NX-3000-D008-M 上，`part2` 采用数学逐位等价（`max_abs_diff = 0.000e+00`）的 stride-2 Pool+`DWConv5x5` 规约与 4 列分片 `Softmax` 以适配 NX-3000-D008-M EDP/DSP SRAM 上限，`yolov13x_part1` 开启 `memory_auto_management: true`（显存从 `0.51 GB` 降至 `0.05 GB`）。

## NPU 推理基准

每个模型包使用随机输入，batch 为 1。首次预热后，在板端用单调时钟仅测量 `bsnn_run` 和 `bsnn_wait`，不计输入复制、显式内存同步及 CPU 前后处理。每轮执行 N 次并计算平均时延，取 3 轮平均时延的中位数。折算 FPS 为 1000 除以时延（毫秒）。多段模型按每个包独立测得的时延各计一次后求和，未计入段间处理和重复调用。此值不能代表完整任务吞吐量。

| 模型 | 包数 | NX-3000-D008-M (ms / FPS) | NX-5000-D016-M (ms / FPS) |
|---|---:|---:|---:|
| `yolov13l` | 3 | 321.189 / 3.11 ([1](benchmarks/a1000/yolov13l_part1-a1000/performance.md) [2](benchmarks/a1000/yolov13l_part2-a1000/performance.md) [3](benchmarks/a1000/yolov13l_part3-a1000/performance.md)) | 186.542 / 5.36 ([1](benchmarks/c1200/yolov13l_part1-c1200/performance.md) [2](benchmarks/c1200/yolov13l_part2-c1200/performance.md) [3](benchmarks/c1200/yolov13l_part3-c1200/performance.md)) |
| `yolov13n` | 2 | 67.484 / 14.82 ([1](benchmarks/a1000/yolov13n_part1-a1000/performance.md) [2](benchmarks/a1000/yolov13n_part2-a1000/performance.md)) | 36.923 / 27.08 ([1](benchmarks/c1200/yolov13n_part1-c1200/performance.md) [2](benchmarks/c1200/yolov13n_part2-c1200/performance.md)) |
| `yolov13s` | 2 | 119.523 / 8.37 ([1](benchmarks/a1000/yolov13s_part1-a1000/performance.md) [2](benchmarks/a1000/yolov13s_part2-a1000/performance.md)) | 63.029 / 15.87 ([1](benchmarks/c1200/yolov13s_part1-c1200/performance.md) [2](benchmarks/c1200/yolov13s_part2-c1200/performance.md)) |
| `yolov13x` | 3 | 486.565 / 2.06 ([1](benchmarks/a1000/yolov13x_part1-a1000/performance.md) [2](benchmarks/a1000/yolov13x_part2-a1000/performance.md) [3](benchmarks/a1000/yolov13x_part3-a1000/performance.md)) | 263.715 / 3.79 ([1](benchmarks/c1200/yolov13x_part1-c1200/performance.md) [2](benchmarks/c1200/yolov13x_part2-c1200/performance.md) [3](benchmarks/c1200/yolov13x_part3-c1200/performance.md)) |

数字链接为逐包报告。详见 [测试环境和复测命令](./evaluator/README_cn.md)。

以下运行示例和历史测量仅作单独参考。精度数据沿用此前的评测结果，本轮仅测试性能。原 C++ 示例计入输入与输出内存同步。

## 支持的模型 — Aura C1200（`640×640`）

| 模型 | 拆分段数 | 分段编译后的 DAG 数合计 | CPU 拼接 | C++ E2E FPS | Quant mAP50-95 (100图) |
| --- | :---: | :---: | ---: | ---: | ---: |
| `yolov13n` | 2 | 321 | 2.56 ms | 23.03 | 0.4361 |
| `yolov13s` | 2 | 321 | 0.76 ms | 14.69 | 0.5528 |
| `yolov13l` | 3 | 542 | 5.04 ms | 5.11 | 0.6069 |
| `yolov13x` | 3 | 542 | 7.50 ms | 3.63 | 0.6188 |

## 支持的模型 — Kalos A1000（`640×640`）

| 模型 | 拆分段数 | CPU 拼接 | C++ E2E FPS | Stage 301 Cosine | Quant mAP50-95 (100图) |
| --- | :---: | ---: | ---: | :---: | ---: |
| `yolov13n` | 2 | 13.22 ms | 10.48 | 0.99529 | 0.4361 |
| `yolov13s` | 2 | 3.11 ms | 7.03 | 0.99808 | 0.5528 |
| `yolov13l` | 3 | 23.79 ms | 2.75 | 0.99840 | 0.6069 |
| `yolov13x` | 3 | 35.43 ms | 1.84 | 0.99759 | 0.6188 |

> [!IMPORTANT]
> 评估实时性时应选定平台、模型规模和输入尺寸，以完整任务时延为准。以本页早期 640×640 C++ 流程为例，yolov13n 的端到端折算速率在 NX-5000-D016-M 为 23.03 FPS，在 NX-3000-D008-M 为 10.48 FPS。

## 目录结构

```text
.
├── conversion/                   # 10 份 NX-5000-D016-M + 10 份 NX-3000-D008-M 子模型 YAML 配置与代表性 ONNX 资产
├── evaluator/                    # NX-5000-D016-M 与 NX-3000-D008-M 子模型/拼接管线性能 + 100 张 COCO 精度报告
├── model/c1200/                  # 10 个预编译 NX-5000-D016-M 子模型五件套包
├── model/a1000/                  # 10 个预编译 NX-3000-D008-M 子模型五件套包
├── runtime/python/               # PyBSNN 多段拼接管线（bs_pipeline.py, pybsnn_demo.py）
├── runtime/cpp/                  # C++ 多段拼接推理源码、build.sh、run_demo.sh
├── runtime/prebuild/             # 交叉编译完成的可执行文件（yolov13_official-c1200、yolov13_official-a1000）
└── test_data/                    # 输入图 bus.jpg 与板端验证结果图
```

## 快速开始

将完整仓库复制到目标板并保留目录结构和执行权限。NX-3000-D008-M 使用 `a1000`，NX-5000-D016-M 使用 `c1200`。板端需安装 libbsnnrt 0.13.0。Python 示例还需要与系统镜像匹配的 PyBSNN、NumPy 和 OpenCV。以下命令在板端仓库根目录分别执行，任选所需示例。

### Python

```bash
(cd runtime/python && python3 pybsnn_demo.py)
```

### C++

使用随附的预编译程序即可跳过编译。启动脚本根据板卡选择模型。

```bash
(cd runtime/cpp && bash run_demo.sh)
```

### 可选的主机交叉编译

在目标板配套的 SDK 容器内，从仓库根目录选择对应平台的一条命令。

```bash
# NX-5000-D016-M
(cd runtime/cpp && source /opt/bstos/c1200-jammy-arm64-sdk/environment-setup-sdk && bash build.sh c1200)
# NX-3000-D008-M
(cd runtime/cpp && source /opt/bstos/a1000b-jammy-arm64-sdk/environment-setup-sdk && bash build.sh a1000)
```

将生成的 `runtime/prebuild/` 中对应平台的程序随仓库部署到板端，保留 `model/`、`test_data/` 和运行时依赖，再执行上面的 C++ 示例。

## 板端效果预览

![det](./test_data/bus_det.jpg)

## 评测说明

完整的 NX-5000-D016-M 与 NX-3000-D008-M 10 子模型性能、4 模型拼接耗时与浮点 vs 量化 COCO mAP 对比见 [`evaluator/README_cn.md`](./evaluator/README_cn.md)。
