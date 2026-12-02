# MiniSGLang 的请求生命周期

收到请求后，谁负责分词、组批、计算和返回文本？沿着一条请求追踪消息和张量，可以把推理引擎里的不同进程对应到具体职责。

## 从 HTTP 请求到流式输出

| 阶段 | 要追踪的对象 | 怎么理解 |
| --- | --- | --- |
| 接收与分词 | 文本、采样参数、token ID | API 层接收请求，分词组件把文本转换为模型使用的 ID。 |
| 调度与组批 | 等待队列、运行中的请求、token 和 KV 空间预算 | 调度器选择本轮的 prefill 或 decode 工作。连续批处理每轮都可以加入新请求、移出已完成请求，长度不同也能组批。 |
| 执行 | 输入张量、模型前向、采样结果 | 执行器组织计算，GPU kernel 操作张量。不同项目对 “Engine” 的命名范围可能包括调度器，要看实际调用关系。 |
| 解码与返回 | 新 token、增量文本、流结束标记 | 一个流式 chunk 可能含多个 token，也可能只是一个词的一部分。 |

**怎样还原一次回答。** SSE 响应中的 `data: ...` 是事件。依次拼接各增量中的 `choices[0].delta.content`，直到 `data: [DONE]`。`\u55ef` 解码成“嗯”，模型也可能生成 `<think>` 标记。需要一次接收完整 JSON 时，将请求的 `stream` 设为 `false`。[MiniSGLang API 服务](https://github.com/sgl-project/mini-sglang/blob/main/python/minisgl/server/api_server.py)

## 模型目录里有哪些角色

| 组件 | 职责 |
| --- | --- |
| PyTorch | 创建和操作张量，执行实际计算。 |
| Transformers 的 AutoConfig、AutoTokenizer、AutoModelForCausalLM | 分别读取架构配置、分词规则，以及与配置匹配的因果语言模型实现和权重。文件可以来自模型目录或缓存。自训练模型需要对应的架构、权重映射和分词器。 |
| pipeline、generate、Trainer | 分别编排预处理与后处理、封装多步生成、组织训练循环。向填充组件传入 tokenizer，可复用模型配套的填充规则。 |

远程推理 API 把模型加载留在服务端。自己启动本地服务时则要准备完整的配置、分词器和权重。[Transformers 自动类](https://huggingface.co/docs/transformers/en/model_doc/auto)

## 怎样读懂进程树和并行组

- **控制消息。** ZeroMQ 等进程间通信机制传递请求、结果和取消通知。Python 的 `spawn` 为子进程启动新的解释器，通常把启动入口放在 `if __name__ == "__main__":` 下。
- **张量通信。** `tp_info.size` 表示张量并行组的进程数，`rank` 表示组内编号。例如 AllReduce 能合并各卡的局部结果并让所有成员取得相同结果。[进程组与集合通信](进程组与集合通信.md)
- **启动配置。** `dataclasses.replace` 可从同一份配置派生各 rank 的配置，可变字段仍可能共享引用。`ack_queue: mp.Queue[str] = mp.Queue()` 同时表达队列的类型提示和创建动作，类型提示本身不会检查消息内容。
- **运行日志。** `Scheduler is idle, waiting for new reqs` 表示调度器正在等新请求。`minisgl-TP0-scheduler` 是进程对象名称，操作系统中可能显示为 Python 的 `spawn_main`，可按父 PID 查子进程。[MiniSGLang 启动实现](https://github.com/sgl-project/mini-sglang/blob/main/python/minisgl/server/launch.py)

## 在源码环境中核对入口

在已准备好依赖的 MiniSGLang 项目根目录执行以下命令。

| 功能与命令 | 命令格式 | 参数与读法 |
| --- | --- | --- |
| 查看实际导入路径：`uv run python -c 'import minisgl; print(minisgl.__file__)'` | `uv run python -c '代码'` | `-c` 执行代码。可编辑安装时可将输出与源码目录 `python/minisgl/` 对照。 |
| 启动模型：`python -m minisgl --model Qwen/Qwen3-0.6B` | `python -m minisgl --model 模型名或目录 [选项]` | `-m` 用当前解释器执行模块；`--model` 接受 HF 仓库 ID 或完整本地目录。 |

模型下载中断、GPU 后端不匹配、显存预算不足等现象见[模型服务的启动与排错](模型服务的启动与排错.md)。
