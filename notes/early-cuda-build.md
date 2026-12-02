# CUDA 构建与矩阵乘排错

## 编译一个有头文件和多个源文件的程序

在 Ubuntu 的项目根目录，假设入口为 `main.cu`、实现为 `src/helper.cu`、声明放在 `include/`。直接构建可运行 `nvcc main.cu src/helper.cu -I include -o app`。通式为 `nvcc <源文件...> -I <头文件目录> -o <输出文件>`；`-I` 只添加搜索路径，需要链接的实现文件还应列在命令中。

用 CMake 固化同一配置时，项目根目录的 `CMakeLists.txt` 可写为：

```cmake
cmake_minimum_required(VERSION 3.18)
project(CudaPractice LANGUAGES CUDA)
add_executable(app main.cu src/helper.cu)
target_include_directories(app PRIVATE include)
```

`CudaPractice` 是项目名，`CUDA` 是语言，`app` 是可执行目标，`PRIVATE` 将 include 路径应用于本目标。若错误中出现 `CMAKE_LANGUAGE_COMPILER`，先查 `LANGUAGES` 的拼写；正常的 CUDA 编译器变量为 `CMAKE_CUDA_COMPILER`。

| 功能与示例 | 命令格式 | 常用参数 |
| --- | --- | --- |
| 配置项目：`cmake -S . -B build` | `cmake -S <源码目录> -B <构建目录> [-D变量=值]` | `-S` 指定源码，`-B` 指定缓存与构建产物目录，`-D` 设置缓存变量。 |
| 构建程序：`cmake --build build --target app` | `cmake --build <构建目录> [--target <目标>]` | `--target` 选择目标，`--parallel` 并行构建。这里用普通 Ninja 或 Make 时通常以 `./build/app` 运行。 |
| 查硬件与驱动：`nvidia-smi --query-gpu=name,compute_cap,driver_version --format=csv` | `nvidia-smi --query-gpu=<字段列表> --format=<格式>` | `compute_cap` 查计算能力，`driver_version` 查驱动版本；另用 `nvcc --version` 查编译器。 |
| 检查产物：`cuobjdump --dump-ptx build/app` | `cuobjdump <选项> <产物>` | `--dump-ptx` 显示嵌入的 PTX；`.version` 是 PTX 指令集版本，`.target` 是目标架构；`--dump-sass` 显示机器指令。 |

**驱动与 Toolkit**。驱动负责与设备交互及加载 GPU 代码；Toolkit 提供编译器、头文件、库和开发工具。`cudaErrorUnsupportedPtxVersion` 提示驱动的 JIT 无法处理相应版本的 PTX。核对构建时编译器、产物与运行端驱动后，可选兼容版本，或为明确的设备生成其可用的机器码。例如确认计算能力为 8.6 后，配置参数 `-DCMAKE_CUDA_ARCHITECTURES=86-real` 请求该架构的机器码。

**历史实测**。一次 Ubuntu 故障中，`nvidia-smi` 报 NVML 用户态库 595.99，`cat /proc/driver/nvidia/version` 显示已加载的模块是 595.84，`modinfo -F version nvidia` 显示磁盘模块是 595.99.02（`-F` 选择字段）。这支持“磁盘驱动已升级，旧模块仍在运行”的判断。重新加载匹配模块后应重新检查已加载版本和 `nvidia-smi`；该记录没有重启后的验证数据。

## 先根据输出形状写索引

若行主序 `A[M,N] × B[N,K] = C[M,K]`，则一个线程负责一个 `C[row,col]` 时：

```cpp
// 核函数内部，假设 M、N、K 和下标乘积均可由 int 表示
int row = blockIdx.y * blockDim.y + threadIdx.y;
int col = blockIdx.x * blockDim.x + threadIdx.x;
if (row >= M || col >= K) return;
float sum = 0.0f;
for (int i = 0; i < N; ++i) {
    sum += A[row * N + i] * B[i * K + col];
}
C[row * K + col] = sum;
```

- `dim3 block(16, 16)` 的第三个参数默认为 1。块内线程线性编号以 x 变化最快。网格 x 方向要向上覆盖 `K` 列，y 方向覆盖 `M` 行。非负整数 `n`、正整数 `b` 可用 `n/b + (n%b != 0)` 向上整除，避免先做 `n+b-1` 的溢出。
- 测试优先用小的非方阵，例如 `M=127, N=256, K=191`，检查最后一行和最后一列，并与 CPU 结果核对。分块优化时，一个 block 算一块 C，沿共同维度 N 遍历成对的 A、B 子块，将部分和留在寄存器。
- **原代码的可证问题**。当 `M=K=2²⁰, N=2²¹` 时，先用 32 位有符号整数计算 `M*N` 会溢出。应先转成 `std::size_t` 并检查容量。即使算对，三个 float 矩阵理论上也分别需要 8、8、4 TiB。16 行的 block 还会要求 65,536 个 y 方向网格块，超过该设备 65,535 的限制。这些是对所贴代码的推算；第一处实际失败的调用需要逐项检查返回值才能确定。
- 启动后立即检查启动错误，再同步以检查异步执行错误。若加入计时封装后才出现异常，分别检查事件记录和同步等调用。

| 函数签名 | 作用 | 所需头文件 |
| --- | --- | --- |
| `template<class T, class U> constexpr cuda::std::common_type_t<T, U> cuda::ceil_div(T value, U divisor) noexcept`（CCCL 3.x） | 对非负整数和正除数做向上整除，可用来计算网格维度。 | `<cuda/cmath>` |
| `cudaError_t cudaGetLastError(void)` | 读取并清除当前主机线程记录的 CUDA 错误。 | `<cuda_runtime_api.h>` |
| `cudaError_t cudaDeviceSynchronize(void)` | 等待此前提交的设备工作完成，并返回相应错误状态。 | `<cuda_runtime_api.h>` |
