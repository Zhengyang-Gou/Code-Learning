# 01 - auto 类型推导

> 整理自 The Cherno C++ 系列：原第 38 节

## 核心概念

`auto` 让编译器在**编译期**根据初始化表达式自动推导变量类型。

- **不是动态类型 / 弱类型**：变量依然拥有确定的静态类型，推导完成后不可改变，只是省去手写类型名。
- **必须初始化**：`auto x;` 无法通过编译，因为编译器缺少推导依据。
- **核心判断标准**：使用 `auto` 的目的不是“少敲几个字符”，而是**消除类型噪音、提升可读性**。

## 关键语法与 `const` / `&` 脱落陷阱

### 基本推导

```cpp
auto a = 5;                       // int
auto b = 5.5f;                    // float
auto s1 = "Cherno";               // const char*（注意不是 std::string）
auto s2 = std::string("Cherno");  // std::string
```

### `const` 与 `&` 脱落陷阱（重点）

`auto` 默认按**值**推导，会自动剥离初始化表达式的**引用 `&`** 和**顶层 `const`**，极易在不经意间触发深拷贝：

```cpp
std::string name = "Cherno";
const std::string& cref = name;

auto copy = cref;          // 推导为 std::string！丢掉了 const 和 &，触发深拷贝
const auto& ref = cref;    // 推导为 const std::string&，零拷贝、只读
auto& mref = name;         // 推导为 std::string&，零拷贝、可修改

const int* ptr = &a;
auto p1 = ptr;             // const int*（底层 const 保留，顶层指针本身非 const）
const auto* p2 = ptr;      // const int*（显式标出指针语义更清晰）
```

> 经验法则：在范围 `for` 循环或接收函数返回引用时，只读遍历默认写 `const auto&`，需要原地修改写 `auto&`，明确需要副本时才写 `auto`。

## 精简示例

```cpp
#include <iostream>
#include <string>
#include <vector>

int main()
{
    std::vector<std::string> names = { "Cherno", "Modern", "Cpp" };

    // 推荐：替代冗长的 std::vector<std::string>::const_iterator
    for (auto it = names.cbegin(); it != names.cend(); ++it)
    {
        std::cout << *it << '\n';
    }

    // 推荐：const auto& 避免每次迭代拷贝 std::string
    for (const auto& name : names)
    {
        std::cout << name << '\n';
    }

    // 不推荐：若 GetValue() 语义模糊，auto 会隐藏关键类型信息
    // auto value = GetValue();
}
```

## 适用场景与选型

| 场景 | 推荐写法 | 原因 |
| :--- | :--- | :--- |
| 迭代器、模板结果、Lambda 对象 | `auto` | 原类型极长或不可拼写，显著降噪 |
| 右侧已显式写出类型（如 `make_unique` / `static_cast`） | `auto` | 避免左右两侧重复书写同一类型名 |
| `int` / `float` / `bool` 等基础类型 | 显式类型 | 显式声明更直观，用 `auto` 收益低 |
| 返回类型不直观的业务函数调用 | 显式类型 | 保留类型语义，降低阅读与维护成本 |

## 避坑与面试要点

1. **顶层 `const` 与引用脱落**：单独写 `auto` 永远推导出非引用值类型，遍历容器忘记加 `&`（如 `for (auto s : vec)`）会导致逐元素拷贝。
2. **字符串字面量陷阱**：`auto s = "hello";` 推导为 `const char*` 而非 `std::string`；如需 `std::string`，应显式构造或使用 C++14 字面量 `"hello"s`。
3. **指针的底层 `const` 会保留**：对 `const T*` 使用 `auto` 会保留指向内容的 `const`，但 `T* const` 的顶层 `const` 会脱落。
4. **花括号初始化差异**：C++17 起 `auto x{1};` 推导为 `int`，而 `auto x = {1};` 推导为 `std::initializer_list<int>`，避免混用。
5. **不可用于未初始化变量**：`auto` 依赖右侧表达式；且 C++11/14/17 中不能直接作普通函数形参（C++20 起才作为简写函数模板支持）。
