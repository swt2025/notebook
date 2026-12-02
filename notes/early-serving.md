# 读推理引擎源码与在小显存 GPU 上启动服务

## 沿一次请求读 Mini-SGLang

| 阶段 | 在源码里找什么 |
| --- | --- |
| 接口与分词 | 收到文本和采样参数，转换成 token ID。返回时增量解码；一个流式 chunk 可以包含多个 token，也可能只构成一个词的一部分。 |
| 调度 | 根据运行中的请求、等待队列、token 预算与可用 KV 空间选择本轮 prefill 或 decode 工作。连续批处理允许每轮调整成员，短请求完成后可以退出。请求长度相近有时能减少浪费，并非加入同批次的前提。 |
| 执行 | 执行器组织模型前向与采样，设备核函数计算张量。“Engine”在不同项目中可能包含调度器，阅读时看实际的调用关系。 |
| 状态与通信 | KV cache 保存历史键值。ZeroMQ 等进程通信机制传递请求、结果或取消消息。张量并行组的集合通信则交换模型张量，例如 AllReduce 将各卡局部结果相加并把和返回给各卡。 |

`tp_info` 中的 `size` 表示并行组规模，`rank` 表示当前进程的组内编号。Python 的 `multiprocessing` 让各进程有独立解释器；`spawn` 创建新解释器，入口代码通常放在 `if __name__ == "__main__":` 下。可用 `dataclasses.replace` 从同一份配置派生各 rank 的配置；普通可变字段可能仍共享引用。`ack_queue: mp.Queue[str] = mp.Queue()` 把“队列里预期是字符串”的类型注解与运行时建队列写在同一行，注解本身不会检查消息内容。

## 从模型目录到下一个 ID

- PyTorch 管理张量和实际计算。Transformers 的 `AutoConfig` 读取架构配置，`AutoTokenizer` 加载配套分词规则，`AutoModelForCausalLM` 按可识别的配置选择因果语言模型实现并加载权重。文件可来自模型目录或缓存，缺失时才需要下载。自训练模型需提供匹配的架构、权重映射与分词器。单纯调用远程推理 API 时，这些工作由服务端承担。[Transformers 自动类](https://huggingface.co/docs/transformers/en/model_doc/auto)
- logits 通常为 `[batch, sequence, vocab]`。若每条序列最后一列均为有效位置，`logits[:, -1, :].argmax(dim=-1, keepdim=True)` 取各序列下一 token 的最高分 ID，结果形状为 `[batch, 1]`。右侧有 padding 时应先找到各序列最后一个有效位置。
- `pipeline` 协调预处理、模型和后处理，模型的 `generate` 封装多步生成，`Trainer` 管理训练循环。将 tokenizer 传给动态填充组件是依赖注入；按需依赖其填充行为，有助于复用规则与替换实现。

## 4 GB 显卡启动日志怎样读

**实际观察**。一次 RTX 3050 测试中，标称 4 GB，模型加载前日志为 `avail mem=3.56 GB`，加载后为 `2.38 GB`，权重占用增量约 1.18 GB。驱动、桌面及其他进程会影响当时的空闲显存。服务最终在 KV 缓存分配时报静态预算过低，日志给出 `Raise --mem-fraction-static above 0.337`；这是该次运行的门槛。之前的 `Python.h` 缺失及相关模块回退是另一条线索，对应解释器的开发头文件应与构建环境匹配。

**由日志推算**。静态预算要同时容纳权重和 KV cache。按该次日志粗估，取 0.60 时剩余 `3.56 × 0.60 − 1.18 ≈ 0.96 GB`；实际可用 KV 空间还取决于引擎的具体分配。下面是当时提出的试跑配置，聊天中没有这组配置成功启动的记录。

```bash
sglang serve --model-path Qwen/Qwen3-0.6B --host 127.0.0.1 --port 30000 \
  --mem-fraction-static 0.60 --context-length 1024 \
  --max-running-requests 1 --chunked-prefill-size 256
```

格式为 `sglang serve --model-path <模型> [参数]`，安装版本的参数用 `sglang serve --help` 查看。历史版本也可用 `python -m sglang.launch_server --help`。示例绑定回环地址；`0.0.0.0` 绑定所有本机 IPv4 接口，其他主机是否能访问还取决于网络和防火墙。[SGLang 参数](https://docs.sglang.io/docs/advanced_features/server_arguments)

| 参数 | 作用 |
| --- | --- |
| `--model-path`、`--host`、`--port` | 指定模型来源、服务监听地址和端口。 |
| `--mem-fraction-static` | 设置静态显存预算比例，权重会占去其中一部分，还需留空间给运行时峰值。 |
| `--context-length` | 限制单请求的上下文长度，包含输入和生成。 |
| `--max-running-requests` | 限制同时运行的请求数。 |
| `--chunked-prefill-size` | 分块处理长提示词，限制每个 prefill 块处理的新 token 数。前一块的 KV 可在后一块继续使用。 |

## 源码阅读和环境复现速查

| 想完成的功能与命令 | 通式 | 关键参数或结果 |
| --- | --- | --- |
| 查本地源码版本：`git describe --tags --always --dirty` | `git describe [选项]` | `--tags` 计入轻量标签，`--always` 无合适标签时用短提交号，`--dirty` 标记已跟踪文件的本地改动。 |
| 选择解释器创建环境：`uv venv --python 3.12 .venv` | `uv venv --python <解释器或版本> <目录>` | 标准库等价入口为 `python3.12 -m venv .venv`，`-m` 执行模块。Bash 用 `source .venv/bin/activate` 激活。[uv 环境说明](https://docs.astral.sh/uv/pip/environments/) |
| 安装可编辑源码：`uv pip install -e .` | `uv pip install -e <项目目录>` | `-e` 将当前本地项目注册到目标环境，源码修改可见，声明的依赖通常按普通包装入。Mini-SGLang 源码在 `python/minisgl/`。 |
| 在项目环境运行：`uv run python -c 'import minisgl; print(minisgl.__file__)'` | `uv run python <脚本>` 或 `uv run python -c '<代码>'` | `-c` 直接执行代码，`__file__` 可核对实际导入位置。 |
| 更新 pip、允许预发布：`python -m pip install --upgrade pip`、`uv pip install --prerelease=allow sglang` | `python -m pip install --upgrade <包>`、`uv pip install --prerelease=<策略> <包>` | 前者升级所选解释器的 pip；后者允许依赖解析选择 alpha、beta、rc 等预发布版本。 |
| 找消息定义：`rg -n 'TokenizeMsg\|AbortMsg' python/minisgl` | `rg -n '<正则>' <目录>` | `-n` 显示行号，正则竖线表示“或”。VS Code 可用 Ctrl+Shift+F 跨文件搜索，在命令面板选择 Format Document 格式化当前文件。 |
| 定位命令：`command -v rg` | `command -v <名称>` | 按当前 shell 的解析规则查询，能识别内置命令和别名；常见的 `which` 主要查 PATH 中的可执行文件。Ubuntu 软件包名为 `ripgrep`。 |
| 检查环境变量：`printenv HF_ENDPOINT` | `printenv <变量名>` | Bash 用 `export 名称=值` 传给本 shell 的子进程，`echo "$HF_ENDPOINT"` 展开变量值。 |
| 查看进程：`ps aux` | `ps [选项]` | `a` 扩大到其他用户，`u` 显示用户、CPU 与内存等字段，`x` 包含无控制终端的进程。 |
| 探测 HTTP 接口：`curl -i http://127.0.0.1:30000/health` | `curl [选项] <URL>` | `-i` 显示响应头；`-N` 关闭输出缓冲，便于观察流式响应。 |
