# Codex 的项目指令与 CUDA 示例里的 C++ 基础

## Codex 从哪里读取配置和指令

要给项目固定笔记格式，把要求写进仓库根目录的 `AGENTS.md`。要为受信任项目设置默认模型、沙箱或 MCP 服务，配置入口是 `.codex/config.toml`。下表中的 `~` 表示用户主目录，Codex 用户目录也可以通过 `CODEX_HOME` 指定。[配置层级](https://learn.chatgpt.com/docs/config-file/config-basic)

| 用途 | 用户级默认位置 | 项目级位置 |
| --- | --- | --- |
| 给模型的工作指令 | `~/.codex/AGENTS.md` | `AGENTS.md` |
| 运行设置 | `~/.codex/config.toml` | `.codex/config.toml` |
| 可复用的任务流程 | `~/.agents/skills/<名称>/SKILL.md` | `.agents/skills/<名称>/SKILL.md` |

假设在 `repo/src/parser/` 启动 Codex，且 `repo/` 是仓库根目录。指令从用户级依次叠加到 `repo/`、`repo/src/`、`repo/src/parser/`。每一层最多选一份非空文件，先找 `AGENTS.override.md`，再找 `AGENTS.md`；项目层还可以配置备用文件名。越接近当前目录的指令越具体。旁支 `repo/tests/` 不在这条查找路径上。普通 `README.md` 按任务需要读取，也可以显式加入备用名单。[指令发现规则](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

## C++ 标准库函数

| 函数签名 | 作用 | 所需头文件 |
| --- | --- | --- |
| `void std::srand(unsigned int seed)` | 设置伪随机数种子，在同一实现中重设相同种子可重现相同序列。 | `<cstdlib>` |
| `int std::rand()` | 返回序列中的下一个伪随机整数，取值范围为闭区间 `[0, RAND_MAX]`。 | `<cstdlib>` |
| `int std::printf(const char* format, ...)` | 按格式字符串向标准输出写入内容。 | `<cstdio>` |
| `int std::fprintf(std::FILE* stream, const char* format, ...)` | 按格式字符串向指定流写入内容，例如用 `stderr` 输出错误信息。 | `<cstdio>` |

将整数赋给 `double` 只会改变表示类型。要把 `rand()` 的结果缩放到 `[0, 1)`，可用 `std::rand() / (RAND_MAX + 1.0)`；分母中的 `1.0` 让加法和除法使用浮点运算。

`<cstddef>` 提供大小类型 `std::size_t`、指针差值类型 `std::ptrdiff_t` 和成员偏移宏 `offsetof` 等。记住用途就容易选择头文件：输出设备编号用 `<cstdio>`，表示缓冲区的字节数用 `<cstddef>`。

## 从花括号初始化到查询 GPU

`cudaDeviceProp prop{};` 创建一个用来接收设备属性的结构体对象。`T obj{...};` 是 C++11 的直接列表初始化。对聚合类型，显式给出的值依次对应成员的声明顺序。例如 `struct Version { int major; int minor; };` 配上 `Version v{8};` 得到 `{8, 0}`。对通过构造函数初始化的类型，花括号里的值参与构造函数重载选择。

| 函数签名 | 作用 | 所需头文件 |
| --- | --- | --- |
| `cudaError_t cudaGetDeviceProperties(cudaDeviceProp* prop, int device)` | 查询指定可见设备的属性并写入调用者提供的结构体。 | `<cuda_runtime.h>` |

```cpp
#include <cstdio>
#include <cuda_runtime.h>

int main() {
    cudaDeviceProp prop{};
    if (cudaGetDeviceProperties(&prop, 0) != cudaSuccess) {
        std::fprintf(stderr, "Could not query CUDA device 0\n");
        return 1;
    }
    std::printf("%s: compute capability %d.%d, %d SMs\n",
                prop.name, prop.major, prop.minor, prop.multiProcessorCount);
}
```

这里的 `{}` 完成对象初始化，设备的真实名称、计算能力和 SM 数量由成功的查询填入。复现时将代码保存为 `device.cu`，使用装有 CUDA Toolkit 和可见 NVIDIA GPU 的环境。[CUDA Runtime 设备查询](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__DEVICE.html)

| 功能及命令 | 命令格式 | 相关参数 |
| --- | --- | --- |
| 编译示例 `nvcc device.cu -o device` | `nvcc <源文件> -o <输出文件>` | `-o` 指定可执行文件名。 |
| 运行查询 `./device` | `./<可执行文件名>` | `./` 指定当前目录。 |

## 从设备属性理解线程和编译目标

- **SM 和 warp。** 一个 block 的线程在同一个 SM 上执行。SM 将 block 内连续线程按每组 32 个划成 warp。线程是逻辑执行实例，计算核心是硬件执行单元，一个 warp 的成员关系从分组持续到线程退出 kernel。一次 warp 指令发射中，参与的线程执行同一条指令；分支路径上的线程可以分次参与。
- **线程状态。** Volta 起，每个线程可以保有独立的程序计数器（PC）和调用栈。PC 记录下一条指令位置，活动掩码记录哪些线程参与当前指令。驻留线程的通用寄存器值存于 SM 的寄存器文件。部分架构将 L1 缓存与 shared memory 的容量统一组织，寄存器文件则有独立的硬件资源。[NVIDIA 的硬件执行模型](https://docs.nvidia.com/nsight-compute/ProfilingGuide/#hardware-model)
- **计算能力与机器码。** `prop.major`、`prop.minor` 给出 GPU 的计算能力。普通 `sm_86` cubin 已含实际机器码，可以在 8.6 和 8.9 设备上运行；8.0 或 9.0 设备需要其他兼容代码。普通 `compute_86` PTX 是虚拟指令，支持该 PTX 版本的驱动可在 8.6 及更高计算能力的设备上即时编译。带有架构专用后缀的目标有各自的兼容范围。
- **fatbin。** 一个程序可把多个目标的 cubin、PTX 或两者一起装进 fatbin。运行时可直接加载兼容 cubin，缺少兼容机器码时再尝试编译其中的 PTX。由此可知，同一份程序能否跨 GPU 型号运行，取决于打包时实际保留了哪些目标。[NVIDIA 的 cubin 与 PTX 兼容说明](https://docs.nvidia.com/cuda/hopper-compatibility-guide/)
