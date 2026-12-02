# Ubuntu 进程与终端排查

远程服务没有输出时，先确认当前 shell 的环境，再找服务进程和子进程，最后观察内存。下面以在 Ubuntu 上运行 MiniSGLang 为例。

## 查路径、变量与源码

| 功能与命令 | 命令格式 | 参数与读法 |
| --- | --- | --- |
| 查命令来源 · `command -v rg` | `command -v 名称` | 显示当前 shell 如何解析该名称，能识别内置命令和别名；`which` 主要查可执行文件。Ubuntu 中 `rg` 的软件包名为 `ripgrep`。 |
| 查模型下载端点 · `printenv HF_ENDPOINT` | `printenv 变量名` | 用 `export 名称=值` 让子进程继承变量；`echo "$HF_ENDPOINT"` 显示当前 shell 展开的值。 |
| 从源码找消息定义 · `rg -n 'TokenizeMsg\|AbortMsg' python/minisgl` | `rg [选项] '正则' 目录` | `-n` 显示行号，正则中的竖线表示“或”。在 VS Code 可用 Ctrl+Shift+F 跨文件搜索，再用 Format Document 格式化当前文件。 |

## 找服务进程与子进程

```bash
ps aux | grep '[m]inisgl'
ps -o pid,ppid,args --ppid 12345
```

| 功能与命令 | 命令格式 | 参数与读法 |
| --- | --- | --- |
| 按名称找进程 · `ps aux` 配合 `grep` | `ps aux`，再将输出通过管道交给 `grep '模式'` | `a` 扩展到其他用户，`u` 显示用户和资源占用，`x` 包含无控制终端的进程；`[m]inisgl` 避免匹配 grep 自己。 |
| 查直接子进程 · `ps --ppid 12345` | `ps -o 列名列表 --ppid 父PID` | 将 12345 换成查到的主进程 PID。`pid,ppid,args` 显示进程号、父进程号和命令行。有些 Python 子进程仅显示为 `spawn_main`。 |
| 请求进程退出 · `kill 12345` | `kill [-信号] PID` | 默认发送 `SIGTERM`；`-KILL` 或 `-9` 会强制结束。前台运行时可在原终端按 Ctrl+C。 |

## 观察系统内存

```bash
watch -n 1 free -h
```

格式为 `watch -n 秒数 free [-h]`。`-n 1` 表示每秒刷新，`-h` 以便于阅读的单位显示 RAM 和 Swap，Ctrl+C 退出。估计还有多少内存可供新进程使用，读 `Mem:` 行的 **available**，它计入了部分可回收缓存。GPU 显存需要用 GPU 工具单独查看。
