# 技术学习笔记

按类别查找，每篇集中回答一个技术问题。

[AI 推理](#ai-推理) · [CUDA](#cuda) · [Triton](#triton) · [Python](#python) · [C++](#c) · [编译原理](#编译原理) · [工程工具](#工程工具)

## AI 推理

- [Transformer 与自回归生成](notes/AI推理/Transformer与自回归生成.md) — 从分词、注意力和 KV cache 理解 prefill 与 decode。
- [MiniSGLang 的请求生命周期](notes/AI推理/MiniSGLang的请求生命周期.md) — 沿一次请求追踪分词、调度、执行和返回。
- [进程组与集合通信](notes/AI推理/进程组与集合通信.md) — 区分 rank、进程组、归约和聚集。
- [模型服务的启动与排错](notes/AI推理/模型服务的启动与排错.md) — 对照启动日志定位依赖、模型下载和显存问题。
- [llama.cpp 与 Ollama 本地推理](notes/AI推理/llama.cpp与Ollama本地推理.md) — 从 GGUF 启动模型，解释加载参数和吞吐指标。
- [Strata 模型选择与内存预算](notes/AI推理/Strata模型选择与内存预算.md) — 按模型架构、显存和系统内存选择量化包。

## CUDA

- [执行模型与设备属性](notes/CUDA/执行模型与设备属性.md) — 把 grid、block、warp 对应到 SM 和硬件资源。
- [访存与矩阵转置](notes/CUDA/访存与矩阵转置.md) — 判断全局访存是否合并，计算共享内存 bank 冲突。
- [RGBA 图像原地反色](notes/CUDA/RGBA图像反色.md) — 从像素编号找 RGB 三个字节，用单像素检查透明度。
- [矩阵乘法与归约](notes/CUDA/矩阵乘法与归约.md) — 从矩阵形状推导索引，用分块复用数据。
- [线程同步与内存顺序](notes/CUDA/线程同步与内存顺序.md) — 判断何时需要屏障、内存栅栏或原子操作。
- [驱动与工具链](notes/CUDA/驱动与工具链.md) — 区分驱动、Toolkit 与运行时版本。
- [编译目标与项目构建](notes/CUDA/编译目标与项目构建.md) — 理解设备代码格式，按题构建 CUDA 实现库、测试和测速程序。
- [Occupancy 与寄存器](notes/CUDA/Occupancy与寄存器.md) — 计算驻留上限，权衡每线程寄存器数和 spill。
- [性能分析与计时](notes/CUDA/性能分析与计时.md) — 用 CUDA Event 测耗时，用 Nsight Compute 检查硬件资源限制。
- [核函数错误定位](notes/CUDA/核函数错误定位.md) — 区分启动错误与执行错误，用 GDB 定位主机崩溃。

## Triton

- [逐行 Softmax 与性能验证](notes/Triton/逐行Softmax与性能验证.md) — 通过 stride、mask、正确性测试和计时理解 program 与 tile。

## Python

- [容器与字符串](notes/Python/容器与字符串.md) — 字符串切片、集合、字典和位运算。
- [乘积小于阈值的滑动窗口](notes/Python/乘积小于阈值的滑动窗口.md) — 用最小反例找出漏算，按右端点一次统计所有合法后缀。
- [解释器与虚拟环境](notes/Python/解释器与虚拟环境.md) — 在 Ubuntu、uv 和 VS Code 中找出实际运行的 Python。
- [函数与类装饰器](notes/Python/函数与类装饰器.md) — 区分定义、注册、包装和调用的时机。
- [FastAPI 路由与请求处理](notes/Python/FastAPI路由与请求处理.md) — 从 HTTP 方法和路径找到处理函数。

## C++

- [列表初始化与容器](notes/CPP/列表初始化与容器.md) — 花括号初始化、子串边界与迭代器区间。
- [伪随机数与种子](notes/CPP/伪随机数与种子.md) — 重现随机序列，理解整数到浮点数的缩放。
- [格式化输出与标准流](notes/CPP/格式化输出与标准流.md) — 选择输出流、格式字符串与头文件。

## 编译原理

- [简单算术表达式的文法](notes/编译原理/简单算术表达式的文法.md) — 用表达式、项和因子表示四则运算的优先级与结合性。
- [递归文法与二义性文法](notes/编译原理/递归文法与二义性文法.md) — 识别直接和间接递归，用同一句子的两棵推导树证明二义性。

## 工程工具

- [Git 分支对比与撤销](notes/工程工具/Git分支对比与撤销.md) — 接入 GitHub、比较上游、回退改动。
- [Ubuntu 进程与终端排查](notes/工程工具/Ubuntu进程与终端排查.md) — 查命令来源、父子进程和系统内存。
- [Codex 项目指令与配置](notes/工程工具/Codex项目指令与配置.md) — 区分 AGENTS.md、运行配置和技能的作用范围。
