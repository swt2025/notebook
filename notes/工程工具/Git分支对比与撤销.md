# Git 分支对比与撤销

要判断“本地是否与 GitHub 一致”，先更新远程跟踪分支，再查两个问题：双方是否指向同一提交？工作区是否还有未提交的文件？

## 新电脑接入仓库

```bash
sudo apt update && sudo apt install git
git clone https://github.com/swt2025/notebook.git
cd notebook
git remote -v
```

| 功能与命令 | 命令格式 | 参数与读法 |
| --- | --- | --- |
| 安装 Git · `sudo apt install git` | `sudo apt install 包名` | `apt update` 刷新软件包索引；`&&` 表示前一步成功才继续。用 `git --version` 核对安装。 |
| 克隆仓库 · `git clone` | `git clone 仓库地址 [目录]` | 省略目录时，使用仓库名；源地址记录为 `origin`。 |
| 确认远程 · `git remote -v` | `git remote [-v]` | `-v` 显示拉取和推送使用的地址。 |
| 设置本仓库的作者 · `git config user.name "Your Name"` | `git config [--global] 配置键 值` | 同样用 `git config user.email "you@example.com"` 设置邮箱；`--global` 设置用户级默认值。 |
| 查看提交里的作者 · `git log -1 --format='%an <%ae>'` | `git log -条数 --format='格式'` | `%an` 取作者名，`%ae` 取作者邮箱。 |

GitHub 通过提交里的邮箱关联作者，可以使用账号提供的 noreply 邮箱。推送权限由 HTTPS 或 SSH 认证的账号决定，修改本地作者配置只影响以后创建的提交。[GitHub 提交邮箱说明](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address)

## 读懂工作区、提交与上游

```bash
git fetch origin
git status -sb
git rev-list --left-right --count 'HEAD...@{u}'
git diff HEAD '@{u}'
```

| 功能与命令 | 命令格式 | 参数与读法 |
| --- | --- | --- |
| 更新远程记录 · `git fetch origin` | `git fetch [远程名]` | 更新 `origin/main` 等引用。Bash 中紧接着用 `echo $?` 检查退出码，0 表示成功；没有新提交时可以无输出。 |
| 看工作区 · `git status -sb` | `git status [-s] [-b]` | `-s` 用短格式，`-b` 显示当前分支和上游，`??` 表示未跟踪文件。 |
| 数独有提交 · `git rev-list` | `git rev-list --left-right --count '左...右'` | 以上例为准，左数为本地领先数，右数为本地落后数。`@{u}` 表示已配置的上游，可用 `git branch -vv` 查看。 |
| 比文件内容 · `git diff` | `git diff 左提交 右提交` | `git diff HEAD '@{u}'` 比较两次提交的内容；`git diff HEAD` 查看已跟踪文件相对当前提交的所有未提交改动。 |
| 获取并快进 · `git pull --ff-only` | `git pull --ff-only [远程名 分支名]` | fetch 后尝试快进；双方各自有新提交时停止。 |

**读数示例**　`0 2` 表示上游独有两次提交。若得到 `0 0`，但 `git status -sb` 仍列出文件改动，双方提交相同，工作区仍有变更。

## 看历史并选择撤销方式

| 功能与命令 | 命令格式 | 参数与读法 |
| --- | --- | --- |
| 看最近五次提交 · `git log -5 --oneline` | `git log [-条数] [--oneline] [--all] [--graph]` | `--oneline` 每次提交一行，`--all --graph` 显示各引用的历史关系。 |
| 查单次改动 · `git show HEAD` | `git show 提交号或引用` | `HEAD` 表示当前提交。 |
| 标记所读源码版本 · `git describe --tags --always --dirty` | `git describe [选项]` | `--tags` 也考虑轻量标签，`--always` 允许回退到短提交号，`--dirty` 标出已跟踪文件的本地修改。 |
| 撤销已共享的普通提交 · `git revert --no-edit HEAD` | `git revert [--no-edit] 提交号` | 新建一条反向提交，`--no-edit` 接受默认说明。检查后用 `git push` 同步。 |
| 丢弃未共享的末次提交 · `git reset --hard HEAD~1` | `git reset --hard 目标提交` | `HEAD~1` 指第一父提交。此操作同时重置分支、暂存区和已跟踪文件，先用 `git status -sb` 确认要丢弃的内容。 |
| 维护本地对象 · `git gc` | `git gc [选项]` | 整理对象存储。若 fetch 提示自动打包或不可达对象，仍用退出码判断 fetch 的结果。 |
