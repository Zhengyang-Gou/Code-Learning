# 03 - const 与 mutable

> 整理自 The Cherno C++ 系列：原第 19、20 节

## 核心概念

- **`const`**：编译期的**只读契约**，不改变最终机器码结构，而是由编译器强制约束不可修改语义，防止意外写坏数据、提升接口安全性与可读性。
- **`mutable`**：在极少数需要维护“**逻辑常量性**”的场景下，显式突破 `const` 限制（用于类的 `const` 成员函数内部，或按值捕获的 Lambda 表达式）。

## 关键语法与机制

### 1. `const` 与指针（星号左右法则）

判断 `const` 修饰指针还是所指数据，紧盯 `*` 的位置——**口诀：左定值，右定向**（`const` 优先修饰左侧紧贴的类型，若在最左侧则修饰右侧）：

| 写法 | 含义 | 所指数据（`*p`） | 指针指向（`p`） |
| :--- | :--- | :---: | :---: |
| `const int* p` / `int const* p` | 指向常量的指针（`const` 在 `*` 左） | 不可改 | **可改** |
| `int* const p` | 常量指针（`const` 在 `*` 右） | **可改** | 不可改 |
| `const int* const p` | 指向常量的常量指针（两侧均有） | 不可改 | 不可改 |

### 2. `const` 成员函数

将 `const` 写在成员函数参数列表之后，向编译器承诺**该方法不会修改对象的任何非 `mutable` 成员**（本质是将隐式 `this` 指针的类型从 `T* const` 变为 `const T* const`）：

- **只读方法（Getter）必须加 `const`**：当对象以 `const Entity& e` 传入函数时，**只能调用其 `const` 成员函数**；漏写 `const` 会导致无法通过编译。
- **修改方法（Setter）不能加 `const`**：其职责本身就是变更对象状态。

### 3. `mutable` 的两大核心场景

| 场景 | 语法与机制 | 典型用途 / 注意点 |
| :--- | :--- | :--- |
| **类成员变量** | `mutable int m_DebugCount;` 允许在 `const` 成员函数中修改该成员 | 调试调用计数、懒加载缓存（Cache）、线程同步锁（`mutable std::mutex`） |
| **Lambda 表达式** | `[=]() mutable { x++; }` 解除按值捕获变量的只读限制 | **仅修改 Lambda 内部拷贝的副本**，绝不影响外部原变量 |

## 精简示例

```cpp
#include <iostream>

class Entity {
private:
    int m_X = 0;
    mutable int m_DebugCount = 0; // 允许在 const 方法中修改

public:
    explicit Entity(int x) : m_X(x) {}

    // 只读方法加 const：const 对象与 const 引用均可安全调用
    int GetX() const {
        m_DebugCount++; // 合法：m_DebugCount 被声明为 mutable
        return m_X;
    }

    int GetDebugCount() const { return m_DebugCount; }

    // 修改方法不加 const
    void SetX(int x) { m_X = x; }
};

void PrintEntity(const Entity& e) {
    // 若 GetX() 没标 const，此行会直接编译报错
    std::cout << "X = " << e.GetX() << '\n';
}

int main() {
    // 1. 指针与 const 位置
    int val1 = 5, val2 = 10;

    const int* p1 = &val1; // 左定值：不能 *p1 = 2，但可改指向
    p1 = &val2;

    int* const p2 = &val1; // 右定向：可改值，不能 p2 = &val2
    *p2 = 20;

    const int* const p3 = &val1; // 值与指向均不可改
    (void)p1; (void)p3;

    // 2. const 成员函数与 mutable
    Entity e(42);
    PrintEntity(e);
    std::cout << "GetX called: " << e.GetDebugCount() << " time(s)\n";

    // 3. Lambda 中的 mutable（仅修改副本）
    int x = 8;
    auto fn = [=]() mutable {
        x++;
        std::cout << "Inside lambda: " << x << '\n'; // 输出 9
    };
    fn();
    std::cout << "Outside lambda: " << x << '\n';    // 仍为 8
}
```

## 避坑与面试要点

- **传参默认用 `const T&`**：既避免大对象拷贝开销，又防止函数内部误改实参；但前提是类本身的只读方法都规范标了 `const`。
- **`const` 可以构成函数重载**：如 `T& operator[](size_t i)` 与 `const T& operator[](size_t i) const` 可共存，编译器按对象是否为 `const` 自动分派。
- **指针变量 `const` 与顶层/底层**：`const int*` 是**底层 `const`**（约束所指对象），`int* const` 是**顶层 `const`**（约束指针自身）；赋值与拷贝时底层 `const` 资格不能被随意丢弃。
- **勿滥用 `mutable` 破坏契约**：`mutable` 只应用于外部不可见的内部状态（缓存、锁、统计计数），切勿用它绕过 `const` 去修改核心业务数据。
- **Lambda `mutable` 状态持久化**：Lambda 本质是匿名仿函数类，按值捕获的变量是其成员变量，加 `mutable` 后多次调用同一 Lambda，副本的修改会累积保留。
