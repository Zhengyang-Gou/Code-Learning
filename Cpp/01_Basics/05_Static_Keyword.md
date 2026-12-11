# 05 - static 关键字全解

> 整理自 The Cherno C++ 系列：原第 09、33 节

## 核心概念

`static` 的语义高度依赖它所处的作用域，但核心始终围绕三个维度展开：**链接性（是否跨文件可见）**、**归属权（属于类还是对象）**与**生命周期（是否贯穿整个程序运行期）**。理解 `static` 的关键是分清两个概念：

- **作用域（Scope）**：变量或函数在源码的哪些区域可以被访问。
- **生命周期（Lifetime）**：变量在内存中从分配到销毁实际存活多久。

## 关键语法与机制

### 1. 文件/全局作用域 `static`（内部链接）

修饰定义在类外的全局变量或自由函数时，赋予其**内部链接（Internal Linkage）**：该符号仅在当前翻译单元（`.cpp`）内可见，不会导出给链接器，从而避免与其他 `.cpp` 的同名全局符号发生重定义冲突。

> 现代 C++ 中，文件私有的全局函数/变量/类型更推荐放入**匿名命名空间** `namespace { ... }`。

### 2. 类/结构体内部 `static`（类级共享）

- **静态成员变量**：属于类本身，存放在全局/静态存储区，所有实例共享同一份内存，且不计入对象 `sizeof`。传统写法**必须在类外（`.cpp`）定义一次**以分配内存；C++17 起可用 `inline static` 直接在类内定义并初始化。
- **静态成员函数**：没有隐式 `this` 指针，只能访问静态成员，推荐直接通过 `ClassName::Func()` 调用，无需实例化对象。

### 3. 函数内部 `static`（局部静态变量）

- **作用域不变**（仍仅限当前函数内部访问），但**生命周期延长至整个程序运行期**。
- 仅在程序**首次执行到该声明时初始化一次**，函数退出不销毁，下次调用保留上次状态。
- C++11 起标准保证局部静态变量的首次初始化是**线程安全的（Magic Statics）**，常用于实现简洁安全的单例模式。

## 精简示例

```cpp
#include <iostream>

// 1. 文件作用域 static：仅当前 .cpp 可见（内部链接）
static int s_FileCounter = 0;

// 2. 类内 static：所有对象共享一份数据，支持类名直接访问
struct Entity {
    int id = 0;
    static int s_Count;               // 类内声明（需在类外定义）
    inline static int s_MaxCount = 10; // C++17：可直接类内定义并初始化

    Entity() : id(++s_Count) {}
    static int GetCount() { return s_Count; } // 无 this 指针
};
int Entity::s_Count = 0; // 类外定义分配内存

// 3. 函数内局部 static：保留状态 & 线程安全单例
int NextId() {
    static int id = 0; // 仅首次调用初始化，生命周期贯穿整个程序
    return ++id;
}

class Singleton {
public:
    static Singleton& Get() {
        static Singleton instance; // C++11 保证首次初始化线程安全
        return instance;
    }
    void Ping() const { std::cout << "Singleton OK\n"; }
private:
    Singleton() = default;
};

int main() {
    Entity e1, e2;
    std::cout << "Entity count: " << Entity::GetCount() << '\n'; // 2
    std::cout << "NextId: " << NextId() << ", " << NextId() << '\n'; // 1, 2
    Singleton::Get().Ping();
    return 0;
}
```

## 对比与选型

| 使用位置 | 作用域 (Scope) | 生命周期 (Lifetime) | 存储位置 | 核心作用 |
| :--- | :--- | :--- | :--- | :--- |
| **全局/文件 `static`** | 当前 `.cpp` 文件内 | 整个程序运行期 | 静态存储区 | 隐藏符号，防止跨文件重名冲突 |
| **类内 `static` 成员** | 类作用域（受访问控制） | 整个程序运行期 | 静态存储区 | 所有对象共享状态、提供类级工具方法 |
| **局部 `static` 变量** | 当前函数/代码块内 | 首次执行到程序结束 | 静态存储区 | 保留跨调用状态、懒汉单例（线程安全） |
| **普通局部变量** | 当前函数/代码块内 | 仅单次函数调用期间 | 栈区（Stack） | 临时状态，每次调用重新初始化 |

## 避坑与面试要点

- **类内静态成员漏写类外定义**：`static int x;` 只是声明，忘记在 `.cpp` 补 `int Entity::x = 0;`（或未用 C++17 `inline static`）会在链接期报 `undefined reference`。
- **切忌在头文件中写非 `inline` 的文件级 `static` 变量**：每个 `#include` 该头文件的 `.cpp` 都会各自拥有一份互不干涉的副本，修改无法同步且浪费内存。
- **静态成员函数无 `this` 指针**：因此不能访问非静态成员变量/函数，也不能声明为 `const` 或 `virtual`。
- **静态初始化顺序灾难（Static Initialization Order Fiasco）**：不同 `.cpp` 中全局/静态对象的初始化顺序由标准未指定。若对象 A 依赖另一文件的静态对象 B，应将 B 改为**函数内局部 `static` 并返回引用**，确保按需先初始化。
- **局部 `static` 与线程安全边界**：C++11 仅保证局部 `static` 的**初始化过程**线程安全；初始化完成后多线程并发读写该变量，仍需自行加锁或使用 `std::atomic`。
