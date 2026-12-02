# Ollama 与 CUDA 学习笔记

这轮从本地模型推理工具讲到 CUDA 驻留资源、寄存器和编译，再用 Nsight Compute 检查实际 kernel。命令按 Ubuntu 环境编写。

## 本地模型推理工具

### Ollama 与 llama.cpp 的分工

- **llama.cpp** 负责加载 GGUF 权重、在 CPU 或 GPU 上执行模型计算并生成 token。它也提供 `llama-server`、Web 界面、OpenAI 兼容接口，以及从 Hugging Face 下载和按需加载多模型的能力。 [llama.cpp 服务器文档](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)
- **Ollama** 把模型库、`名称:标签`、下载缓存、`Modelfile` 和 API 整合起来。它按请求加载模型，可用 `keep_alive` 控制空闲驻留时长，显存紧张时可卸载空闲模型或给请求排队。`Modelfile` 可基于同一份权重保存不同的提示词、聊天模板和生成参数。 [Modelfile](https://docs.ollama.com/modelfile) · [调度 FAQ](https://docs.ollama.com/faq)
- Ollama 早期依赖 llama.cpp。核对的 Ollama `v0.40.19` 中，GGUF 路径启动 `llama-server` 子进程，部分 Apple Silicon 模型可以经由 MLX 路径运行。Ollama 提供自己的 `/api/chat` 和 OpenAI 兼容接口。 [GGUF 后端源码](https://github.com/ollama/ollama/blob/v0.40.19/llm/server.go) · [MLX 说明](https://ollama.com/blog/mlx) · [Ollama API](https://docs.ollama.com/api/introduction)

#### 从 Hugging Face 运行同一款 GGUF（`llama cli`、`ollama run`）

格式是 `llama cli -hf 仓库:量化标签` 或 `ollama run hf.co/仓库:量化标签`。

```bash
llama cli -hf Qwen/Qwen3-0.6B-GGUF:Q8_0
ollama run hf.co/Qwen/Qwen3-0.6B-GGUF:Q8_0
```

`-hf` 和 `hf.co/` 分别为两套工具指定 Hugging Face 来源。`Q8_0` 选择量化版本。 [Qwen 模型卡](https://huggingface.co/Qwen/Qwen3-0.6B-GGUF)

## CUDA 驻留资源与编译

### 查询 SM 与驻留上限

`cudaDeviceProp` 中的 `multiProcessorCount` 是设备的 SM 数，`warpSize` 是每 Warp 线程数。每 SM 最大驻留 Warp 数可用 `maxThreadsPerMultiProcessor / warpSize` 算。`regsPerMultiprocessor` 以 32 位寄存器的个数计，`sharedMemPerMultiprocessor` 以字节计。比如 65,536 个 32 位寄存器相当于 256 KiB。 [CUDA 设备属性](https://docs.nvidia.com/cuda/cuda-runtime-api/structcudaDeviceProp.html)

#### 查询 GPU 型号和 Compute Capability（`nvidia-smi`）

格式是 `nvidia-smi --query-gpu=字段列表 --format=输出格式`。

```bash
nvidia-smi --query-gpu=name,compute_cap --format=csv
```

`--query-gpu` 选择型号和 Compute Capability 字段，`--format=csv` 输出 CSV。按 Compute Capability 查 NVIDIA 规格表的 **Maximum number of resident warps per SM**。本机的 SM 个数可直接读取 `cudaDeviceProp::multiProcessorCount`。 [CUDA GPU 规格表](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html)

### SM 上的 Occupancy

- 一个 block 整体驻留在一个 SM，线程按 Warp 划分。每 block 占 `⌈线程数 / Warp 大小⌉` 个 Warp 名额。33 个线程需要 2 个 Warp 名额。
- 寄存器按每线程需求估算，硬件按分配粒度为 block 留出空间。共享内存按 block 分配，需考虑静态、动态及可用容量。单个 block 还受设备和 kernel 的启动上限限制。
- 每 SM 的驻留 block 数取各项上限的最小值，常见限制包括寄存器总量、共享内存、Warp 名额和 block 名额。某些 kernel 还受同步屏障资源限制。
- 理论 Occupancy 等于 `可驻留 block 数 × 每 block Warp 数 ÷ 每 SM 最大 Warp 数`。例如 Ada 8.9 的上限为 24 block、48 Warp。一个 block 只有 1 个 Warp 时，即使其他预算充足，也至多驻留 24 个 Warp，理论上限为 50%。 [CUDA 硬件多线程](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading) · [Ada 调优指南](https://docs.nvidia.com/cuda/ada-tuning-guide/#occupancy)

#### 寄存器分配粒度

按架构查粒度。CUDA 13.5 的 `cuda_occupancy.h` 对 Blackwell 对应的 Compute Capability 主版本 10、11、12，按每 Warp 将 `每线程寄存器数 × 32` 向上取整到 256 个 32 位寄存器的倍数。每线程用 37 到 40 个时，每 Warp 都预留 1280 个。用 41 个时升至 1536 个。Volta 7.0 也使用每 Warp 256 个的粒度，早期 1.2 和 1.3 则按每 block 512 个的粒度。Blackwell 常见型号包括 B200 和 GB200（10.0）、B300 和 GB300（10.3）、GeForce RTX 50（12.0）和 GB10（12.1）。 [CUDA Runtime 归档](https://developer.download.nvidia.com/compute/cuda/redist/cuda_cudart/windows-x86_64/) · [型号对照表](https://developer.nvidia.com/cuda/gpus) · [早期架构指南](https://www.nvidia.com/content/cudazone/cudabrowser/downloads/papers/nvidia_opencl_bestpracticesguide.pdf#page=36)

#### 查询和选择启动配置的函数

| 函数签名 | 作用 | 所需头文件 |
|---|---|---|
| `cudaError_t cudaGetDeviceProperties(cudaDeviceProp* prop, int device)` | 查询指定 CUDA 设备的属性。 | `<cuda_runtime.h>` |
| `cudaError_t cudaOccupancyMaxActiveBlocksPerMultiprocessor(int* numBlocks, const void* func, int blockSize, size_t dynamicSMemSize)` | 给定 kernel、block 线程数和每 block 动态共享内存，输出每 SM 最大驻留 block 数。 | `<cuda_runtime.h>` |
| `template<class T> cudaError_t cudaOccupancyMaxPotentialBlockSize(int* minGridSize, int* blockSize, T func, size_t dynamicSMemSize = 0, int blockSizeLimit = 0)` | 搜索能达到最高理论 Occupancy 的 block 线程数，并输出全卡达到该水平所需的最少 block 数。 | `<cuda_runtime.h>` |

`minGridSize` 来自硬件驻留能力。每个线程处理一个元素时，实际启动使用 `(N + blockSize - 1) / blockSize` 覆盖数据。若每 block 256 线程、每 SM 能驻留 6 个 block、全卡有 80 个 SM，则 `minGridSize` 为 480。处理 100 万元素需要 3907 个 block。 [CUDA Occupancy API](https://docs.nvidia.com/cuda/cuda-runtime-api/cuda_runtime_api/group__CUDART__OCCUPANCY.html) · [CUDA C++ Runtime API](https://docs.nvidia.com/cuda/cuda-runtime-api/cuda_runtime_api/group__CUDART__HIGHLEVEL.html)

#### 什么时候低 Occupancy 可以接受

驻留 Warp 可能在等数据，也可能在等上一条算术指令的结果。增加驻留 Warp 可在就绪 Warp 不足时填补发射空闲。相关计算流水线接近饱和时，继续增加驻留数带来的收益有限。一个线程使用多个独立累加器能提供指令级并行（ILP）。

CUTLASS GEMM 用寄存器保存累加器，用共享内存复用分块，还让下一块的数据加载与当前计算重叠。FlashAttention 用片上分块减少 HBM 读写，FlashAttention-2 又通过拆分工作提高并行度。判断配置是否合适时结合就绪 Warp、相关流水线利用率和 kernel 耗时。 [Nsight Compute 调度说明](https://docs.nvidia.com/nsight-compute/ProfilingGuide/) · [CUTLASS GEMM](https://docs.nvidia.com/cutlass/latest/media/docs/cpp/efficient_gemm.html#pipelining) · [FlashAttention](https://arxiv.org/abs/2205.14135) · [FlashAttention-2](https://arxiv.org/abs/2307.08691)

### nvcc 选项与寄存器上限

`nvcc` 同时驱动 CPU 端和 GPU 端编译。单横线是短名，双横线是长名，短名可以由多个字母组成。比如 `-arch` 与 `--gpu-architecture`、`-Xptxas` 与 `--ptxas-options`。 `-maxrregcount` 和 `--maxrregcount` 都有两个连续的 `r`，结尾是 `count`。 [NVCC 选项参考](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html)

#### 编译程序、选架构和看诊断（`nvcc`）

格式是 `nvcc [选项] 源文件 -o 输出文件`。

```bash
nvcc -std=c++17 -arch=native -lineinfo -Xptxas=-v main.cu -o app
nvcc -arch=compute_120 -ptx main.cu -o main.ptx
```

| 用途 | 常用参数 |
|---|---|
| 输出 | `-o` 命名输出，`-c` 生成目标文件，`-dc` 生成含可重定位设备代码的目标文件，`-ptx` 输出 PTX，`-cubin` 输出 GPU 二进制。 |
| 架构 | `-arch=native` 检测本机可见 GPU，`-arch=sm_120` 可指定 RTX 50 的 GPU 架构。重复 `-gencode arch=compute_120,code=sm_120` 形式的不同目标可生成多架构代码。 |
| 编译设置 | `-std=c++17` 选语言标准，`-I` 添加头文件目录，`-L` 添加库搜索目录，`-l` 指定库，`-D` 定义宏，`-Xcompiler` 给主机编译器传选项。 |
| 调试和分析 | `-g` 保留 CPU 调试信息，`-G` 生成 GPU 调试信息且默认禁用设备优化，`-lineinfo` 保留设备源码行号以便性能分析。 |
| 优化和诊断 | `-O3` 设置主机端优化级别，设备端默认优化。`-v` 输出并执行编译子命令，`--dryrun` 仅列出子命令，`--help` 查看支持的选项。 |

PTX 是 Parallel Thread Execution 中间指令，`ptxas` 把它汇编为 GPU 机器码并分配寄存器。`-Xptxas=-v` 把 `-v` 传给 `ptxas`，报告每 kernel 的 `Used ... registers` 和 spill。 [NVCC 编译指南](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/nvcc.html)

#### 限制每线程寄存器（`nvcc --maxrregcount`）

格式是 `nvcc --maxrregcount=N [选项] 源文件 -o 输出文件`。

```bash
nvcc -arch=native --maxrregcount=64 -Xptxas=-v -c kernel.cu -o kernel.o
```

`--maxrregcount` 在该次编译中直接设置每线程寄存器上限。低于 ABI 所需下限会自动抬高。对单个 kernel，`__launch_bounds__(256, 4)` 指定启动时每 block 最多 256 个线程，并让编译器按每 SM 容纳 4 个 block 的目标推导寄存器预算。共享内存等仍可限制实际驻留。若要在源码里直接指定一个 kernel 的寄存器上限，可用 `__maxnreg__(64)`，同一个 kernel 在它与 `__launch_bounds__` 中选一种。 [Launch Bounds](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cpp-language-extensions.html#launch-bounds)

**实测编译结果**。用 CUDA 13.5.37 的 `ptxas` 为 `sm_120` 编译寄存器压力较大的 PTX 探针。默认用 96 个寄存器/线程且无 spill，单独设上限为 32 后用 32 个且出现 spill。同设 32 和等价于 `__launch_bounds__(256, 4)` 的 PTX 指令时，`ptxas` 报告使用该 kernel 推导的 64。这个实验观察的是编译报告。

**spill 原理**。寄存器预算不足时，编译器可能把后续仍要用的值写入线程私有的局部内存，需要时再读回。局部变量描述源码作用域，局部内存描述存储位置，物理上由设备显存支持。降低寄存器上限可能增加驻留，也可能增加访存或指令数。CUDA 13.0 起，可显式启用 `enable_smem_spilling`，优先使用共享内存，空间不足再回落到局部内存。 [CUDA 局部内存](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory) · [NVIDIA 共享内存 spill](https://developer.nvidia.com/blog/how-to-improve-cuda-kernel-performance-with-shared-memory-register-spilling/)

## Nsight Compute 分析与 CUDA 排错

### 用 Nsight Compute 看 Occupancy

#### 采集特定 kernel（`ncu`）

格式是 `ncu [采集选项] 可执行文件 [程序参数]`。用 `ncu --version` 查看工具版本，用 `ncu --list-sections` 查看可采集的报告分组。

```bash
ncu --kernel-name-base function --kernel-name my_kernel \
    --launch-count 1 \
    --section LaunchStats --section Occupancy --section SchedulerStats \
    --export occupancy ./temp
```

- `--kernel-name-base function --kernel-name my_kernel` 按函数名筛选。
- `--launch-count 1` 采集至多一次匹配的 kernel 启动。本例只启动一次。
- `--section` 选择报告分组。LaunchStats 查启动配置及资源用量，Occupancy 查理论和实际驻留，SchedulerStats 查就绪 Warp 和指令发射。
- `--export occupancy` 生成 `occupancy.ncu-rep`。 [Nsight Compute CLI](https://docs.nvidia.com/nsight-compute/NsightComputeCli/)

#### 读取报告（`ncu --import`、`ncu-ui`）

格式是 `ncu --import 报告路径 --page details` 或 `ncu-ui 报告路径`。

```bash
ncu --import occupancy.ncu-rep --page details
ncu-ui occupancy.ncu-rep
```

`--page details` 在终端显示详细报告。图形界面选中一次 kernel 启动后打开 **Details → Occupancy**，也可以用栏标题上的计算器按钮模拟改动。 [Nsight Compute 报告与计算器](https://docs.nvidia.com/nsight-compute/NsightCompute/#occupancy-calculator)

#### 读指标和限制来源

| 报告字段 | 含义 |
|---|---|
| Theoretical Occupancy | 由启动配置和硬件资源计算出的驻留 Warp 比例上限，指标为 `sm__maximum_warps_per_active_cycle_pct`。 |
| Achieved Occupancy | 运行期间测到的平均驻留 Warp 比例，指标为 `sm__warps_active.avg.pct_of_peak_sustained_active`。 |
| Block Limit Registers / Shared Mem | 分别按寄存器和共享内存预算，可驻留的 block 数。 |
| Block Limit Warps / SM | 分别按 Warp 名额和 SM 的 block 名额，可驻留的 block 数。 |

各项 Block Limit 以 block 为单位。最小的上限决定可驻留 block 数。每 block 256 线程时占 8 个 Warp。若寄存器限制为 3 block，其他限制更宽，且每 SM 上限为 48 Warp，则理论 Occupancy 为 `3 × 8 ÷ 48 = 50%`。LaunchStats 的 `launch__registers_per_thread` 和 `launch__shared_mem_per_block_allocated` 分别是每线程寄存器数和每 block 分配的共享内存。 [NVIDIA 报告示例](https://developer.nvidia.com/blog/using-nsight-compute-to-inspect-your-kernels/) · [指标文档](https://docs.nvidia.com/nsight-compute/ProfilingGuide/#metrics-reference)

**可复现实验设计**。保持 grid、block 和 kernel 相同，第二次启动时给第三个 launch 参数传 `32 * 1024`，预留 32 KiB 动态共享内存，把 `--launch-count` 改为 2。比较两次的 Dynamic Shared Memory Per Block、Block Limit Shared Mem 和 Theoretical Occupancy。共享内存成为最紧限制时，理论 Occupancy 会下降。 [CUDA 实验方法](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#thread-and-block-heuristics)

#### 用绝对路径重试性能计数器采集（`sudo`、`command -v`）

`ERR_NVGPUCTRPERM` 表示驱动拒绝当前用户读取 GPU 性能计数器。原生 Ubuntu 上有管理员权限时，可按 `sudo "$(command -v ncu)" [采集选项] 程序` 运行。共享服务器请管理员授权，WSL2 的计数器权限在 Windows 宿主机的 NVIDIA 控制面板设置。

```bash
command -v ncu
sudo ncu --version
sudo "$(command -v ncu)" --version
sudo "$(command -v ncu)" --section Occupancy ./temp
```

`command -v ncu` 查当前 shell 找到的命令。若第二条找不到 `ncu`、第三条能显示版本，检查 `sudoers` 的 `secure_path`。命令替换在调用 `sudo` 前执行，把当前 shell 找到的绝对路径交给 `sudo`。 [Ubuntu sudoers](https://manpages.ubuntu.com/manpages/noble/man5/sudoers.5.html) · [NVIDIA 计数器权限](https://developer.nvidia.com/ERR_NVGPUCTRPERM)

### CUDA 最小程序的内存与错误定位

普通 `float A[1024]`、`float B[1024]` 在 CPU 栈上。GPU 能否直接访问普通系统内存取决于平台是否具备完整 Unified Memory 支持，例如 HMM 或 ATS。可移植的显式流程是分配 `d_A` 和 `d_B`，拷贝 `A` 到 `d_A`，把设备指针传给 kernel，验证时把 `d_B` 拷回 `B`，再释放设备内存。kernel 启动对主机是异步的，应检查启动错误和执行错误。 [CUDA 内存模型](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/understanding-memory.html) · [CUDA 错误检查](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/intro-to-cuda-cpp.html#error-state)

```cpp
cudaMalloc(&d_A, bytes);
cudaMalloc(&d_B, bytes);
cudaMemcpy(d_A, A, bytes, cudaMemcpyHostToDevice);
my_kernel<<<4, 256>>>(d_A, d_B, 1024);
cudaGetLastError();
cudaDeviceSynchronize();
cudaMemcpy(B, d_B, bytes, cudaMemcpyDeviceToHost);
cudaFree(d_B);
cudaFree(d_A);
```

上面只保留调用顺序。实际运行检查每个返回值。便于定位时，kernel 后立即查启动错误，再同步捕获执行错误。输入 `A[i] = i` 时，预期 `B[1] = -1`、`B[1023] = -1023`。

| 函数签名 | 作用 | 所需头文件 |
|---|---|---|
| `cudaError_t cudaMalloc(void** devPtr, size_t size)` | 分配指定字节数的设备内存。 | `<cuda_runtime.h>` |
| `cudaError_t cudaMemcpy(void* dst, const void* src, size_t count, cudaMemcpyKind kind)` | 按指定方向从源地址复制指定字节数到目标地址。 | `<cuda_runtime.h>` |
| `cudaError_t cudaGetLastError()` | 读取并清除当前主机线程的 CUDA 错误状态。 | `<cuda_runtime.h>` |
| `cudaError_t cudaDeviceSynchronize()` | 等待设备已提交工作完成，并报告执行错误。 | `<cuda_runtime.h>` |
| `cudaError_t cudaFree(void* devPtr)` | 释放设备内存。 | `<cuda_runtime.h>` |
| `const char* cudaGetErrorString(cudaError_t error)` | 将 CUDA 错误码转换成便于阅读的说明。 | `<cuda_runtime.h>` |

#### 单独运行并查看崩溃调用栈（`./temp`、`gdb`）

先运行 `./temp`，再用 `echo "$?"` 查看上一命令的退出状态。若能复现崩溃，格式是 `gdb -ex run -ex bt --args 可执行文件 [程序参数]`。

```bash
gdb -ex run -ex bt --args ./temp
```

`-ex run` 启动程序，`-ex bt` 打印调用栈，`--args` 指定被测程序及参数。`stack smashing detected` 表示主机栈保护检查失败，日志里的 `6` 与 Linux 的 `SIGABRT` 一致。本次第一次采集同时出现权限错误和栈保护失败，无法仅凭日志定位崩溃来源。改用设备指针后提供的日志显示连接、计数器权限错误和断开。 [GCC 栈保护](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html) · [GDB 手册](https://sourceware.org/gdb/current/onlinedocs/gdb.html/gdb-man.html)

## Python 与 C/C++ 的格式化输出

| 函数签名 | 作用 | 所需头文件 |
|---|---|---|
| `print(*objects, sep=' ', end='\n', file=None, flush=False)` | Python 内置函数，把对象的文本表示写到输出流，默认换行。 | Python 内置，直接使用。 |
| `int std::printf(const char* format, ...)` | 按格式写到标准输出。 | C++ `<cstdio>`，C `<stdio.h>`。 |
| `int std::fprintf(std::FILE* stream, const char* format, ...)` | 按格式写到指定输出流，例如 `stderr`。 | C++ `<cstdio>`，C `<stdio.h>`。 |

Python 的 `f"SM count: {sm_count}"` 是 f-string，会生成格式化后的字符串。传给 `print()` 后才输出。
