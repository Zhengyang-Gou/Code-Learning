# 06 - 命名空间与使用规范

> 整理自 The Cherno C++ 系列：原第 42、43 节

## 核心概念

命名空间（`namespace`）为函数、类与变量划定逻辑归属，核心价值有两点：

1. **避免命名冲突**：允许不同模块或库定义同名符号（如 `std::vector` 与自定义 `Engine::vector`），取代 C 语言把前缀硬写进名字的做法（如 `glfwInit` → `glfw::Init`）。
2. **明确来源与模块边界**：通过前缀（如 `std::`、`Audio::`）让阅读者一眼判断符号归属，提升大型工程可维护性。

## 关键语法与机制

### 1. 定义、解析与扩展

- **作用域解析运算符 `::`**：用于指定符号所属命名空间（`apple::Print()`）；未放入命名空间的符号位于全局命名空间，可在前面加裸 `::` 强制访问全局版本（`::Print()`），避免被当前命名空间同名符号遮蔽。
- **多处开放扩展**：同一命名空间可在多个文件或位置重复打开并追加成员（`class` 则必须完整定义，不可随意重开）。
- **嵌套命名空间（C++17 简写）**：`namespace Engine::Graphics { ... }` 等价于两层嵌套；注意命名空间是语言级逻辑划分，与磁盘文件夹结构无强制绑定。
- **匿名命名空间**：`namespace { ... }` 中的符号仅在当前 `.cpp` 可见（内部链接），用于隐藏实现细节。

### 2. 引入方式与命名空间别名

- **显式前缀（默认首选）**：直接写 `std::string`、`Engine::Renderer`，来源清晰零冲突。
- **命名空间别名**：`namespace gfx = VeryLongLib::Graphics;`，兼顾简短输入与来源辨识度。
- **精准 `using` 声明**：`using std::cout;` 仅引入单个符号，影响范围可控。
- **整包 `using namespace xxx;`**：将命名空间内所有符号摊平到当前作用域，易引发冲突与意外重载匹配。

## 精简示例

### 1. 嵌套命名空间、别名与重载陷阱（原第 42 节经典案例）

```cpp
#include <algorithm>
#include <iostream>
#include <string>

// C++17 嵌套命名空间
namespace Engine::Graphics {
    void Draw() { std::cout << "Engine::Graphics::Draw\n"; }
}

namespace apple {
    void print(const std::string& text) { std::cout << text << '\n'; }
}
namespace orange {
    void print(const char* text) {
        std::string s = text;
        std::reverse(s.begin(), s.end());
        std::cout << s << '\n';
    }
}

int main() {
    // 推荐：命名空间别名，简短且保留来源感
    namespace gfx = Engine::Graphics;
    gfx::Draw();

    // 推荐：显式指定，意图清晰
    apple::print("Hello");  // 输出 Hello
    orange::print("Hello"); // 输出 olleH

    // 反面教材：同时整包引入，字符串字面量 "Hello" (const char[6])
    // 匹配 orange::print(const char*) 比隐式构造 std::string 更直接，悄悄调错函数！
    {
        using namespace apple;
        using namespace orange;
        print("Hello"); // 实际调用 orange::print，输出 olleH！
    }
    return 0;
}
```

### 2. 头文件声明与源文件定义

```cpp
// Renderer.h（头文件可定义命名空间，但绝不写 using namespace）
#pragma once
namespace Engine {
    class Renderer {
    public:
        void Draw();
    };
}

// Renderer.cpp（两种等价实现写法）
void Engine::Renderer::Draw() { /* ... */ }
```

## 对比与选型

| 写法 | 来源清晰度 | 冲突风险 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **显式前缀 `std::xxx`** | 最高 | 极低 | **正式项目、团队代码、所有头文件（首选）** |
| **命名空间别名 `namespace a = b::c;`** | 高 | 极低 | 嵌套较深或库名很长时在 `.cpp` 中简化 |
| **精准引入 `using std::cout;`** | 中 | 低 | 函数体或 `.cpp` 局部高频使用少数符号时 |
| **整包引入 `using namespace std;`** | 低 | **高** | 仅限一次性算法题或极小函数局部作用域 |

## 避坑与面试要点

- **头文件中严禁写 `using namespace`**：头文件会被 `#include` 文本展开到无数 `.cpp` 中，在头文件写 `using namespace std;` 会强制污染所有包含者的全局作用域，导致难以定位的命名冲突。
- **为什么工程中不推荐 `using namespace std;`**：除丢失来源可读性外，`std` 包含大量常见短名（`count`、`distance`、`data`、`swap`、`move`），摊平后轻则编译报错，重则像上例一样**静默选中意料之外的重载**。
- **命名空间不是类**：命名空间不能创建实例、没有 `public`/`private` 封装语义，但支持跨文件重复打开扩展。
- **避免过度嵌套**：命名空间层级一般控制在 1–2 层（如 `Project::Module`），过深层级（5–6 层）只会增加代码噪声。
- **ADL（实参依赖查找）提示**：调用非限定函数 `swap(a, b)` 时，编译器会自动到参数 `a`、`b` 所属的命名空间查找匹配函数，因此泛型代码中常写 `using std::swap; swap(a, b);` 以支持自定义类型特化。
