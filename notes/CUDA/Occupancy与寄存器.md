# Occupancy 与寄存器预算

一个 SM 同时能容纳多少个 warp，取决于最先用完的那种资源。计算理论上限后，再结合就绪 warp 数和耗时判断是否值得继续提高驻留数。

## 从每个 block 算到每个 SM

- 一个 block 整体驻留在一个 SM，线程按 Warp 划分。每 block 占 `⌈线程数 / Warp 大小⌉` 个 Warp 名额。33 个线程需要 2 个 Warp 名额。
- 寄存器按每线程需求估算，硬件按分配粒度为 block 留出空间。共享内存按 block 分配，需考虑静态、动态及可用容量。单个 block 还受设备和 kernel 的启动上限限制。
- 每 SM 的驻留 block 数取各项上限的最小值，常见限制包括寄存器总量、共享内存、Warp 名额和 block 名额。某些 kernel 还受同步屏障资源限制。
- 理论 Occupancy 等于 `可驻留 block 数 × 每 block Warp 数 ÷ 每 SM 最大 Warp 数`。例如 Ada 8.9 的上限为 24 block、48 Warp。一个 block 只有 1 个 Warp 时，即使其他预算充足，也至多驻留 24 个 Warp，理论上限为 50%。 [CUDA 硬件多线程](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading) · [Ada 调优指南](https://docs.nvidia.com/cuda/ada-tuning-guide/#occupancy)

### 寄存器分配粒度

按架构查粒度。CUDA 13.5 的 `cuda_occupancy.h` 对 Blackwell 对应的 Compute Capability 主版本 10、11、12，按每 Warp 将 `每线程寄存器数 × 32` 向上取整到 256 个 32 位寄存器的倍数。每线程用 37 到 40 个时，每 Warp 都预留 1280 个。用 41 个时升至 1536 个。Volta 7.0 也使用每 Warp 256 个的粒度，早期 1.2 和 1.3 则按每 block 512 个的粒度。Blackwell 常见型号包括 B200 和 GB200（10.0）、B300 和 GB300（10.3）、GeForce RTX 50（12.0）和 GB10（12.1）。 [CUDA Runtime 归档](https://developer.download.nvidia.com/compute/cuda/redist/cuda_cudart/windows-x86_64/) · [型号对照表](https://developer.nvidia.com/cuda/gpus) · [早期架构指南](https://www.nvidia.com/content/cudazone/cudabrowser/downloads/papers/nvidia_opencl_bestpracticesguide.pdf#page=36)

## 两个启动配置 API 分别回答什么

| 函数签名 | 作用 | 所需头文件 |
| --- | --- | --- |
| `cudaError_t cudaOccupancyMaxActiveBlocksPerMultiprocessor(int* numBlocks, const void* func, int blockSize, size_t dynamicSMemSize)` | 给定 kernel、block 线程数和每 block 动态共享内存，输出每 SM 最大驻留 block 数。 | `<cuda_runtime.h>` |
| `template<class T> cudaError_t cudaOccupancyMaxPotentialBlockSize(int* minGridSize, int* blockSize, T func, size_t dynamicSMemSize = 0, int blockSizeLimit = 0)` | 搜索能达到最高理论 Occupancy 的 block 线程数，并输出全卡达到该水平所需的最少 block 数。 | `<cuda_runtime.h>` |

`minGridSize` 来自硬件驻留能力。每个线程处理一个元素时，实际启动使用 `(N + blockSize - 1) / blockSize` 覆盖数据。若每 block 256 线程、每 SM 能驻留 6 个 block、全卡有 80 个 SM，则 `minGridSize` 为 480。处理 100 万元素需要 3907 个 block。 [CUDA Occupancy API](https://docs.nvidia.com/cuda/cuda-runtime-api/cuda_runtime_api/group__CUDART__OCCUPANCY.html) · [CUDA C++ Runtime API](https://docs.nvidia.com/cuda/cuda-runtime-api/cuda_runtime_api/group__CUDART__HIGHLEVEL.html)

## 限制每线程寄存器

```bash
nvcc -arch=native --maxrregcount=64 -Xptxas=-v -c kernel.cu -o kernel.o
```

格式是 `nvcc --maxrregcount=N [选项] 源文件 -o 输出文件`。

`--maxrregcount` 在该次编译中直接设置每线程寄存器上限。低于 ABI 所需下限会自动抬高。对单个 kernel，`__launch_bounds__(256, 4)` 指定启动时每 block 最多 256 个线程，并让编译器按每 SM 容纳 4 个 block 的目标推导寄存器预算。共享内存等仍可限制实际驻留。若要在源码里直接指定一个 kernel 的寄存器上限，可用 `__maxnreg__(64)`，同一个 kernel 在它与 `__launch_bounds__` 中选一种。 [Launch Bounds](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cpp-language-extensions.html#launch-bounds)

**spill 原理**。寄存器预算不足时，编译器可能把后续仍要用的值写入线程私有的局部内存，需要时再读回。局部变量描述源码作用域，局部内存描述存储位置，物理上由设备显存支持。降低寄存器上限可能增加驻留，也可能增加访存或指令数。CUDA 13.0 起，可显式启用 `enable_smem_spilling`，优先使用共享内存，空间不足再回落到局部内存。 [CUDA 局部内存](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory) · [NVIDIA 共享内存 spill](https://developer.nvidia.com/blog/how-to-improve-cuda-kernel-performance-with-shared-memory-register-spilling/)

### 历史实验：限制寄存器后的编译报告

CUDA 13.5.37 的 `ptxas` 针对 `sm_120` 编译同一份寄存器压力较高的 PTX 探针，比较各配置的编译报告。

| 配置 | 观察结果 |
| --- | --- |
| 默认配置 | 每线程 96 个寄存器，无 spill。 |
| 单独设上限 32 | 每线程 32 个寄存器，出现 spill。 |
| 上限 32，同时设置等价于 `__launch_bounds__(256, 4)` 的 PTX 指令 | `ptxas` 采用推导出的每线程 64 个寄存器。 |

本例测量寄存器分配与 spill，运行耗时需要另行计时。

## 提高 Occupancy 什么时候有效

驻留 Warp 可能在等数据，也可能在等上一条算术指令的结果。增加驻留 Warp 可在就绪 Warp 不足时填补发射空闲。相关计算流水线接近饱和时，继续增加驻留数带来的收益有限。一个线程使用多个独立累加器能提供指令级并行（ILP）。

CUTLASS GEMM 用寄存器保存累加器，用共享内存复用分块，还让下一块的数据加载与当前计算重叠。FlashAttention 用片上分块减少 HBM 读写，FlashAttention-2 又通过拆分工作提高并行度。判断配置是否合适时结合就绪 Warp、相关流水线利用率和 kernel 耗时。 [Nsight Compute 调度说明](https://docs.nvidia.com/nsight-compute/ProfilingGuide/) · [CUTLASS GEMM](https://docs.nvidia.com/cutlass/latest/media/docs/cpp/efficient_gemm.html#pipelining) · [FlashAttention](https://arxiv.org/abs/2205.14135) · [FlashAttention-2](https://arxiv.org/abs/2307.08691)

实测报告的读取方法见[性能分析与计时](性能分析与计时.md)。
