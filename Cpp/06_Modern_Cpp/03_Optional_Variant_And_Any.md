# 03 - C++17 optional / variant / any

> 整理自 The Cherno C++ 系列：原第 58、59、60 节

## 核心概念与三者对比

C++17 引入了三个标准库“词汇类型（Vocabulary Types）”，把原本靠魔数、`union` 或 `void*` 表达的数据状态正式纳入类型系统：

- **`std::optional<T>`**：表达“可能有一个 `T`，也可能没有值”。
- **`std::variant<Ts...>`**：表达“编译期固定类型集合中的某一种”（类型安全的现代 `union`）。
- **`std::any`**：表达“运行期可存几乎任意可拷贝类型”（类型擦除容器）。

| 维度 | `std::optional<T>` | `std::variant<A, B, ...>` | `std::any` |
| :--- | :--- | :--- | :--- |
| 头文件 | `<optional>` | `<variant>` | `<any>` |
| 语义 | 有值 / 无值（`std::nullopt`） | 已知类型集合中**多选一** | 开放类型集合（任意可拷贝类型） |
| 内存布局 | 栈上内联：`sizeof(T) + bool` | 栈上内联：`max(sizeof(Ts...)) + index` | 小对象栈上（SOO），大对象**堆分配** |
| 判状态 | `if (opt)` / `has_value()` | `holds_alternative<T>()` / `index()` | `has_value()` / `type()` |
| 安全取值 | `if (opt) *opt` / `value_or(def)` | `std::get_if<T>(&v)` / `std::visit` | `std::any_cast<T>(&a)`（返回指针） |
| 取错/空值行为 | `.value()` 抛 `bad_optional_access`；`*opt` 为 UB | `std::get<T>` 抛 `bad_variant_access` | `std::any_cast<T>(a)` 抛 `bad_any_cast` |
| 典型场景 | 文件读取、查找、可选配置 | 配置值、AST 节点、状态机、错误返回 | 插件属性表、动态扩展槽（慎用） |

## `std::optional`：把“无值”写进类型

### 解决痛点

传统做法常返回 `""`、`-1` 或 `nullptr` 表示失败，但当空字符串或 `-1` 本身属于合法结果时，调用方无法区分“读取失败”与“合法空结果”。`std::optional` 强制调用方显式面对“无值”状态。

### 关键 API

- 构造与置空：`std::optional<int> x = 10;`、`return std::nullopt;`（或 `return {};`）
- 检查与取值：`if (opt)` 判断是否有值；`opt.value_or(defaultVal)` 无值时直接回退默认值；确认有值后可用 `*opt` 或 `opt.value()`。

### 精简示例

```cpp
#include <fstream>
#include <iostream>
#include <optional>
#include <sstream>
#include <string>

std::optional<std::string> ReadFileAsString(const std::string& path)
{
    std::ifstream file(path);
    if (!file)
        return std::nullopt;  // 明确区分“打开失败”与“文件存在但为空”

    std::stringstream ss;
    ss << file.rdbuf();
    return ss.str();
}

int main()
{
    auto contents = ReadFileAsString("data.txt");

    if (contents)
        std::cout << *contents << '\n';
    else
        std::cout << "Read failed.\n";

    // 无值时自动回退默认值
    std::string text = contents.value_or("Default content");
    std::cout << text << '\n';
}
```

## `std::variant`：类型安全的现代 `union`

### 解决痛点

传统 `union` 不记录当前活动类型，且管理 `std::string` 等非平凡类型极易出错；手写 `struct { int i; string s; int tag; }` 又浪费空间且需手动维护标签。`std::variant` 同一时刻只保存一种类型、自动管理构造/析构，并在运行期追踪活动类型下标（`index()`）。

### 关键 API

- **`std::get<T>(v)`**：确信当前是 `T` 时直接取值，类型不匹配抛出 `std::bad_variant_access`。
- **`std::get_if<T>(&v)`**：推荐的安全取值方式，匹配返回 `T*`，否则返回 `nullptr`（不抛异常）。
- **`std::holds_alternative<T>(v)`**：查询当前是否存储 `T`。
- **`std::visit(visitor, v)`**：按当前活动类型自动分发逻辑，配合泛型 Lambda 与 `if constexpr` 实现编译期类型分支。

### 精简示例

```cpp
#include <iostream>
#include <string>
#include <type_traits>
#include <variant>

using ConfigValue = std::variant<int, std::string, bool>;

void PrintConfig(const ConfigValue& data)
{
    std::visit([](const auto& val) {
        using T = std::decay_t<decltype(val)>;
        if constexpr (std::is_same_v<T, int>)
            std::cout << "int: " << val << '\n';
        else if constexpr (std::is_same_v<T, std::string>)
            std::cout << "string: " << val << '\n';
        else if constexpr (std::is_same_v<T, bool>)
            std::cout << "bool: " << std::boolalpha << val << '\n';
    }, data);
}

int main()
{
    ConfigValue data = 42;             // index() == 0
    data = std::string("C++17");       // 析构 int，切换为 string，index() == 1
    PrintConfig(data);

    // 不抛异常的安全读取
    if (const auto* s = std::get_if<std::string>(&data))
        std::cout << "get_if: " << *s << '\n';
}
```

## `std::any`：类型擦除容器（一笔带过）

`std::any` 可在单个变量中保存任意**可拷贝构造**类型，比 `void*` 安全（自动管理对象生命周期并携带 RTTI 校验），适合极少数类型完全开放的属性系统（如 `std::unordered_map<std::string, std::any>`）：

```cpp
#include <any>
#include <iostream>
#include <string>

std::any data = std::string("Player");
if (const auto* s = std::any_cast<std::string>(&data))  // 指针形式不抛异常
    std::cout << *s << '\n';
data.reset();  // 清空，has_value() 变为 false
```

代价显著：**类型错误推迟到运行期**、大对象触发**堆分配**、无法像 `std::variant` 那样用 `std::visit` 穷举分发——已知类型集合时一律优先选 `std::variant`。

## 避坑与面试要点

1. **选型优先级**：普通具体类型 > `std::optional`（有无值）> `std::variant`（固定类型集）> `std::any`（开放类型擦除）。
2. **`std::optional` 的限制**：解引用前必须检查（`*opt` 无值时是 UB）；标准库不支持 `std::optional<T&>`（需要可选引用时改用裸指针 `T*` 或 `std::reference_wrapper<T>`）；表达丰富错误信息时应选 `std::variant<T, Error>` 或 C++23 `std::expected`。
3. **`std::variant` 默认构造第一个类型**：`std::variant<A, B> v;` 会默认构造 `A`；若 `A` 没有默认构造函数，需把 `std::monostate` 放在首位占位。
4. **`std::get<T>` 与 `std::any_cast<T>` 不是类型转换**：二者只做严格类型提取，不会把内部存的 `std::string("123")` 转成 `int`，也不会自动把 `float` 转成 `double`。
5. **警惕 `std::variant<bool, std::string>` 字面量陷阱**：在 C++17 早期标准中 `"abc"`（`const char*`）可能隐式转换为 `bool` 而非 `std::string`（C++20 / DR 已修复），赋值字符串建议显式写 `std::string("abc")` 或 `"abc"s`。
