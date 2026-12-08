# 用 typeid 查询类型与用 decltype 声明变量

Python 可以用 `type(x)` 查看对象类型。在 C++ 中，判断 `x` 的类型可以用 `typeid`，想用同一类型再声明一个变量则用 `decltype`。

## 比较类型和复用类型

| 目的 | 写法 | 所需头文件 |
| --- | --- | --- |
| 查询或比较类型信息 | `typeid(x) == typeid(int)` | `<typeinfo>`，用于 `std::type_info` |
| 用变量 `x` 的声明类型定义 `y` | `decltype(x) y = 10;` | 无，`decltype` 是 C++11 关键字 |

```cpp
#include <iostream>
#include <typeinfo>

int main() {
    int x = 42;
    decltype(x) y = 10;  // 相当于 int y = 10;
    std::cout << std::boolalpha << (typeid(y) == typeid(int)) << '\n';  // true
}
```

## 容器类型与元素类型

给定 `std::vector<float> v`（头文件 `<vector>`），`using V = decltype(v);` 使 `V` 代表整个容器类型，`V::value_type` 才是元素类型 `float`。换成 `std::vector<int>`，容器本身的类型也随之改变。

PyTorch 中，两个普通张量的 `type(x)` 都可以是 `torch.Tensor`，其 `x.dtype` 可以分别是 `torch.float32` 和 `torch.int64`。从“对象是什么类型”看，Python 的 `type(x)` 和 C++ 的 `typeid(x)` 用途相近。若通过多态基类引用查询，`typeid(x)` 可以反映所引用对象的动态类型。参见[张量创建、类型与设备](../PyTorch/张量创建、类型与设备.md)。

## 打印类型名称

| 函数签名 | 作用 | 所需头文件 |
| --- | --- | --- |
| `const char* std::type_info::name() const noexcept` | 返回由实现决定的类型名称字符串。 | `<typeinfo>` |

`typeid(x).name()` 在 GCC 上可能把 `int` 显示为 `i`。判断类型是否相同应直接比较两个 `typeid` 结果。关于 C++ 和 Python 检查类型的时机，见[静态类型与动态类型](../编译原理/静态类型与动态类型.md)。
