# CUDA 同步：谁在等谁，谁能读到谁的写入

## 一个 block 到底申请多少共享内存

同一个 block 里的线程用共享内存交换数据。下面三个位置分别回答不同的问题。

| 代码 | 含义 |
| --- | --- |
| `__shared__ float fixed[256];` | 静态分配。编译时已知每个 block 需要 256 个 float。 |
| `extern __shared__ float scratch[];` | 声明动态共享内存的入口。启动 `kernel<<<grid, block, bytes>>>()` 时，第三项决定这次每个 block 预留的字节数。 |
| `cudaFuncSetAttribute(kernel, cudaFuncAttributeMaxDynamicSharedMemorySize, bytes)` | 给指定 kernel 设置可申请的动态共享内存上限，超过默认额度时用于显式申请更高上限。静态用量加上申请的额度仍受设备限制。 |

L1 与共享内存共用片上资源的架构还可以设置 carveout 偏好。上限、启动用量、硬件资源分配偏好是三个不同的量。[CUDA Runtime API](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__EXECUTION.html)

## Warp 发射、访存与显式同步

调度器为就绪 warp 的活跃 lane 发射机器指令。一行 C++ 可能拆成地址计算、load、算术等多条指令。分支让线程沿不同指令路径前进；共享内存 bank conflict 会让一次访存拆成多次服务。后者会增加等待时间，本身不会改变控制流。

硬件可以等待一个线程此前 load 的结果，另一个线程何时写好它要读的地址，则要由程序建立顺序。Volta 起有独立线程调度，即使源码上相邻的两行，也不宜靠隐含的 warp 锁步交换数据。

| 场景 | 合适的做法 |
| --- | --- |
| 同一 warp 的线程交换寄存器值 | 用 shuffle 指定来源 lane。用 vote 的 any、all 或 ballot 汇总布尔条件。掩码中仍在运行的线程要带相同掩码参与，shuffle 读取的源 lane 也要有效。 |
| 同一 warp 的一批线程经共享内存交换值 | 写入后由参与者执行 `__syncwarp(mask)`，再读取伙伴写入的位置。 |
| 不同 warp 在同一 block 中交换值 | 写入后由 block 内尚未退出的线程到达同一次 `__syncthreads()`。尾块让越界线程填中性值并参与屏障。 |
| 多个 block 在一阶段写、下一阶段读 | 把两个阶段拆成同一 stream 中先后启动的两个 kernel；需要在 kernel 内做全 grid 屏障时检查 cooperative launch 的限制。 |

普通 block 屏障同时提供会合和屏障前访存对参与者的可见性。条件分支或不等长循环可能让线程错过同一轮屏障，结果可能是挂起或错误。[CUDA 同步与 warp 原语](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cpp-language-extensions.html)

## Fence 如何参与发布数据

假设 A 要把普通变量 `data = 42` 交给 B。如果 A、B 各执行一次 fence，B 仍可能先于 A 运行。要证明 B 能读到 42，需要指出两线程如何交接。设 `ready` 为初值 0、作用域覆盖两线程的原子变量，且仅 A 写入 1。

```text
A：写 data = 42 → 对 ready 做 release store(1)
                                ↓ B 的 acquire load 读到这次写的 1
B：                              随后读取 data，得到 42
```

显式 fence 也能构成这条链：A 写 data、执行 release fence、再 relaxed 写 ready；B relaxed 读到该次写入后，执行 acquire fence，再读 data。设备级 `__threadfence()` 在合适的设备作用域内可承担示例的 fence。这里的 42 是内存模型给出的结论。[C++ fence 同步规则](https://eel.is/c++draft/atomics.fences)

**跨 block 归约的对应关系。** 每个 block 先完成块内归约，由一个线程把部分和写入独占的 `partial[blockIdx.x]`，再对设备级原子计数器做 `fetch_add(1, cuda::memory_order_acq_rel)`。初值为 0、每块只报到一次时，拿到旧值 `gridDim.x - 1` 的线程可沿这串原子读改写获得此前发布的各块部分和。若由该块其他线程也参与最终求和，还要在块内广播结果并同步。每次独立启动需要独立或已正确复位的计数器。

## Cooperative Groups 怎样划分成员

`cg::this_thread_block()` 给出当前 block 的组句柄。`cg::tiled_partition<16>(block)` 让父组成员一起按线性 rank 分成连续的 16 人组，结果类型是 `cg::thread_block_tile<16>`。组内编号用 `thread_rank()`；本次划分中子组的编号用 `meta_group_rank()`。条件路径中可以用 `coalesced_threads()` 取得当前共同活跃的一组线程，或在支持的父组上用 `labeled_partition` 按标签分组。组的集合操作要求相应成员参与。

例如，同一 tile 内用共享内存交换相邻值：给每个 tile 划出独占区，成员先写 `scratch[rank]`，执行 `group.sync()`，再读 `scratch[rank ^ 1]`。组大小须为偶数，若复用缓冲区还应在下一轮覆盖前同步。用 `template<class Group>` 接受不同组类型时，类型模板形参中的 `class` 与 `typename` 等价。[Cooperative Groups](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cooperative-groups.html)

## 函数速记

| 函数签名 | 作用 | 所需头文件 |
| --- | --- | --- |
| `cudaError_t cudaFuncSetAttribute(const void* func, cudaFuncAttribute attr, int value)` | 为指定 kernel 设置一个函数属性。 | `<cuda_runtime.h>` |
| `void __syncwarp(unsigned mask = 0xffffffffu)` | 让掩码指定的 warp 成员会合并保证参与者间的访存顺序。 | `<cuda_runtime.h>` |
| `void __syncthreads()` | 让 block 内尚未退出的线程在同一屏障会合。 | `<cuda_runtime.h>` |
| `void __threadfence()` | 在设备作用域内对调用线程的访存施加顺序约束。 | `<cuda_runtime.h>` |
| `unsigned int atomicInc(unsigned int* address, unsigned int limit)` | 原子返回旧值，旧值大于等于 limit 时写 0，否则写旧值加一。 | `<cuda_runtime.h>` |
| `unsigned int __ballot_sync(unsigned mask, int predicate)` | 用位掩码返回参与 lane 中谓词为真的成员。 | `<cuda_runtime.h>` |

`0xffffffffu` 的 32 个低位全为 1，后缀 `u` 指定无符号整数；十六进制前缀和数字字母可用大写。传统 `atomicInc` 保证目标地址的读改写原子性，本身采用 relaxed 顺序。
