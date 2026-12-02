# Python：定位解释器，读懂类装饰器

## 为什么装过 Python 3.12，终端仍显示 3.14

在 Ubuntu 云主机上，三件事可以同时成立：系统的 `python3` 指向 3.14，uv 管理着一份 3.12，某个项目的虚拟环境使用 3.12。激活脚本只改变当前 shell 的命令搜索环境。重新 SSH 登录后，用项目解释器的绝对路径可以直接验证环境是否还在。

| 要完成的事与命令示例 | 命令格式 | 参数与判断 |
| --- | --- | --- |
| 找出当前解释器：`type -a python3` 和 `python3 -c 'import sys; print(sys.executable, sys.version)'` | `type -a 命令`、`解释器 -c '代码'` | `-a` 列出 shell 的候选项，`-c` 执行代码，输出能区分路径、版本。 |
| 找到已安装的 3.12：`uv python list 3.12 --only-installed` | `uv python list [版本] [选项]` | `--only-installed` 只列当前可找到的已安装解释器。 |
| 用已知版本创建项目环境：`python3.12 -m venv .venv` | `解释器 -m venv 目录` | `-m venv` 运行该解释器的标准库模块，基础解释器要已安装。 |
| 让 uv 选择版本：`uv venv --python 3.12 .venv` | `uv venv --python 版本 目录` | uv 优先找可用的匹配版本；启用自动下载时，缺少该版本就下载。 |
| 激活并检查：`source .venv/bin/activate`、`python --version` | `source 环境目录/bin/activate` | 在当前 shell 调整 PATH；直接运行 `.venv/bin/python --version` 也能验证。 |
| 为 Triton 实验安装绘图依赖：`uv pip install --python .venv/bin/python matplotlib pandas` | `uv pip install --python 解释器 包名...` | `--python` 锁定要写入的环境。可用 `.venv/bin/python -c 'import matplotlib; print(matplotlib.__file__)'` 检查位置。 |

**当时的观察。** 报错中曾出现 `lib/python3.12/site-packages`，说明产生那份日志的进程使用 3.12 环境。后来另一个 shell 的 `python3 --version` 显示 3.14。要确认同一台机器现在仍有哪些解释器，应在该机运行上面的命令。两种建环境方式都能提供隔离的包目录，同一份基础 Python 可以供多个项目使用。[uv 的解释器管理](https://docs.astral.sh/uv/concepts/python-versions/) · [Python venv](https://docs.python.org/3/library/venv.html)

## 装饰发生在什么时候

读到 `@decorate` 时，把它展开成 `名称 = decorate(原对象)`。函数或类的定义每执行一次，就应用一次装饰器。之后调用名字时会执行什么，取决于名字现在绑定的对象。

```python
from dataclasses import dataclass, field

schedulers = {}

def register(cls):
    schedulers["decode"] = cls
    return cls

@register
@dataclass
class DecodeManager:
    running: set = field(default_factory=set)

    @property
    def runnable(self):
        return bool(self.running)

assert schedulers["decode"] is DecodeManager
a, b = DecodeManager(), DecodeManager()
a.running.add("request-1")
assert a.runnable and not b.runnable
```

1. 执行类体时，`property` 把方法变成描述符，实例以后访问 `a.runnable` 才执行 getter。
2. 类对象创建后，先应用紧邻类的 `dataclass` 生成初始化等方法，再调用 `register` 把类对象放入字典。这时还没有 `DecodeManager` 实例。
3. 实例化时，`default_factory=set` 为每个实例创建独立集合。若装饰器改为返回带 `__call__` 的包装对象，此后调用名字会先进入包装对象，可在每次创建原类实例时计数。

Triton 的 `@perf_report(config)` 多了一步：先用配置创建装饰器，再用它包装基准函数。定义结束后才可以在返回对象上调用 `.run()`。[逐行 Softmax 与基准测试](triton-softmax.md)
