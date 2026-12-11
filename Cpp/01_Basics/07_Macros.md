# 07 - 宏与条件编译

> 整理自 The Cherno C++ 系列：原第 37 节

## 核心概念

宏（Macro）工作在**预处理阶段（Preprocessing）**，早于真正的 C++ 编译与模板实例化。它的本质不是执行代码，而是**对源码执行纯文本查找与替换**——编译器根本看不到宏名，看到的只是展开后的最终代码文本。

## 关键语法与机制

### 1. 宏的三种常见形式

- **对象宏**：`#define BUFFER_SIZE 1024`，用一段文本直接替换标识符。
- **函数宏**：`#define LOG(x) std::cout << (x) << '\n'`，带参数的文本模板替换（注意：它不是函数）。
- **多行宏**：行尾使用反斜杠 `\` 续行（`\` 后面不能有任何空格）；包含多条语句的函数宏应使用 `do { ... } while (0)` 包裹，防止展开后破坏调用方的 `if-else` 结构。

### 2. 条件编译（宏最核心的合理场景）

条件编译在编译前决定某段代码**是否送入编译器**，而非运行时 `if` 判断：

- **`#if` / `#elif` / `#else` / `#endif`**：按常量表达式求值（推荐配合 `0`/`1` 开关，如 `#if PR_DEBUG == 1`）。
- **`#ifdef NAME` / `#ifndef NAME`** 与 **`defined(NAME)`**：判断宏是否已被定义（支持组合条件 `#if defined(_WIN32) && !defined(NDEBUG)`）。
- **预定义宏**：编译器内置 `__FILE__`（当前文件名）、`__LINE__`（当前行号）、`__DATE__`、`__TIME__`，广泛用于日志定位、断言与内存追踪（C++20 可用类型安全的 `std::source_location` 替代）。

## 精简示例

```cpp
#include <iostream>

// 1. 合理用途：条件编译 + 预定义宏（Debug 输出定位日志，Release 零开销彻底剔除）
#define PR_DEBUG 1

#if PR_DEBUG == 1
    #define LOG(x) do { \
        std::cout << "[LOG] " << (x) << " @ " << __FILE__ << ":" << __LINE__ << '\n'; \
    } while (0)
#else
    #define LOG(x) do {} while (0)
#endif

// 2. 合理用途：跨平台编译分支
#if defined(_WIN32)
    constexpr const char* kPlatform = "Windows";
#elif defined(__APPLE__)
    constexpr const char* kPlatform = "macOS";
#else
    constexpr const char* kPlatform = "Linux/Other";
#endif

// 3. 现代 C++ 替代方案：用 constexpr 常量与模板函数取代宏常量/函数宏
constexpr int kMaxRetry = 3;

template <typename T>
constexpr T Square(T x) { return x * x; } // 有类型检查、无优先级与多次求值坑

int main() {
    int a = 3;
    LOG(kPlatform);
    std::cout << "Square(++a) = " << Square(++a) << ", a = " << a << '\n'; // 16, a=4
    return 0;
}
```

## 对比与选型

| 传统宏用法 | 现代 C++ 首选替代 | 替代原因 |
| :--- | :--- | :--- |
| `#define PI 3.14159` | `constexpr double kPi = 3.14159;` | 有明确类型、遵守作用域规则、调试器可见 |
| `#define SQUARE(x) ((x)*(x))` | `constexpr` / `inline` 函数或模板 | 避免参数多次求值副作用与运算符优先级坑 |
| `#define ERR_OK 0` | `enum class ErrorCode { Ok = 0 };` | 强类型安全，避免全局命名污染 |
| Debug 开关、跨平台适配、断言 | **保留宏**（条件编译 / 源码位置） | 预处理期彻底裁剪代码，当前语言机制仍不可完全替代 |

## 避坑与面试要点

- **能不用宏就不用宏**：宏没有类型检查、无视命名空间和类作用域、报错信息晦涩且难以单步调试，优先考虑 `constexpr`、`inline`、模板与 `enum class`。
- **运算符优先级陷阱**：`#define SQUARE(x) x * x` 遇到 `SQUARE(1 + 2)` 会展开为 `1 + 2 * 1 + 2`（得 `5` 而非 `9`）；编写函数宏时每个参数及整体都必须加括号 `((x) * (x))`。
- **参数多次求值副作用**：即便加满括号，`#define SQUARE(x) ((x) * (x))` 调用 `SQUARE(++a)` 仍展开为 `((++a) * (++a))`，不仅自增两次还会触发未定义行为（UB）。
- **`#if FLAG == 1` 优于 `#ifdef FLAG`**：如果某处写了 `#define PR_DEBUG 0` 意图关闭开关，`#ifdef PR_DEBUG` 依然会判定为真；使用 `#if PR_DEBUG == 1` 语义更清晰且不易误判。
- **C++17 `if constexpr`**：对于依赖模板类型或编译期布尔常量的分支裁剪，优先使用 `if constexpr`，比 `#if` 更具类型安全且代码更整洁。
