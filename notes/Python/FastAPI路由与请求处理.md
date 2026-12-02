# FastAPI 路由与请求处理

启动后端时先登记“哪种方法、哪个路径、哪段代码”。浏览器或客户端发来匹配的请求时，服务器才执行处理函数并返回响应。

## 从一条 POST 路由看请求流程

将下面代码保存为 `main.py`。模型服务中的 `@app.post("/v1/chat/completions")` 也使用这套注册机制。[FastAPI 入门](https://fastapi.tiangolo.com/tutorial/first-steps/)

```python
from fastapi import FastAPI

app = FastAPI()

@app.post("/hello")
def hello():
    return {"message": "hello"}
```

1. **导入模块**时，装饰器把 `POST /hello` 和处理函数 `hello` 关联起来。
2. **请求到达**时，Uvicorn 通过 ASGI 接口调用应用。FastAPI 匹配路由，按声明校验输入并调用函数。
3. **返回响应**时，示例中的字典被序列化为 JSON。

## 在 Ubuntu 上验证路由

在已激活的虚拟环境和 `main.py` 所在的目录操作。

| 功能与命令 | 命令格式 | 参数与读法 |
| --- | --- | --- |
| 安装依赖：`python -m pip install fastapi uvicorn` | `python -m pip install 包名...` | `-m` 用当前解释器执行 pip。 |
| 启动开发服务：`python -m uvicorn main:app --reload` | `python -m uvicorn 模块:对象 [选项]` | `main:app` 指 `main.py` 中的 `app`；`--reload` 在文件变更后重启。 |
| 另开终端发送请求：`curl -X POST http://127.0.0.1:8000/hello` | `curl -X 方法 URL` | `-X POST` 选用已登记的 HTTP 方法，预期响应为 `{"message":"hello"}`。 |

## Flask 装饰器如何读取当前请求

Flask 示例中的 `from flask import request` 引入的是当前请求的代理对象。在包装函数处理具体请求时，才可以读取 `request.authorization`。鉴权失败时，包装函数直接返回错误响应或抛出异常；鉴权通过后才调用原处理函数。这个执行时机与[函数装饰器](函数与类装饰器.md)的包装逻辑一致。
