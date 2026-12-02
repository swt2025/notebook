# Codex 项目指令与配置

要让新聊天继续按照约定格式写笔记，把约定写进仓库的 `AGENTS.md`。模型、沙箱和 MCP 服务由运行配置管理。

## 按用途选文件

| 要保存什么 | 用户级默认位置 | 项目级位置 |
| --- | --- | --- |
| 写作和工作约定 | `~/.codex/AGENTS.md` | `AGENTS.md` |
| 运行设置 | `~/.codex/config.toml` | `.codex/config.toml` |
| 可复用的任务流程 | `~/.agents/skills/<名称>/SKILL.md` | `.agents/skills/<名称>/SKILL.md` |

`~` 表示用户主目录，可通过 `CODEX_HOME` 指定 Codex 用户配置目录。项目级运行配置的加载取决于项目信任状态。[配置层级](https://learn.chatgpt.com/docs/config-file/config-basic)

## 哪一层指令会生效

假设仓库根目录为 `repo/`，启动位置为 `repo/src/parser/`。查找顺序依次为用户级、`repo/`、`repo/src/`、`repo/src/parser/`。

- 每层最多选一份非空指令文件，先查 `AGENTS.override.md`，随后查 `AGENTS.md`。项目层还可以配置备用文件名。
- 同一路径上的指令层层叠加，冲突时越接近当前目录的指令优先。`repo/tests/` 是旁支，位于本次查找路径之外。
- 在本仓库，[AGENTS.md](../../AGENTS.md) 保存归档规则，[README.md](../../README.md) 提供主题导航。普通 README 通常按任务读取，也可以显式配置为备用指令文件。[指令发现规则](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

在 SSH 会话中使用 Codex CLI 时，以远程主机上的工作目录和用户配置为准。使用 Linux 桌面客户端时，可按对应发行版查安装方式。[Linux 客户端安装说明](https://learn.chatgpt.com/docs/linux/linux-app)
