# 04 - 枚举（enum 与 enum class）

> 整理自 The Cherno C++ 系列：原第 10 节

## 核心概念

枚举（Enum）将一组相关的状态、选项或错误码（如日志级别 `Error`、`Warning`、`Info`）定义为**具名整数常量**。它能消除代码中的“魔法数字（Magic Numbers）”，同时让编译器在编译期限制合法取值范围。

## 关键语法与机制

### 1. 赋值与自动递增规则

- 未显式赋值时，首个枚举成员默认为 `0`，后续成员依次在前一项基础上 `+1`。
- 若显式指定某成员的值（如 `A = 5`），其后的未赋值成员从该值起递增（`B = 6`, `C = 7`）。

### 2. 指定底层存储类型（内存优化）

枚举底层默认通常是 `int`（4 字节）。C++11 起允许显式指定任意整型作为底层类型，以节省结构体内存或对齐二进制协议：

```cpp
enum class LogLevel : unsigned char { Error = 0, Warning, Info }; // 仅占 1 byte
```

### 3. 传统 `enum` vs 强类型 `enum class`（C++11）

- **传统 `enum`（无作用域枚举）**：枚举成员直接暴露在外层作用域，极易命名冲突；且可隐式转换为 `int`（导致无意义的跨枚举比较或算术运算）。将其放进类内可局部缓解命名污染，但无法阻止隐式转 `int`。
- **`enum class`（作用域枚举，现代 C++ 推荐）**：成员严格限定在枚举名作用域内（必须写作 `LogLevel::Warning`），且**禁止隐式转换为整数**，提供完整的类型安全。

## 精简示例

```cpp
#include <cstdint>
#include <iostream>

// 推荐：使用 enum class + 指定底层类型（1 字节）
enum class LogLevel : uint8_t {
    Error = 0,
    Warning, // 自动为 1
    Info     // 自动为 2
};

class Log {
private:
    LogLevel m_Level = LogLevel::Info;

public:
    void SetLevel(LogLevel level) { m_Level = level; }

    void Warn(const char* msg) const {
        if (m_Level >= LogLevel::Warning) // 同类型 enum class 可直接比较大小
            std::cout << "[WARNING]: " << msg << '\n';
    }

    void Error(const char* msg) const {
        if (m_Level >= LogLevel::Error)
            std::cout << "[ERROR]: " << msg << '\n';
    }
};

int main() {
    Log log;
    log.SetLevel(LogLevel::Warning);
    log.Warn("Low memory");
    log.Error("Disk full");

    // 显式转为整数（enum class 禁止隐式转换）
    int code = static_cast<int>(LogLevel::Warning);
    std::cout << "Level code: " << code << '\n';
    return 0;
}
```

## 对比与选型

| 特性 | 传统 `enum` | 强类型 `enum class`（C++11） |
| :--- | :--- | :--- |
| **作用域污染** | 成员暴露到外层，易重名冲突 | **严格限定作用域**（`Type::Name`） |
| **隐式转为 `int`** | 允许（易引发误用与意外比较） | **禁止**，必须显式 `static_cast` |
| **前置声明** | 仅指定底层类型时允许 | **原生支持**（默认底层即确定为 `int`） |
| **推荐场景** | 仅在 C API 互操作或位掩码便捷场景 | **现代 C++ 默认首选** |

## 避坑与面试要点

- **默认首选 `enum class`**：避免枚举值泄漏到全局或类命名空间，也防止把 `Color::Red` 与 `LogLevel::Error` 误作整数比较。
- **利用前置声明解耦头文件**：`enum class LogLevel : uint8_t;` 可在头文件中前置声明而无需暴露所有枚举项，降低修改枚举时的全量重编译成本。
- **底层转换写法**：需要输出或序列化 `enum class` 时用 `static_cast<uint8_t>(e)`（C++23 起可用 `std::to_underlying(e)` 自动推导出底层类型）。
- **C++20 `using enum` 简化冗长前缀**：在 `switch` 内写 `using enum LogLevel;` 后，各 `case` 可直接写 `Error:` / `Warning:`，兼顾安全与简洁。
