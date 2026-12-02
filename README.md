# 技术学习笔记

这份笔记按问题索引。初学推理时，可以从「怎样生成一个 token」读到「请求怎样进入推理引擎」；写算子时，可以从「数据放在哪」读到「线程何时可以读取结果」，再用性能工具检查自己的判断。

## 模型与推理服务

| 复习问题 | 笔记 |
| --- | --- |
| 从输入文本到下一个 token，Attention、KV cache、prefill 和 decode 各在哪一步？ | [大模型如何生成下一个 token](notes/early-transformer.md) |
| 推理服务如何给权重和 KV cache 分配显存？如何从启动日志判断瓶颈？ | [推理服务与显存预算](notes/early-serving.md) |
| Ubuntu 上怎样从驱动、Toolkit、Python 包一路查到 SGLang 单卡服务？ | [从 CUDA 工具链到 SGLang 单卡服务](notes/dev-cuda-and-sglang.md) |
| 多个进程如何分工，哪些并行策略需要通信？ | [分布式训练与推理](notes/dev-distributed.md) |
| 怎样从 GGUF 启动 llama.cpp，理解量化、KV cache 和两种 token/s？ | [技术学习笔记 · CMake、GGML 和 llama.cpp](2026-11-30%20技术学习笔记.md#cmakeggml-和-llamacpp) |
| Ollama 在推理引擎上提供了哪些模型管理与服务功能？ | [Ollama 与 CUDA 学习笔记](2026-12-01-Ollama-与-CUDA-学习笔记.md#本地模型推理工具) |

## CUDA 与 Triton 算子

| 复习问题 | 笔记 |
| --- | --- |
| block、warp 和 SM 如何对应？访存模式、Tensor Core、Roofline 怎么联系起来？ | [CUDA 线程、存储和矩阵算力](notes/early-cuda.md) |
| 怎样编译多个 CUDA 源文件，用矩阵形状、索引与分配容量定位错误？ | [CUDA 构建与矩阵乘排错](notes/early-cuda-build.md) |
| 合并访存、带 padding 的转置、分块矩阵乘和 CUDA Event 怎样用？ | [技术学习笔记 · CUDA 内核和实验](2026-11-30%20技术学习笔记.md#cuda-内核和实验) |
| 线程交换数据时，什么时候要屏障、什么时候要内存栅栏或原子操作？ | [CUDA 同步](notes/cuda-synchronization.md) |
| 哪项资源限制了每个 SM 的驻留 warp 数？怎么用 ncu 检查？ | [Ollama 与 CUDA 学习笔记 · Nsight Compute](2026-12-01-Ollama-与-CUDA-学习笔记.md#nsight-compute-分析与-cuda-排错) |
| 如何用一个 Triton program 处理一行，验证结果并换算有效带宽？ | [从一行 Softmax 理解 Triton](notes/triton-softmax.md) |

## 工程工具与编程语言

| 复习问题 | 笔记 |
| --- | --- |
| 新电脑如何接入 GitHub？怎样知道本地和远程是否一致，怎样撤销已推送的提交？ | [GitHub 接入、历史与远程状态](notes/dev-git-setup.md) |
| 为什么装过 3.12，终端仍显示 3.14？类装饰器在定义时还是调用时执行？ | [Python 解释器与类装饰器](notes/python-environments-and-decorators.md) |
| 路由装饰器、异步函数和服务端的请求处理如何联系起来？ | [Python 与 FastAPI](notes/dev-python-and-fastapi.md) |
| Codex 从哪里读项目规则？C++ 中花括号、随机数和标准头文件怎样用？ | [Codex 配置与 C++ 基础](notes/codex-and-cpp.md) |
| uv 如何可编辑安装？怎样选 VS Code 远程解释器、查 Linux 进程和系统内存？ | [技术学习笔记 · Python 环境、VS Code 和 Linux](2026-11-30%20技术学习笔记.md#python-环境vs-code-和-linux) |
