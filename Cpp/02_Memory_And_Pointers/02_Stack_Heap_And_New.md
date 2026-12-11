# 02 - 栈/堆内存、对象实例化与 new/delete

> 整理自 The Cherno C++ 系列：原第 23、24、36 节

## 核心概念

C++ 赋予开发者对对象存放位置的完全控制权，运行时最核心的两块内存区域是**栈（Stack）**与**堆（Heap）**：

- **栈内存（Stack）**：由编译器自动管理，随函数调用创建**栈帧（Stack Frame）**，离开作用域（`}`）时整块自动回收。速度极快，但容量较小（通常几 MB）。
- **堆内存（Heap）**：由程序员按需动态申请（`new`）并手动归还（`delete`），生命周期独立于作用域。容量大、灵活，但分配更慢且易出错。
- **关键区分**：执行 `int* p = new int;` 时，**指针变量 `p` 本身在栈上**，而它指向的 `int` 对象才在**堆上**——“有指针”不等于“对象在堆上”。

## 关键语法与机制

### 1. 栈分配与对象实例化

栈上分配本质只需移动一条栈指针（Stack Pointer）指令，无须搜索空闲块，且对象紧邻存放、CPU 缓存局部性极佳：

```cpp
Entity e1;               // 调用默认构造函数（正确）
Entity e2("Cherno");     // 调用带参构造函数
// Entity e3();          // 错误！会被编译器解析为函数声明（Most Vexing Parse）
```

每次函数调用都会压入一个栈帧，保存函数参数、局部变量和返回地址；函数返回时栈帧弹出，栈上对象按**构造的逆序**自动调用析构函数销毁。

```cpp
// 内存位置辨析：栈上存放指针变量本身，堆上存放动态分配的对象
// [Stack 栈帧]                     [Heap 堆空间]
//  int a = 5;                       (空闲块管理，位置分散)
//  Entity* p  ----(存地址 0x20a0)---> [ Entity 实例 @ 0x20a0 ]
```

### 2. 堆分配与 `new` / `delete` 底层流程

使用 `new` 在堆上实例化对象时，底层按顺序执行两步：
1. **寻找并分配内存**：通过底层分配器（通常关联空闲链表 Free List）在堆上找到足够大的连续内存，返回首地址。
2. **调用构造函数**：若为类/结构体类型，在该内存上自动调用构造函数完成初始化。

对应地，`delete` 也会先**调用析构函数**，再将内存归还给堆管理器。不同分配形式必须严格配对：

| 分配场景 | 分配语法 | 释放语法 | 说明 |
| :--- | :--- | :--- | :--- |
| **基本类型** | `int* p = new int(5);` | `delete p;` | 分配 4 字节并初始化为 5 |
| **单个对象** | `Entity* e = new Entity("A");` | `delete e;` | 分配内存并调用构造函数 |
| **动态数组** | `int* arr = new int[n];` | `delete[] arr;` | 运行时决定长度 `n`，释放**必须加 `[]`** |

- **两种特殊形式的 `new`**：
  - **定位 `new`（Placement `new`）**：`new (buffer) Entity();` 不向堆申请新内存，而是在已有内存块 `buffer` 上直接调用构造函数（常见于内存池与自定义容器，销毁时需手动显式调用 `e->~Entity()`，不能 `delete`）。
  - **不抛异常形式**：`new (std::nothrow) Entity();` 分配失败时返回 `nullptr` 而非抛出 `std::bad_alloc`。

### 3. `new` 与 `malloc` 的本质区别

| 对比维度 | `new` / `delete`（C++） | `malloc` / `free`（C 语言） |
| :--- | :--- | :--- |
| **本质** | 语言内置运算符（可重载） | 标准库函数 |
| **对象生命周期** | **自动调用**构造函数与析构函数 | 只分配/释放原始字节，**不调用**构造/析构 |
| **返回类型** | 直接返回强类型指针（如 `Entity*`） | 返回 `void*`，在 C++ 中需显式强转 |
| **大小计算** | 编译器按类型自动计算字节数 | 需手动传入 `sizeof(T) * n` |
| **失败处理** | 默认抛出 `std::bad_alloc` 异常 | 返回 `nullptr` / `NULL` |

## 精简示例

```cpp
#include <iostream>
#include <string>

class Entity {
    std::string m_Name;
public:
    Entity() : m_Name("Unknown") {}
    explicit Entity(const std::string& name) : m_Name(name) {}
    void Print() const { std::cout << "Entity: " << m_Name << '\n'; }
};

void StackDemo() {
    Entity e1;                   // 栈分配：无参构造，不要加空括号
    Entity e2("Cherno");         // 栈分配：带参构造
    e1.Print();
    e2.Print();
} // 离开作用域，e2、e1 依次自动销毁，零泄漏风险

Entity* CreateOnHeap() {
    // 指针变量 e 在栈上，但 new 出的 Entity 实例在堆上
    Entity* e = new Entity("HeapEntity");
    return e;                    // 跨作用域存活，调用方负责释放
}

int main() {
    StackDemo();

    // 1. 单个堆对象
    Entity* heapObj = CreateOnHeap();
    heapObj->Print();
    delete heapObj;
    heapObj = nullptr;           // 释放后置空，防悬垂指针

    // 2. 运行时确定大小的动态数组
    int size = 5;
    int* arr = new int[size];
    for (int i = 0; i < size; ++i) arr[i] = i * 2;
    delete[] arr;                // 数组必须配对 delete[]
    arr = nullptr;

    // 3. 内存泄漏反例（切勿这样写）：
    // int* leak = new int(10);  // 若离开作用域前未 delete，且地址未保存，
    //                           // 栈上的 leak 销毁后，堆上的 int 永远无法回收
    return 0;
}
```

## 对比与选型

| 对比维度 | 栈内存（Stack） | 堆内存（Heap） |
| :--- | :--- | :--- |
| **管理方式** | 编译器自动分配与回收 | 程序员手动 `new`/`delete`（或智能指针托管） |
| **分配速度** | 极快（仅移动栈指针） | 较慢（需查询空闲块、可能加锁或系统调用） |
| **生命周期** | 严格绑定作用域 `{}` | 灵活，可跨函数与作用域持续存活 |
| **容量限制** | 较小（典型 1~8 MB，过大易栈溢出） | 很大（受限于系统可用内存） |
| **内存局部性** | 连续紧凑，缓存命中率高 | 分散，易产生内存碎片 |
| **典型用途** | 局部变量、函数参数、小型临时对象 | 大对象、运行时确定大小的数据、长期共享资源 |

**选型原则**：“栈快是因为它简单，堆慢是因为它灵活。”
1. **默认首选栈分配**：只要对象不大且不需要跨作用域存活，一律放栈上。
2. **满足以下任一条件再用堆**：体积过大怕栈溢出、长度在运行时才确定、需要跨作用域存活。
3. **现代 C++ 替代裸 `new`/`delete`**：动态数组优先用 `std::vector` / `std::string`，单个动态对象优先用智能指针（见第 03 节）。

## 避坑与面试要点

- **最令人困惑的解析（Most Vexing Parse）**：`Entity e();` 不是调用默认构造函数，而是声明了一个无参、返回 `Entity` 的函数；应写作 `Entity e;` 或 C++11 统一初始化 `Entity e{};`。
- **`new[]` 与 `delete` 混用属于未定义行为（UB）**：对数组使用 `delete arr` 可能导致仅析构首元素或破坏堆管理头，务必严格遵守 `new ↔ delete`、`new[] ↔ delete[]`。
- **内存泄漏（Memory Leak）与异常路径**：裸 `new` 之后如果函数提前 `return` 或抛出异常，后面的 `delete` 不会执行，导致内存永久丢失。
- **悬垂指针（Dangling Pointer）与重复释放（Double Free）**：`delete p` 只归还内存、不会清空 `p` 的地址值；再次解引用或二次 `delete` 会引发崩溃，习惯释放后 `p = nullptr`（对 `nullptr` 执行 `delete` 是安全的空操作）。
- **指针位置 vs 对象位置**：`Entity* p = new Entity();` 中 `p` 自身位于栈帧里，函数结束时 `p` 会消失；若未在消失前 `delete` 或返回该地址，堆上的对象将彻底失联造成泄漏。
