# 用两个节点理解进程组、rank 和集合通信

多进程训练或推理要解决三个问题：哪些进程参加，大家要交换什么，由哪套软件把数据传过去。

## 谁参加

假设节点 A、B 各启动两个工作进程，每个进程使用本机一张 GPU：

| 节点 | 全局 RANK | LOCAL_RANK | 本进程使用的设备 |
| --- | ---: | ---: | --- |
| A | 0 | 0 | cuda:0 |
| A | 1 | 1 | cuda:1 |
| B | 2 | 0 | cuda:0 |
| B | 3 | 1 | cuda:1 |

在这个 `torchrun` 例子中，整个 WorkerGroup 的 `WORLD_SIZE=4`，每个节点的 LocalWorkerGroup 的 `LOCAL_WORLD_SIZE=2`。默认通信组包含全部进程；若全局 rank 0、2 单独组成子组，该子组大小为 2。这几个数给进程编号和计数，GPU 的编号只在相应进程可见的设备范围内解释。[torchrun 术语](https://docs.pytorch.org/docs/2.15/elastic/run.html#definitions)

- Node 是作业使用的一台机器或容器，worker 通常是执行脚本的进程。进程有自己的地址空间，需要显式通信；同一进程内的 C++ 线程共享地址空间。
- 两个独立进程可以向同一 GPU 提交任务，共享其算力和显存容量。在 PyTorch 使用 NCCL 的多进程组中，每个进程应独占它操作的 GPU，避免死锁或 NCCL 使用错误。[PyTorch 分布式后端](https://docs.pytorch.org/docs/stable/distributed.html)

## 交换什么

设两个 rank 的输入分别是 `[1, 2]` 和 `[10, 20]`。表中示意一维拼接后的结果：

| 操作 | 结果 | 结果给谁 |
| --- | --- | --- |
| Reduce(SUM) | `[11, 22]` | 指定 root |
| AllReduce(SUM) | `[11, 22]` | 每个 rank |
| Gather | `[1, 2, 10, 20]` | 指定 root |
| AllGather | `[1, 2, 10, 20]` | 每个 rank |

规约按约定的运算合并对应位置，也可以取最大值或乘积。聚集保留各进程的数据。PyTorch 有的接口通过接收张量列表交付这些分块。组内参与者要按一致的顺序进入相应的集合通信操作。[PyTorch 分布式教程](https://docs.pytorch.org/tutorials/intermediate/dist_tuto.html)

## 由谁传输

NCCL 和 Gloo 是实现通信操作的软件后端。NVIDIA GPU 上的张量通常选 NCCL，CPU 张量通常选 Gloo。进程可以在同机或跨机，实际数据路径取决于硬件拓扑及后端能力，可能走 PCIe、NVLink 或跨机网络。Python 的 `multiprocessing` 启动本机进程，跨机运行则要由作业启动器在各节点启动进程并建立联系。

在 NCCL 中，`AllReduce` 决定得到什么结果，`SUM` 决定怎样合并数值，`Ring` 决定数据如何在参与者之间传递。指定算法的例子是 `NCCL_ALGO=Ring torchrun --standalone --nproc-per-node=2 train.py`，格式是 `NCCL_ALGO=算法 启动命令`。假设已准备好支持两个 GPU 工作进程的 `train.py`，`--standalone` 使用单机启动设置，`--nproc-per-node=2` 在本节点启动两个进程。[NCCL 算法选项](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/env.html#nccl-algo)
