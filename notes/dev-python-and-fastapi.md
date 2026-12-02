# Python 装饰器、HTTP 路由与开发环境

## 读到 `@...` 时，先拆开定义和调用

如果多个函数都要按条件运行，可以把共同判断写在包装函数里。下面的 `run_if` 是装饰器工厂，先接收判断规则；它返回的 `decorate` 在定义 `add` 时接收原函数；以后调用 `add` 才执行 `wrapper`。

```python
from functools import wraps

def run_if(allowed):
    def decorate(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            if allowed():
                return func(*args, **kwargs)
            return None
        return wrapper
    return decorate

enabled = True

@run_if(lambda: enabled)
def add(x, y):
    return x + y

assert add(2, y=3) == 5
enabled = False
assert add(2, y=3) is None
assert add.__name__ == "add"
```

- 把定义处展开是 `add = run_if(lambda: enabled)(add)`。传入布尔值会保留定义时的值；传入判断函数并在包装器里调用，则每次重新取值。写 `if allowed` 只会检查函数对象本身的真值。
- 定义处的 `*args, **kwargs` 把位置参数和关键字参数分别收集成元组、字典；调用处的星号把它们展开。用 `return func(...)` 把原函数的结果传回调用者。
- `@wraps(func)` 等价于把 `wrapper` 传入 `wraps(func)` 产生的装饰器。它复制函数名称、文档字符串等元数据，并设置 `__wrapped__` 指向原函数。[Python 标准库](https://docs.python.org/3/library/functools.html#functools.wraps)
- Python 3 中，`class Logger:`、`class Logger():`、`class Logger(object):` 都定义直接继承 `object` 的类。用类实现装饰器时，`logger = Logger(...)` 创建实例并初始化配置，`logger(func)` 调用实例的 `__call__`，再调用其返回的包装函数才会执行实际工作。跨方法保留日志路径用 `self.logfile`，调用当前实例的方法用 `self.notify()`。

| 函数签名 | 作用 | 所需模块 |
| --- | --- | --- |
| `wraps(wrapped, assigned=WRAPPER_ASSIGNMENTS, updated=WRAPPER_UPDATES)` | 返回用于更新包装函数元数据的装饰器。 | `functools` |

## FastAPI 怎样把请求交给函数

导入应用模块时，`@app.post("/v1/chat/completions")` 将路径、HTTP 方法和处理函数关联起来。收到请求后，Uvicorn 按 ASGI 接口调用应用，由 FastAPI 匹配路由、校验输入并调用处理函数。[FastAPI 第一个应用](https://fastapi.tiangolo.com/tutorial/first-steps/)

最小的 `main.py`：

```python
from fastapi import FastAPI

app = FastAPI()

@app.post("/hello")
def hello():
    return {"message": "hello"}
```

| 目的与命令 | 命令格式 | 参数 |
| --- | --- | --- |
| 在已激活的虚拟环境中安装：`python -m pip install fastapi uvicorn` | `python -m pip install 包名 ...` | `-m` 用当前解释器运行 pip。 |
| 在文件所在目录启动：`python -m uvicorn main:app --reload` | `python -m uvicorn 模块名:对象名 [选项]` | `main:app` 指 `main.py` 里的 `app`，`--reload` 在开发时检测文件变更并重启。 |
| 在另一终端发送请求：`curl -X POST http://127.0.0.1:8000/hello` | `curl -X 方法 URL` | `-X POST` 指定 HTTP 方法，预期返回 `{"message":"hello"}`。 |

在 Flask 鉴权装饰器示例中，`from flask import request` 引入当前请求的代理对象。在包装函数执行时读取 `request.authorization`，认证失败时要返回错误响应或抛出异常，才能终止后面的处理函数。

## 解释器、pip 和编辑器各管什么

| 目的与命令 | 命令格式 | 参数与含义 |
| --- | --- | --- |
| 建环境后激活：`python3 -m venv .venv`，然后 `source .venv/bin/activate` | `解释器 -m venv 环境目录` | `-m venv` 运行标准库模块；激活脚本调整当前 shell 的命令搜索路径。 |
| 核对解释器与 pip：`python -c 'import sys; print(sys.executable)'`、`python -m pip --version` | `python -c '代码'`、`python -m pip --version` | `-c` 执行给定的代码；pip 输出包含安装位置。 |
| 升级当前环境里的 pip：`python -m pip install --upgrade pip` | `python -m pip install [-U] 包名` | 第一个 `pip` 是模块，最后一个是包名；`--upgrade` 或 `-U` 是开关。 |
| 对照 Windows 启动器的版本选择：`py -0p` | `py -0p`、`py -3.12 -m venv .venv` | `-0p` 列出解释器及路径，`-3.12` 指定 Python 3.12；Ubuntu 直接使用相应的解释器。 |

VS Code 中用 **Python: Select Interpreter** 选择项目环境。Pylance 为编辑器提供补全、跳转与诊断，底层用 Pyright 分析类型。实际导入包、执行程序的是所选解释器。使用 SSH 的终端也可以运行 Codex CLI；Linux 桌面客户端的支持范围可查官方安装页。[Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance) · [Linux 安装说明](https://learn.chatgpt.com/docs/linux/linux-app)

常见数据分析流程：pandas 按列清洗表格，NumPy 用多维数组做数值运算，Matplotlib 画图，scikit-learn 做分类、回归、聚类和评估。安装名是 `scikit-learn`，导入名是 `sklearn`。
