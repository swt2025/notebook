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

## 打印类型名称

| 函数签名 | 作用 | 所需头文件 |
| --- | --- | --- |
| `const char* std::type_info::name() const noexcept` | 返回由实现决定的类型名称字符串。 | `<typeinfo>` |

`typeid(x).name()` 在 GCC 上可能把 `int` 显示为 `i`。判断类型是否相同应直接比较两个 `typeid` 结果。关于 C++ 和 Python 检查类型的时机，见[静态类型与动态类型](../编译原理/静态类型与动态类型.md)。
