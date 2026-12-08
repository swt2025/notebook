# 技术学习笔记

按类别查找，每篇集中回答一个技术问题。

[AI 推理](#ai-推理) · [CUDA](#cuda) · [Triton](#triton) · [PyTorch](#pytorch) · [Python](#python) · [C++](#c) · [编译原理](#编译原理) · [工程工具](#工程工具)

## AI 推理

- [Transformer 与自回归生成](notes/AI推理/Transformer与自回归生成.md) — 从分词、KV cache 和逐步解码理解自回归生成。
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

- [TVM、TileLang 与 Triton 的关系](notes/Triton/TVM、TileLang与Triton的关系.md) — 对照模型图融合和内核分块，理解三个项目的分工及 TileLang 的来源。
- [逐行 Softmax 与性能验证](notes/Triton/逐行Softmax与性能验证.md) — 通过 stride、mask、正确性测试和计时理解 program 与 tile。

## PyTorch

- [张量创建、类型与设备](notes/PyTorch/张量创建、类型与设备.md) — 判断随机分布、元素类型及计算设备，定位 CUDA 整数矩阵乘法报错。
- [广播与张量乘法](notes/PyTorch/广播与张量乘法.md) — 从切片和右对齐规则推导逐元素乘法、矩阵乘向量的结果形状。
- [原地操作与自动求导](notes/PyTorch/原地操作与自动求导.md) — 判断原地操作会改动哪个张量，用一次反向传播区分梯度值和计算图节点。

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
- [用 typeid 查询类型与用 decltype 声明变量](notes/CPP/用typeid查询类型与用decltype声明变量.md) — 从 Python 的 `type(x)` 对照 C++ 的类型信息与类型声明。
- [和至少为目标值的最短子数组](notes/CPP/和至少为目标值的最短子数组.md) — 在窗口仍达标时记录长度，用单元素反例检查收缩顺序。

## 编译原理

- [从词法分析到代码生成](notes/编译原理/从词法分析到代码生成.md) — 对照 token、语法树和符号表定位 C++ 编译错误。
- [静态类型与动态类型](notes/编译原理/静态类型与动态类型.md) — 通过 C++ 和 Python 区分类型检查时机与类型转换规则。
- [形式语言与标识符正规式](notes/编译原理/形式语言与标识符正规式.md) — 从字母表、正闭包和星闭包推导标识符的模式。
- [有限自动机与词法识别](notes/编译原理/有限自动机与词法识别.md) — 用转移表判定整串，按最长匹配切分词素并生成带属性的 token。
- [上下文无关文法与推导](notes/编译原理/上下文无关文法与推导.md) — 从产生式和推导理解句型、句子与文法定义的语言。
- [简单算术表达式的文法](notes/编译原理/简单算术表达式的文法.md) — 用分层文法表示优先级与结合性，在自底向上构树时识别句柄。
- [递归文法与二义性文法](notes/编译原理/递归文法与二义性文法.md) — 识别直接和间接递归，用同一句子的两棵推导树证明二义性。
- [文法化简与提取公因子](notes/编译原理/文法化简与提取公因子.md) — 找出能终结且可达的符号，用圆括号或辅助非终结符提取公共前缀。
- [递归下降与 LL(1) 预测分析](notes/编译原理/递归下降与LL1预测分析.md) — 消除左递归，用 FIRST、FOLLOW 和 SELECT 构造预测表并分析加法表达式。
- [LR 移进与归约](notes/编译原理/LR移进与归约.md) — 跟踪状态栈的动作，理解句柄、最右推导及 LR(0) 与 LR(1) 的区别。
- [从文法构造 LR(0) 项目集自动机与分析表](notes/编译原理/LR0项目集自动机与分析表.md) — 从闭包画出状态图，用 `accd` 核对 ACTION、GOTO 和归约后的栈，判断两类冲突。

## 工程工具

- [Git 分支对比与撤销](notes/工程工具/Git分支对比与撤销.md) — 接入 GitHub、比较上游、回退改动。
- [Ubuntu 进程与终端排查](notes/工程工具/Ubuntu进程与终端排查.md) — 查命令来源、父子进程和系统内存。
- [Codex 项目指令与配置](notes/工程工具/Codex项目指令与配置.md) — 区分 AGENTS.md、运行配置和技能的作用范围。
