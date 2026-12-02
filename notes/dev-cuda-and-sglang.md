# 从 CUDA 工具链到 SGLang 单卡服务

## 在 Ubuntu 上确认 CUDA 的三个版本

先确定要排查哪一层。驱动使系统能使用 GPU，Toolkit 提供 `nvcc` 等开发工具，Python 虚拟环境装项目依赖。虚拟环境里的包也可以自带编译器或运行库，shell 最终使用哪份可执行文件取决于 `PATH`。

| 要查什么与命令 | 命令格式 | 读哪里 |
| --- | --- | --- |
| 查驱动：`nvidia-smi` | `nvidia-smi` | `Driver Version` 是驱动版本，`CUDA Version` 是驱动报告的 CUDA 支持版本。 |
| 查工具链：`command -v nvcc`，再用 `nvcc --version` | `command -v 命令`、`nvcc --version` | `-v` 打印 shell 找到的命令，`--version` 显示该编译器的 release。 |
| 查软件源候选版本：`apt-cache policy nvidia-cuda-toolkit` | `apt-cache policy 软件包名` | 看 `Candidate`；并列安装的其他 Toolkit 仍需按具体路径核对。 |

同一 CUDA 主版本有小版本兼容机制，但需满足最低驱动要求。用了新驱动特性或需要即时编译较新 PTX 的程序仍可能失败。因此编译成功与程序能在目标驱动上运行，应分别验证。[NVIDIA 小版本兼容说明](https://docs.nvidia.com/deploy/cuda-compatibility/latest/minor-version-compatibility.html)

**案例：Ubuntu 26.04、x86_64、Toolkit 13.3。** 用 `cat /etc/os-release` 和 `uname -m` 确认系统与架构。原生 Ubuntu 用 `ubuntu-drivers list` 查看适用驱动，需要安装推荐驱动时用 `sudo ubuntu-drivers install`，重启后用 `nvidia-smi` 检查。WSL 2 的 GPU 驱动由 Windows 主机提供。[Ubuntu 驱动说明](https://documentation.ubuntu.com/server/how-to/graphics/install-nvidia-drivers/) · [CUDA Linux 安装手册](https://docs.nvidia.com/cuda/archive/13.3.0/cuda-installation-guide-linux/index.html)

```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2604/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt update
sudo apt install cuda-toolkit-13-3
/usr/local/cuda-13.3/bin/nvcc --version
```

`wget URL` 下载文件到当前目录。`dpkg -i 文件.deb` 安装本地软件包，这里引入 NVIDIA 源的签名配置。`apt update` 刷新索引，`apt install 包名` 安装指定版本的工具链。需要让交互式 Bash 优先使用它时，在 `~/.bashrc` 写入 `export PATH="/usr/local/cuda-13.3/bin:$PATH"`，执行 `source ~/.bashrc` 并重新检查命令路径。[NVIDIA Ubuntu 26.04 软件源](https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2604/x86_64/)

## 安装失败时，先辨认哪一步出了错

| 案例中的现象 | 原因与处理 |
| --- | --- |
| 在系统 Python 中用 pip 安装 uv 报 `externally-managed-environment` | Ubuntu 将系统解释器标记为由发行版管理。可独立安装 uv，再在虚拟环境里装项目依赖。 |
| Python 3.14 安装 SGLang 0.5.10.post1，最后报 `can't find Rust compiler` | 对话里的依赖 `outlines-core==0.1.26` 缺少匹配该平台和解释器的 wheel，安装器转为源码构建；改用有预编译包的 Python 3.12 环境可绕开此构建。用日志中首先导致中断的构建步骤定位。 |

复习当时案例的安装命令：

```bash
wget -qO- https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python --prerelease=allow 'sglang==0.5.10.post1'
source .venv/bin/activate
```

`wget -qO- URL | sh` 静默下载（`-q`），把脚本写到标准输出（`-O-`），交给 `sh` 执行。`uv venv --python 版本 目录` 选择解释器创建环境；`uv pip install --python 解释器 软件包` 明确指定安装位置。`--prerelease=allow` 允许预发布依赖，`==` 固定案例版本。项目依赖通常在 `.venv/lib/python3.12/site-packages/`，uv 下载缓存可用 `uv cache dir` 查询，托管解释器的位置用 `uv python dir` 查询，Hugging Face 模型默认缓存在 `~/.cache/huggingface/hub/`。[uv 安装](https://docs.astral.sh/uv/getting-started/installation/) · [uv 缓存](https://docs.astral.sh/uv/concepts/cache/) · [该依赖的发布文件](https://pypi.org/project/outlines-core/0.1.26/#files)

## 服务就绪了吗？哪套权重在回答？

`Using model weights format ['*.safetensors']` 表示选定了权重格式；该版本的 `Load weight end` 表示加载结束。单进程任务中 Gloo 的实际与预期对端数均为 0 属正常现象。另开终端验证 HTTP 服务：

| 目的与命令 | 命令格式 | 参数与结果 |
| --- | --- | --- |
| 查健康状态：`curl -i http://127.0.0.1:30000/health` | `curl -i URL` | `-i` 同时显示状态行、响应头和正文；HTTP 200 表示这次检查成功。 |
| 查服务公布的模型：`curl -sS http://127.0.0.1:30000/v1/models` | `curl -sS URL` | `-s` 隐藏进度，`-S` 保留错误信息。在响应的 `data` 列表中找模型 `id`。 |

**实际观察**：该次单模型部署加载 4B 权重，即使请求填写 0.6B 的名字，也仍返回了结果。**通用用法**：启动参数 `--model-path` 选择服务加载的权重；请求的 `model` 填服务公布的 ID。多模型网关可以据此路由，服务也可能拒绝未知 ID。[该版本聊天接口实现](https://github.com/sgl-project/sglang/blob/v0.5.10.post1/python/sglang/srt/entrypoints/openai/serving_chat.py)
