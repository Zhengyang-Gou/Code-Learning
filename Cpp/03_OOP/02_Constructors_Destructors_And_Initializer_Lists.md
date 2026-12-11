# 02 - 构造、析构与成员初始化列表

> 整理自 The Cherno C++ 系列：原第 11、12、21 节

## 核心概念

- **构造函数（Constructor）**：对象实例化时自动执行，用于初始化成员，避免未定义垃圾值。
- **析构函数（Destructor）**：对象生命周期结束时自动执行，用于释放内存、文件句柄等资源，是 C++ RAII 的基石。
- **成员初始化列表（Member Initializer List）**：在进入构造函数体 `{}` 之前直接构造各成员变量，对类类型成员可彻底避免“先默认构造、再赋值覆盖”的冗余开销。

## 关键语法与机制

### 1. 构造函数与析构函数

| 特性 | 构造函数 | 析构函数 |
| :--- | :--- | :--- |
| **命名规则** | 与类名完全相同（如 `Entity()`） | `~` + 类名（如 `~Entity()`） |
| **返回类型** | 无（连 `void` 也不能写） | 无 |
| **参数与重载** | 支持带参及多个重载 | **无参数、不可重载**（每个类唯一） |
| **触发时机** | 栈上声明或堆上 `new` 时 | 离开作用域 `{}` 或 `delete` 时 |

- **禁止实例化**：对于纯静态工具类，使用 `ClassName() = delete;` 显式删除默认构造，阻止外部创建对象。

### 2. 成员初始化列表 vs 构造函数体内赋值

语法位于构造函数参数列表之后、函数体之前，以冒号 `:` 引导，逗号 `,` 分隔：

| 成员类型 | 构造函数体内赋值 `{ m_Obj = Obj(8); }` | 成员初始化列表 `: m_Obj(8) {}` | 性能差异 |
| :--- | :--- | :--- | :--- |
| **基本类型**（`int`, `float`） | 直接写入初值 | 直接初始化 | 无明显差异 |
| **类对象**（`std::string`, 自定义类） | 先调用**默认构造**，再构造临时对象并**赋值拷贝**，再析构临时对象 | **直接调用目标构造函数**一步就位 | **差异巨大**：初始化列表省去默认构造与赋值开销 |

### 3. 初始化顺序与强制使用场景

- **初始化顺序铁律**：成员的实际初始化顺序**严格取决于类中成员变量的声明顺序**，与初始化列表的书写顺序无关！若列表顺序与声明顺序不一致，不仅会触发编译器警告（`-Wreorder`），存在成员间依赖时更会引发读取未初始化内存的 UB。
- **必须使用初始化列表的 4 类成员**：
  1. `const` 成员变量（只能初始化，不能赋值）；
  2. 引用类型成员 `T&`（必须在创建时绑定）；
  3. **没有默认构造函数**的类类型成员；
  4. 需要向**基类带参构造函数**传参时。

## 精简示例

```cpp
#include <iostream>
#include <string>

class Example {
public:
    Example()      { std::cout << "Example() 默认构造\n"; }
    Example(int x) { std::cout << "Example(" << x << ") 带参构造\n"; }
};

// 1. 构造、析构与初始化列表性能对比
class BadEntity {
private:
    Example m_Ex;
public:
    BadEntity() {
        // 进入函数体前，m_Ex 已自动调用一次 Example()
        m_Ex = Example(8); // 又构造临时对象并赋值：浪费性能！
    }
};

class GoodEntity {
private:
    std::string m_Name; // 声明顺序 1
    int m_Score;        // 声明顺序 2
    Example m_Ex;       // 声明顺序 3
public:
    // 委托/默认构造重载
    GoodEntity()
        : m_Name("Unknown"), m_Score(0), m_Ex(0)
    {
        std::cout << "Created default GoodEntity\n";
    }

    // 按声明顺序书写初始化列表：直接构造，一步到位
    GoodEntity(const std::string& name, int score)
        : m_Name(name), m_Score(score), m_Ex(8)
    {
        std::cout << "Created GoodEntity: " << m_Name << '\n';
    }

    ~GoodEntity() {
        std::cout << "Destroyed GoodEntity: " << m_Name << '\n';
    }
};

// 2. 禁用实例化：纯静态工具类
class Log {
public:
    Log() = delete; // 禁止 Log log;
    static void Write(const char* msg) { std::cout << msg << '\n'; }
};

int main() {
    std::cout << "--- BadEntity ---\n";
    BadEntity bad; // 输出两次构造（默认 + 带参）

    std::cout << "--- GoodEntity (Scope) ---\n";
    {
        GoodEntity e1;                    // 调用无参重载
        GoodEntity e2("Player1", 100);    // 仅输出一次 Example(8)
    } // 离开作用域按逆序自动触发析构：先 ~e2，再 ~e1

    Log::Write("Static utility call");
}
```

## 避坑与面试要点

- **能用初始化列表就一律用**：即使对基本类型无性能差，统一使用初始化列表也能保持代码整洁，避免后续类型重构引入隐性开销。
- **初始化顺序只认声明顺序**：如 `int a; int b;` 若写成 `: b(10), a(b)`，实际先用未初始化的 `b` 去初始化 `a`，直接导致未定义行为。
- **自定义构造会抑制默认构造**：一旦显式定义了任意带参构造函数，编译器将不再自动生成无参默认构造；若仍需无参构造，应显式补充 `Entity() = default;`。
- **同一作用域的析构顺序**：栈上多个对象按“**先构造、后析构**”（LIFO）的逆序销毁。
- **析构函数尽量不抛异常**：若在栈展开（已有异常传播）期间析构函数再次抛出未捕获异常，C++ 会直接调用 `std::terminate()` 终止程序。
