# TVM、TileLang 与 Triton 的关系

把一层 `Y = ReLU(A @ B)` 部署到 GPU 时，图编译器要考虑能否将矩阵乘法和 ReLU 融合，算子开发者则要考虑怎样写出执行这次计算的内核（kernel）。

## 三者分别负责什么

- **Apache TVM** 是机器学习编译器框架。图层的 Relax 可以表示和优化算子之间的数据流，算子层的中间表示可以描述循环、访存和并行计算，并为目标硬件生成代码。[TVM 架构文档](https://tvm.apache.org/docs/arch/index.html)
- **TileLang** 是用于编写高性能内核的专用语言，其编译器建立在 TVM 基础设施上。开发者可以在分块计算中显式安排数据存放、搬运与流水线。[TileLang 项目介绍](https://github.com/tile-ai/tilelang)
- **Triton** 也提供编写 GPU 内核的专用语言，有独立的编译器。用 TileLang 或 Triton 可以实现同一个算子，两者分别将各自的程序编译到目标设备。[Triton 项目介绍](https://github.com/triton-lang/triton)

## 对照一个融合内核

如果矩阵乘法和 ReLU 分开执行，前一个内核写出矩阵乘积，后一个内核读回它。把 ReLU 放在乘法累加结束、结果写回之前，就能省去中间矩阵的一次显存写入和读取。

设一个并行实例负责输出矩阵的一块（tile）。它沿公共维度 `K` 分批读入 A、B 的对应小块，乘加到同一块累加器中，最后对每个元素取 `max(x, 0)` 并写回。

- **Triton** 用 `tl.program_id` 确定输出块位置，`tl.load` 和 `tl.dot` 表达块读取和乘法。编译器将块内工作映射到线程。[Triton 矩阵乘法教程](https://triton-lang.org/main/getting-started/tutorials/03-matrix-multiplication.html)
- **TileLang** 的示例用 `T.alloc_shared` 分配共享内存，`T.copy` 搬入输入块，`T.gemm` 完成乘加，`T.Pipelined` 描述多阶段流水线。[TileLang 矩阵乘法与 ReLU 示例](https://github.com/tile-ai/tilelang#quick-start)

同样的分块思想也可用于按行融合多个操作。见[逐行 Softmax 与性能验证](逐行Softmax与性能验证.md)。

## TileLang 的项目来源

TileLang 的官方仓库在 GitHub 的 `tile-ai` 组织下。项目致谢记载，早期版本主要由 Lei Wang、Yu Cheng 和 Yining Shi 在北京大学杨智老师指导下开发，部分工作在微软研究院实习期间完成，并得到研究员指导。[项目致谢](https://github.com/tile-ai/tilelang#acknowledgments) · [TileLang 论文](https://arxiv.org/abs/2504.17577)
