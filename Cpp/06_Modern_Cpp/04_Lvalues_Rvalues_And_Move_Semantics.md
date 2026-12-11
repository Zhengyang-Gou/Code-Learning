# 04 - 左值右值、移动语义与 std::move

> 整理自 The Cherno C++ 系列：原第 65、66、67 节

## 核心概念

传统 C++ 传递对象默认执行**深拷贝（Copy）**：为新对象重新申请堆内存并复制全部字节。当源对象是即将销毁的临时对象或调用方明确不再使用的对象时，深拷贝纯属浪费。

- **左值 / 右值**：区分“有持久身份的对象”和“即将销毁的临时值”，是编译器判断是否允许窃取资源的依据。
- **移动语义（Move Semantics）**：不复制底层资源（堆内存、文件句柄、Socket、GPU Buffer），而是将**资源所有权**直接转移给目标对象，并将源对象置为安全空状态。
- **`std::move`**：编译期类型转换工具，将左值转为右值引用，从而触发移动构造或移动赋值。

## 左值、右值与三类引用

### 值类别速览

- **左值（lvalue）**：有名字、有持久内存地址、可取地址（`&x`），通常可出现在赋值号左侧，如变量 `x`、返回 `T&` 的函数。
- **纯右值（prvalue）**：字面量 `10`、运算结果 `x + 5`、按值返回的函数结果 `GetValue()`，没有持久身份。
- **将亡值（xvalue）**：带有身份但资源即将被移动走的值，典型来源是 `std::move(x)` 或返回 `T&&` 的函数；**prvalue + xvalue 合称右值（rvalue）**。

### 三类引用的绑定规则

| 引用类型 | 语法 | 能否绑定左值 | 能否绑定右值 | 核心用途 |
| :--- | :--- | :---: | :---: | :--- |
| **左值引用** | `T&` | 能 | 不能 | 别名与原地修改左值 |
| **常量左值引用** | `const T&` | 能 | **能**（延长临时对象生命周期） | 只读传参，零拷贝兼容左右值 |
| **右值引用** | `T&&` | 不能 | 能 | 捕获临时对象/即将放弃的对象，实现移动语义 |

```cpp
void Print(int& v)  { std::cout << "lvalue: " << v << '\n'; }
void Print(int&& v) { std::cout << "rvalue: " << v << '\n'; }

int x = 10;
Print(x);            // 调用 int&（x 是左值）
Print(20);           // 调用 int&&（字面量是右值）
Print(x + 5);        // 调用 int&&（表达式结果是右值）
const int& r = 100;  // 合法：const T& 可绑定右值，并延长其生命周期至 r 作用域结束
```

## 移动构造 vs 移动赋值

两者都接收 `T&& other`，且都必须将源对象的资源指针置空（防止析构时 double free），但**处理目标对象自身旧资源**的逻辑截然不同：

| 对比维度 | 移动构造函数 `T(T&& other) noexcept` | 移动赋值运算符 `T& operator=(T&& other) noexcept` |
| :--- | :--- | :--- |
| 触发时机 | **初始化新对象**：`String b = std::move(a);` | **给已有对象赋值**：`b = std::move(a);` |
| 是否需释放自身旧资源 | 否（`this` 刚构造，尚未持有资源） | **是**（必须先 `delete[] m_Data;` 防内存泄漏） |
| 是否需自赋值检查 | 否 | **是**（`if (this != &other)`，防 `a = std::move(a)` 自毁） |
| 返回值 | 无 | `return *this;`（支持链式赋值） |

> **为什么要标 `noexcept`？**
> 移动操作只涉及指针赋值与置空，通常不会抛异常。标记 `noexcept` 后，`std::vector` 扩容迁移元素时才会优先调用移动构造；若未标 `noexcept`，标准库为保证强异常安全会**退化为深拷贝**。

## `std::move` 的本质

```cpp
// <utility> 中 std::move 的核心实现本质
template <typename T>
constexpr std::remove_reference_t<T>&& move(T&& arg) noexcept
{
    return static_cast<std::remove_reference_t<T>&&>(arg);
}
```

- **`std::move` 不移动任何数据**：运行期零指令开销，它只是无条件将实参强制转换为右值引用（xvalue），向编译器声明“你可以搬走它的资源”。
- **真正的移动发生在构造函数 / 赋值运算符中**：`String b = std::move(a);` 只是让重载决议选中 `String(String&&)`；若类没有定义移动操作，编译器会静默退回拷贝构造 `String(const String&)`。
- **被移动后的对象仍然存活**：离开作用域时仍会调用析构函数，因此它必须处于**有效但未指定（valid but unspecified）**的安全状态——可以安全析构或被重新赋值，但不应再依赖其原有内容。

## 精简示例：支持移动语义的 `String` 类

```cpp
#include <cstring>
#include <iostream>
#include <utility>

class String
{
public:
    String() = default;

    String(const char* text)
    {
        m_Size = std::strlen(text);
        m_Data = new char[m_Size + 1];
        std::memcpy(m_Data, text, m_Size + 1);
        std::cout << "Created\n";
    }

    // 拷贝构造：重新分配堆内存并深拷贝
    String(const String& other)
    {
        if (other.m_Data)
        {
            m_Size = other.m_Size;
            m_Data = new char[m_Size + 1];
            std::memcpy(m_Data, other.m_Data, m_Size + 1);
        }
        std::cout << "Copied\n";
    }

    // 拷贝赋值（与拷贝构造配对，保证 Rule of Five 完整）
    String& operator=(const String& other)
    {
        if (this != &other)
        {
            char* newData = nullptr;
            if (other.m_Data)
            {
                newData = new char[other.m_Size + 1];
                std::memcpy(newData, other.m_Data, other.m_Size + 1);
            }
            delete[] m_Data;
            m_Data = newData;
            m_Size = other.m_Size;
        }
        return *this;
    }

    // 移动构造：接管指针 + 置空源对象（无堆分配）
    String(String&& other) noexcept
    {
        MoveFrom(other);
        std::cout << "Moved\n";
    }

    // 移动赋值：自赋值检查 -> 释放旧资源 -> 接管新资源并置空源对象
    String& operator=(String&& other) noexcept
    {
        std::cout << "Move assigned\n";
        if (this != &other)
        {
            delete[] m_Data;
            MoveFrom(other);
        }
        return *this;
    }

    ~String() { delete[] m_Data; }

    void Print() const { std::cout << (m_Data ? m_Data : "<Empty>") << '\n'; }

private:
    void MoveFrom(String& other) noexcept
    {
        m_Data = other.m_Data;
        m_Size = other.m_Size;
        other.m_Data = nullptr;  // 关键：防止析构时 double delete
        other.m_Size = 0;
    }

    char* m_Data = nullptr;
    std::size_t m_Size = 0;
};

class Entity
{
public:
    // 接收右值时，形参 name 本身有名字（是左值），传给成员必须再次 std::move
    explicit Entity(String&& name) : m_Name(std::move(name)) {}
    void PrintName() const { m_Name.Print(); }

private:
    String m_Name;
};

int main()
{
    String a = "Hello";
    String b = std::move(a);  // 初始化 -> 移动构造（a 变空，b 接管 "Hello"）

    String c = "World";
    c = std::move(b);         // 已有对象赋值 -> 移动赋值（先释放 "World"，再接管 "Hello"）

    Entity e(String("Cherno"));  // 临时对象 -> 触发 Entity(String&&) -> 成员移动构造
    e.PrintName();               // Cherno

    a.Print();  // <Empty>
    b.Print();  // <Empty>
    c.Print();  // Hello
}
```

## 避坑与面试要点

1. **具名右值引用本身是左值**：在 `String(String&& other)` 函数体内部，`other` 有名字、可取地址，因此 `other` 是左值；若要继续将其转发给成员的移动构造，必须再次写 `std::move(other)`。
2. **对 `const` 对象调用 `std::move` 会静默退化为拷贝**：`std::move(constObj)` 产生 `const T&&`，无法绑定到非 `const` 的 `T&&`，最终匹配 `T(const T&)` 执行拷贝，且无任何编译警告。
3. **不要对局部返回值画蛇添足写 `return std::move(local);`**：这会破坏编译器的 NRVO（具名返回值优化），原本零开销直接构造在调用方栈上的对象反而被迫多做一次移动。
4. **移动后务必置空源指针 & 赋值前务必释放旧资源**：漏置空 `other.m_Data = nullptr` 会引发 double free；移动赋值漏写 `delete[] m_Data` 会引发内存泄漏。
5. **遵守 Rule of Five / Rule of Zero**：只要自定义了析构函数或拷贝操作，编译器就不会自动生成移动操作，应一并补齐五件套；日常业务类优先组合 `std::string` / `std::vector` / `std::unique_ptr`，零手写资源管理即可免费获得正确的移动语义。
