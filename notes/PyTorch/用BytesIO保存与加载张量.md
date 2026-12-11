# 用 BytesIO 保存与加载张量

怎样在内存中保存一个含有张量的字典，再用 `torch.load` 读回来？把 `io.BytesIO()` 当作二进制文件使用，写完后先把读写位置移回开头。

## 写入后为什么要回到开头

`io` 是 Python 标准库的输入输出模块。`io.BytesIO` 是类，加上括号的 `io.BytesIO()` 才会创建一个初始为空、可随写入增长的内存缓冲区。`buffer` 是给这个实例起的变量名。

```python
import io
import torch

buffer = io.BytesIO()
torch.save({"lengths": torch.tensor([2, 4])}, buffer)
buffer.seek(0)
loaded = torch.load(buffer, map_location="cpu", weights_only=True)
print(list(loaded), loaded["lengths"].tolist())  # ['lengths'] [2, 4]
```

读写共用一个游标。`buffer.tell()` 返回游标相对开头的字节偏移量。刚写完时游标停在末尾，此处调用 `buffer.read()` 得到空字节串 `b''`。`buffer.seek(0)` 只移动游标，保留已写入的内容，让加载从第一个字节开始。

## 保存和加载时的参数

- **保存。** `pickle_module` 选择序列化 Python 对象所用的模块，默认是标准库 `pickle`。`pickle_protocol` 选择写入时使用的 pickle 编码协议版本，`torch.save` 默认使用 `2`。在默认保存格式中，字典的键、对象结构和重建张量所需的信息由 pickle 记录，张量底层的数值数据由 PyTorch 单独存储。[PyTorch 序列化格式](https://docs.pytorch.org/docs/stable/notes/serialization.html#serialized-file-format-for-torch-save)
- **加载。** `map_location="cpu"` 把张量加载到 CPU。`weights_only=True` 限制反序列化时允许重建的对象类型，支持示例中的字典、字符串键和张量。`list(loaded)` 列出字典的键，`loaded["lengths"].tolist()` 把张量中的值转成 Python 列表。[torch.load 文档](https://docs.pytorch.org/docs/stable/generated/torch.load.html)

加载后可用张量的 `.device` 和 `.dtype` 查看所在设备及元素类型，见[张量创建、类型与设备](张量创建、类型与设备.md)。
