# 04 - 隐式转换与 explicit 关键字

> 整理自 The Cherno C++ 系列：原第 25 节

## 核心概念

在 C++ 中，只要一个类的构造函数**可以仅传一个参数来调用**，编译器就会把它视为**隐式转换构造函数**：在需要该类对象的地方，若传入了匹配的参数类型，编译器会自动悄悄构造临时对象。`explicit` 关键字用于关闭这一隐式行为，强制调用方显式构造，消除代码歧义与隐蔽 Bug。

## 关键语法与机制

### 1. 隐式转换的常见触发场景

| 触发场景 | 代码表现 | 编译器实际行为 |
| :--- | :--- | :--- |
| **拷贝初始化** | `Entity a = 22;` | 自动调用 `Entity(22)` 构造对象 |
| **函数传参** | `PrintEntity(22);` | 自动构造临时 `Entity(22)` 绑定到 `const Entity&` |
| **函数返回** | `Entity Make() { return 22; }` | 自动用 `22` 隐式构造返回的 `Entity` |

### 2. 硬性规则：最多一次隐式转换

为防止编译期推导失控，C++ 规定：**在同一表达式中，编译器最多只执行一次用户自定义的隐式类型转换**。

- `Entity b = "Cherno";` **编译报错**——需要两次转换：`const char*` -> `std::string` -> `Entity`。
- `Entity b = std::string("Cherno");` **合法**——手动完成第一步，编译器只执行最后一次隐式转换。

### 3. `explicit` 关键字

将 `explicit` 写在构造函数声明最前面，禁止一切隐式转换（包括 `=` 拷贝初始化与函数隐式传参），只允许**直接初始化**或**显式类型转换**。

## 精简示例

```cpp
#include <iostream>
#include <string>

// 1. 未加 explicit：允许隐式转换
class Entity {
private:
    std::string m_Name;
    int m_Age;
public:
    Entity(int age) : m_Name("Unknown"), m_Age(age) {}
    Entity(const std::string& name) : m_Name(name), m_Age(-1) {}
};

void PrintEntity(const Entity& e) { (void)e; }

// 2. 加上 explicit：禁用隐式转换（推荐默认做法）
class ExplicitEntity {
private:
    std::string m_Name;
    int m_Age;
public:
    explicit ExplicitEntity(int age) : m_Name("Unknown"), m_Age(age) {}
    explicit ExplicitEntity(const std::string& name) : m_Name(name), m_Age(-1) {}
};

void PrintExplicit(const ExplicitEntity& e) { (void)e; }

int main() {
    // --- 允许隐式转换 ---
    Entity a = 22;                     // 合法：int -> Entity（1 次转换）
    PrintEntity(22);                   // 合法：传参时隐式构造临时对象
    // Entity b = "Cherno";            // 报错：需要 2 次转换 (const char* -> string -> Entity)
    Entity b = std::string("Cherno");  // 合法：仅剩 1 次转换

    // --- 被 explicit 拦截 ---
    // ExplicitEntity e1 = 22;         // 报错：禁止拷贝初始化的隐式转换
    // PrintExplicit(22);              // 报错：禁止传参隐式转换

    // 显式调用：意图清晰、安全可控
    ExplicitEntity e2(22);
    ExplicitEntity e3 = ExplicitEntity(22);
    PrintExplicit(ExplicitEntity(22));
    (void)a; (void)b; (void)e2; (void)e3;
}
```

## 避坑与面试要点

- **单参构造函数默认加 `explicit`**：这是现代 C++ 的核心工程规范（如 `std::vector(size_t)` 就是 `explicit`，避免把一个整数误传给接收 `vector` 的函数）。
- **带默认参数的多参构造也会隐式转换**：如 `Entity(int age, bool active = true)` 仍可仅传 1 个实参调用，同样需要加 `explicit`。
- **C++11 支持 `explicit` 转换运算符**：例如 `explicit operator bool() const`（广泛用于智能指针和流对象），允许写 `if (ptr)`，但禁止 `int n = ptr + 1;` 这类意外的隐式转整型。
- **何时有意省略 `explicit`**：仅当新类型在语义上就是原类型的自然封装且希望无缝兼容时（如 `std::string(const char*)`、`std::string_view`）。
