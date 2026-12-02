# 在 Ubuntu 上接入 GitHub，核对历史与远程状态

## 新电脑第一次打开仓库

| 要做的事与命令 | 命令格式 | 参数与结果 |
| --- | --- | --- |
| 安装 Git：`sudo apt update && sudo apt install git` | `sudo apt install 软件包名` | `update` 刷新软件包索引，成功后 `&&` 才执行安装。用 `git --version` 检查。 |
| 克隆本笔记仓库：`git clone https://github.com/swt2025/notebook.git`，随后 `cd notebook` | `git clone 仓库地址 [目录]` | 默认以仓库名创建目录，下载提交历史并把源地址记为 `origin`。 |
| 核对远程：`git remote -v` | `git remote [-v]` | `-v` 显示用于获取与推送的地址。 |
| 设置提交作者：`git config user.name "Your Name"` 和 `git config user.email "you@example.com"` | `git config [--global] 配置键 值` | 将示例值替换为本人姓名和 GitHub 已验证邮箱或账号提供的 noreply 邮箱；默认只影响当前仓库，`--global` 设置该用户的默认值。 |
| 核对提交作者：`git log -1 --format='%an <%ae>'` | `git log -条数 --format='格式'` | `%an` 和 `%ae` 分别取提交保存的作者姓名和邮箱。 |

GitHub 按提交里的作者邮箱关联贡献。向远程写入还需要推送所使用的 HTTPS 凭据或 SSH 密钥对应的账号拥有写权限。修改本地姓名或邮箱只影响之后的新提交。[GitHub 关于提交邮箱的说明](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address)

## 判断本地和远程是否一致

先在仓库目录运行 `git fetch origin`，更新本地保存的远程分支位置，然后依次检查提交、文件内容和工作区。

| 要做的事与命令 | 命令格式 | 参数与结果 |
| --- | --- | --- |
| 获取远程更新：`git fetch origin` | `git fetch [远程名]` | 更新远程跟踪引用。没有新引用变化时可能没有输出；在 Bash 中紧接着用 `echo $?` 查看退出状态，0 表示命令成功。 |
| 查看分支和改动：`git status -sb` | `git status [-s] [-b]` | `-s` 用短格式，`-b` 显示分支及上游；`??` 表示未跟踪文件。 |
| 数独有提交：`git rev-list --left-right --count 'HEAD...@{u}'` | `git rev-list --left-right --count '左引用...右引用'` | 左数是仅本地有的提交，右数是仅上游有的提交；两者均为 0 表示两个提交位置一致。`@{u}` 要求当前分支设有上游，可用 `git branch -vv` 查看。 |
| 比较已提交的文件：`git diff HEAD '@{u}'` | `git diff 左提交 右提交` | 显示两个提交快照的内容差异；用 `git diff HEAD` 对比本地已跟踪文件相对 HEAD 的所有未提交修改，未跟踪文件另看 `git status -sb`。 |
| 仅允许快进同步：`git pull --ff-only` | `git pull --ff-only [远程名 分支名]` | 本地分支只落后时向前移动；两边有分叉时命令停止，可先检查双方独有提交。 |

**读数示例**：`0 2` 表示本地缺上游的两次提交。如果计数为 `0 0` 但 `git status -sb` 仍列出修改，分支指向同一提交，本地工作区还有改动。

## 看历史与撤销

| 要做的事与命令 | 命令格式 | 参数与结果 |
| --- | --- | --- |
| 查看历史：`git log -5 --oneline` | `git log [-条数] [--oneline] [--all] [--graph]` | `-5` 显示最近五个提交，`--oneline` 每提交一行；`--all --graph` 可画出本地已获取的各引用的提交关系。 |
| 查看一次提交：`git show HEAD` | `git show 提交号或引用` | `HEAD` 表示当前提交，输出含提交说明与变更。 |
| 撤销已共享的普通提交：`git revert --no-edit HEAD` | `git revert [--no-edit] 提交号` | 创建一次相反变更，保留原有历史；`--no-edit` 使用默认说明。 |
| 放弃最后一个未推送提交及已跟踪改动：`git reset --hard HEAD~1` | `git reset --hard 目标提交` | `HEAD~1` 取第一父提交；分支、暂存区和工作区一起回到目标状态。只在确实要丢弃这些更改时使用。 |
| 整理本地对象库：`git gc` | `git gc [选项]` | 压缩和维护本地 Git 对象。远程状态由 `fetch` 更新。 |
