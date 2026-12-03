# llama.cpp 与 Ollama 本地推理

同一份 GGUF 权重可以交给不同工具运行。llama.cpp 适合直接控制计算后端和启动参数；Ollama 将模型的拉取、命名、配置与按需加载整合成一套工作流。

## 从模型文件到服务接口

| 组件 | 负责什么 |
| --- | --- |
| GGML | 提供张量、算子、计算图和后端抽象。CUDA 后端包含自有 kernel，合适的矩阵乘路径也可调用 cuBLAS。[GGML CUDA 构建选项](https://github.com/ggml-org/llama.cpp/blob/master/ggml/CMakeLists.txt) |
| llama.cpp | 加载 GGUF 并在 CPU 或 GPU 上执行推理。除命令行外，还有带 Web 界面和 OpenAI 兼容接口的 `llama-server`，支持从 Hugging Face 下载、按需加载模型。[服务器文档](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) |
| Ollama | 用 `名称:标签` 管理模型；同一份权重可通过 Modelfile 配置不同提示词、聊天模板与参数。服务提供 `/api/chat` 和 OpenAI 兼容接口；`keep_alive` 控制空闲驻留，显存紧张时可卸载空闲模型或排队。[Modelfile](https://docs.ollama.com/modelfile) · [调度 FAQ](https://docs.ollama.com/faq) · [API](https://docs.ollama.com/api/introduction) |

**版本观察。** Ollama 早期依赖 llama.cpp。学习时查阅的 Ollama `v0.40.19` 在 GGUF 路径启动 `llama-server` 子进程，部分 Apple Silicon 模型还有 MLX 路径。[GGUF 后端源码](https://github.com/ollama/ollama/blob/v0.40.19/llm/server.go) · [MLX 说明](https://ollama.com/blog/mlx)

## 运行同一款 Hugging Face 模型

以下两条命令分别使用相应工具启动 Qwen3-0.6B 的 Q8_0 版本。[模型卡](https://huggingface.co/Qwen/Qwen3-0.6B-GGUF)

```bash
llama cli -hf Qwen/Qwen3-0.6B-GGUF:Q8_0
ollama run hf.co/Qwen/Qwen3-0.6B-GGUF:Q8_0
```

| 命令格式 | 参数含义 |
| --- | --- |
| `llama cli -hf 仓库:量化标签` | `-hf` 指定 Hugging Face 来源，`Q8_0` 选择权重量化版本。 |
| `ollama run hf.co/仓库:量化标签` | `hf.co/` 选择 Hugging Face 来源，末尾标签选量化版本。 |

学习时见到的 CLI 安装命令为 `curl -LsSf https://llama.app/install.sh | sh`。格式是 `curl [选项] URL | sh`。`-L` 跟随重定向，`-s` 隐藏进度，`-S` 在静默时仍显示错误，`-f` 遇 HTTP 错误返回失败；管道把脚本交给当前用户运行的 `sh`。[curl 手册](https://curl.se/docs/manpage.html)

## 从源码构建 CUDA 后端

在 llama.cpp 源码根目录配置并构建 Release：

```bash
cmake -S . -B build -DGGML_CUDA=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

格式为 `cmake -S 源码目录 -B 构建目录 [-D变量=值]`，随后 `cmake --build 构建目录 [--config 配置]`。`-DGGML_CUDA=ON` 启用 CUDA 后端；单配置生成器在配置时读取 `CMAKE_BUILD_TYPE`，多配置生成器在构建时读取 `--config`。下一节使用单配置生成器常见的产物路径。[构建说明](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md#cuda)

## 调整上下文、权重放置和 KV 精度

以桌面版 RTX 5070 Ti（16 GB 显存）和 48 GB 系统内存运行 **Qwen3.8-27B** 为例，可先试 `UD-IQ4_XS`（文件 14.4 GB）与 4096 token 上下文。`UD-Q3_K_XL`（13.1 GB）给 KV cache 和计算缓冲区留下更多显存。`UD-Q4_K_M`（16.6 GB）可能需要把部分层放在 CPU 上。文件大小来自发布者，这组启动配置是容量估算，本次未做实机测速。[GGUF 文件列表](https://huggingface.co/unsloth/Qwen3.8-27B-GGUF/tree/main) · [Strata 模型选择与内存预算](Strata模型选择与内存预算.md)

把 `-m` 后面的路径替换为已下载的 GGUF 文件，然后运行。以下为笔记中的参数组合，所装版本可用 `./build/bin/llama-cli --help` 核对。

```bash
./build/bin/llama-cli \
  -m ~/models/Qwen3.8-27B/Qwen3.8-27B-UD-IQ4_XS.gguf \
  --jinja -c 4096 -ngl auto --fit on -fa on \
  -ctk q8_0 -ctv q8_0 -b 512 -ub 128 -n 256
```

命令格式为 `llama-cli -m 模型路径 [选项]`。`~/` 是 Bash 中的家目录，行尾反斜杠表示命令续行。

| 参数 | 含义 |
| --- | --- |
| `-m 路径`、`--jinja` | 加载指定 GGUF，按模型的 Jinja 聊天模板组织消息。 |
| `-c 4096`、`-n 256` | 前者设定上下文容量，输入、历史和生成共用；后者限制本轮最多生成的 token 数，遇结束标记可提前停止。 |
| `-ngl auto`、`--fit on` | 自动选择放到 GPU 上的层数，按可用内存估算放置并调整自动参数，显式上下文大小作为估算条件。 |
| `-fa on` | 启用 Flash Attention，减少注意力的显存往返。 |
| `-ctk q8_0`、`-ctv q8_0` | 选择 K、V cache 的存储精度。案例中的量化 V cache 配合 Flash Attention。文件名中的 `UD-IQ4_XS` 则描述权重量化。 |
| `-b 512`、`-ub 128` | 逻辑批次上限 512 token，执行小批次上限 128 token，例如长提示词的 512 个 token 可拆成四块。 |

参数随版本演进，尤其要核对后端支持的缓存精度。[CLI 参数](https://github.com/ggml-org/llama.cpp/blob/master/tools/cli/README.md) · [V cache 检查](https://github.com/ggml-org/llama.cpp/blob/master/src/llama-context.cpp)

## 终端里的两种 token/s

| 指标 | 对应阶段 | 怎样解释 |
| --- | --- | --- |
| `Prompt t/s` | Prefill | 处理已知提示词、建立 KV cache，每秒吞入多少输入 token。 |
| `Generation t/s` | Decode | 缓存已建立后，逐步生成的速率。第一个输出可直接从 prefill 的最后一批 logits 采样，后续 decode 步数用于计算生成速度。 |

同一请求的各个输入位置可以批量处理，后续输出则要等待上一步选出的 token，因此两项速度往往不同。[CLI 显示](https://github.com/ggml-org/llama.cpp/blob/master/tools/cli/cli-context.cpp) · [计时计算](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/server-common.h)
