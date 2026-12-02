# Triton 逐行 Softmax 与性能验证

对形状为 `(M, N)` 的矩阵逐行计算 softmax，每行的输出之和约为 1。先减去行最大值可避免指数上溢；把最大值、指数、求和、除法放在一个 kernel 内，行内的中间结果可以留在片上。行能放入片上资源时，这能节省全局内存流量。[Triton Fused Softmax 教程](https://triton-lang.org/main/getting-started/tutorials/02-fused-softmax.html)

## Kernel、program 和 tile 各指什么

| 名称 | 在逐行 Softmax 里的含义 |
| --- | --- |
| kernel | 用 `@triton.jit` 定义的一份并行程序。 |
| program | grid 中执行这份程序的一次实例。`tl.program_id(0)` 是第 0 维的实例编号，在常规 NVIDIA 映射下可类比 CUDA 的 block 编号。 |
| tile | 一个实例处理的一组数据。这里是 `BLOCK_SIZE` 个列位置，包含末尾的填充位置。 |
| `num_warps` | 调整一个实例使用多少个 warp 共同处理 tile，影响并行度和寄存器压力。 |
| `num_stages` | 调节编译器对适用循环的软件流水线深度，可能用更多片上空间换取访存和计算重叠。实例数由启动 grid 给出。 |

若 grid 覆盖每一行，可直接用 `row = tl.program_id(0)`。若只启动少量常驻实例，使用 `tl.range(tl.program_id(0), M, tl.num_programs(0))` 遍历分给自己的多行。`tl.range` 表达循环；`tl.arange(0, B)` 生成一个有 B 个元素的偏移张量。这个惯用写法让 B 取编译期已知的 2 的幂，真实列数 N 可以是 255、781 等任意受本 kernel 容量支持的正整数。[Triton arange](https://triton-lang.org/main/python-api/generated/triton.language.arange.html)

## 三列数据如何放入四个位置

设某行是 `[1, 2, 3]`，B 为 4。掩码 `cols < N` 得到 `[真, 真, 真, 假]`。读取无效列时填负无穷，于是它既不会增大最大值，取指数后也为求和贡献 0；写回用同一掩码，避免覆盖下一行。

## 核函数与正确性检查

下面的 kernel 适用于非空、每行能放进单个 tile、列步长为 1 的二维浮点张量。行步长以元素计；例如从五列矩阵切出前三列后，逻辑列数为 3，但相邻行起点仍相距 5。

```python
import torch
import triton
import triton.language as tl

@triton.jit
def row_softmax(x, y, sx, sy, n, B: tl.constexpr):
    row = tl.program_id(0)
    cols = tl.arange(0, B)
    valid = cols < n
    v = tl.load(x + row * sx + cols, mask=valid, other=-float("inf")).to(tl.float32)
    e = tl.exp(v - tl.max(v, axis=0))
    tl.store(y + row * sy + cols, e / tl.sum(e, axis=0), mask=valid)

def softmax(x):
    m, n = x.shape
    assert m > 0 and n > 0 and x.stride(1) == 1
    y = torch.empty_like(x, memory_format=torch.contiguous_format)
    row_softmax[(m,)](x, y, x.stride(0), y.stride(0), n, B=triton.next_power_of_2(n))
    return y

if __name__ == "__main__":
    for m, n in [(1, 1), (128, 256), (129, 255), (1823, 781)]:
        x = torch.randn(m, n + 2, device="cuda")[:, :n]
        torch.testing.assert_close(softmax(x), torch.softmax(x, dim=1))
```

官方教程的常驻版本会用编译产物的寄存器、共享内存用量来估算实例数。共享内存用量为 0 时跳过该项除法。经 JIT 入口启动可按类型、目标和参数特化选择产物，只用 `BLOCK_SIZE` 作手写缓存键容易让步长或对齐不同的调用复用错版本。

## 计时与有效带宽

- 正确性测试自行给定形状，检查输出与 PyTorch 接近。基准测试由 `@triton.testing.perf_report(...)` 的配置决定横轴、待比较实现和固定参数，调用 `.run()` 后才开始逐项测量。
- `do_bench(lambda: softmax(x), quantiles=[0.5, 0.2, 0.8])` 把可重复调用的无参函数交给计时器。三个返回值按给定顺序分别是耗时中位数、第 20 和第 80 百分位。
- 算法有效带宽（GB/s）约为 `2 * x.numel() * x.element_size() / ms * 1e-6`，分子假定输入读一次、输出写一次。时间越长换算出的带宽越低；实际 DRAM 流量需用硬件计数器测量。这里给出的是测试方法。
- 同样的逐行算法和大部分 `tl.*` 代码可在受支持的 NVIDIA 与 AMD 后端间复用。warp/wave 大小、寄存器预算、专用指令和最佳调参依赖目标，教程里的硬件常量要按设备查询。[官方教程的 CUDA 与 HIP 分支](https://triton-lang.org/main/getting-started/tutorials/02-fused-softmax.html)

## 从一个 kernel 到图编译

手写 Triton 时由开发者选择把哪些操作装进一个 kernel。图编译器可以从操作之间的依赖发现融合机会，例如对 `relu(x + bias)` 生成一次读入、一次写回的实现。`torch.compile` 是 PyTorch 的编译入口，常见默认路径由 TorchDynamo 捕获图并交给 TorchInductor，GPU 后端可生成 Triton kernel。TVM 用 Relax 与 TensorIR 分别表达图级和算子级计算；XLA 对张量计算图进行优化并面向目标硬件生成可执行代码。具体融合由输入、后端和图的可编译范围决定。[PyTorch 编译器](https://docs.pytorch.org/docs/stable/torch.compiler.html) · [Apache TVM](https://tvm.apache.org/) · [OpenXLA](https://openxla.org/xla)

同一运算的 CUDA 线程分工可对照[矩阵乘法与归约](../CUDA/矩阵乘法与归约.md)。
