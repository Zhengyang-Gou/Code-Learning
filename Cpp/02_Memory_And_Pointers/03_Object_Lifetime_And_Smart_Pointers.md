# 03 - 对象生命周期、RAII 与智能指针

> 整理自 The Cherno C++ 系列：原第 28、29 节

## 核心概念

对象在内存中的存活时间由存储位置决定：**栈对象**严格绑定作用域（`{}`），离开时必然自动调用析构函数；**堆对象**无视作用域，必须显式释放否则导致内存泄漏。

- **RAII（Resource Acquisition Is Initialization，资源获取即初始化）**：C++ 最核心的资源管理范式——把堆内存、文件句柄、互斥锁等需要手动释放的资源，封装进一个**栈对象**的生命周期中：**构造时获取资源，析构时自动释放资源**。无论正常返回还是抛出异常，离开作用域时析构函数都会被确定性地调用。
- **智能指针（Smart Pointers）**：标准库 `<memory>` 提供的 RAII 类模板，本质是包装了原始指针的栈对象，用来自动管理堆对象生命周期，从根源消灭内存泄漏与野指针。

## 关键语法与机制

### 1. 作用域生命周期与手动 RAII 原理

理解智能指针最快的方法，是看一个极简的 `ScopedPtr`：
- 栈对象在 `{}` 结束时**一定**触发析构；
- 若把 `new` 出来的裸指针交给栈对象托管，在其析构函数里执行 `delete`，就能同时享受“堆的灵活性”与“栈的自动回收”：

```cpp
template <typename T>
class ScopedPtr {
    T* m_Ptr;
public:
    explicit ScopedPtr(T* ptr) : m_Ptr(ptr) {}
    ~ScopedPtr() { delete m_Ptr; }          // 离开作用域必然释放堆内存
    ScopedPtr(const ScopedPtr&) = delete;   // 禁止拷贝，防止二次释放
    T* operator->() const { return m_Ptr; }
};
```

标准库的 `std::unique_ptr` 本质就是在此基础上增加了移动语义、自定义删除器与数组特化。

### 2. `std::unique_ptr`（独占所有权）

- **核心规则**：同一时刻只能有一个 `unique_ptr` 拥有目标对象；**禁止拷贝**（拷贝构造和拷贝赋值已被 `= delete`），只允许通过 `std::move` **转移所有权**。
- **零额外开销**：默认删除器下大小与原始指针相同，性能几乎等同裸指针。
- **创建规范**：优先用 `std::make_unique<T>(args...)`（C++14），比 `std::unique_ptr<T>(new T)` 更简洁且具备异常安全。

### 3. `std::shared_ptr`（共享所有权与引用计数）

- **核心机制**：多个 `shared_ptr` 共享同一堆对象，底层维护一个**控制块（Control Block）**记录强/弱引用计数：
  - 每次拷贝 `shared_ptr`，强引用计数 `+1`；
  - 每次离开作用域或重置，强引用计数 `-1`；
  - 当强引用计数归 `0` 时，自动 `delete` 托管对象。
- **为何首选 `std::make_shared<T>(args...)`**：`std::shared_ptr<T>(new T)` 会触发**两次**堆分配（对象一次、控制块一次）；`std::make_shared` 将对象与控制块合并为**一次连续堆分配**，更快、缓存更友好且异常安全：

```cpp
// shared_ptr<T>(new T)  -> 2 次堆分配：[ T 对象 ]  +  [ 控制块(强/弱计数) ]
// make_shared<T>()      -> 1 次堆分配：[ 控制块(强/弱计数) | T 对象 ]
```

### 4. `std::weak_ptr`（弱引用观察者）

- **核心机制**：绑定到 `shared_ptr` 托管的对象，但**不拥有所有权，不增加强引用计数**，只增加控制块的弱引用计数；因此不会阻止对象销毁。
- **核心用途**：
  1. **打破循环引用**：两个对象互相持有对方的 `shared_ptr` 会导致引用计数永远不为 0（内存死锁），将其中一方改为 `weak_ptr` 即可破除。
  2. **安全观察**：不能直接解引用，必须通过 `w.lock()` 尝试提升为临时 `shared_ptr`（若对象已销毁则返回空指针），或用 `w.expired()` 检测是否失效。

## 精简示例

```cpp
#include <iostream>
#include <memory>

class Entity {
public:
    Entity()  { std::cout << "Entity Created\n"; }
    ~Entity() { std::cout << "Entity Destroyed\n"; }
    void Print() const { std::cout << "Hello from Entity\n"; }
};

struct Node {
    std::shared_ptr<Node> next;
    std::weak_ptr<Node> prev;    // 用 weak_ptr 打破双向循环引用
};

int main() {
    // 1. 栈对象作用域生命周期
    {
        Entity stackObj;         // 打印 Created
    }                            // 离开作用域自动打印 Destroyed

    // 2. unique_ptr：独占、不可拷贝、只能移动
    {
        std::unique_ptr<Entity> e1 = std::make_unique<Entity>();
        e1->Print();
        // std::unique_ptr<Entity> e2 = e1;            // 编译错误：禁止拷贝
        std::unique_ptr<Entity> e2 = std::move(e1);    // 所有权转移，e1 变为 nullptr
    }                                                  // e2 离开作用域自动 delete

    // 3. shared_ptr 与 weak_ptr 协作
    std::weak_ptr<Entity> observer;
    {
        std::shared_ptr<Entity> s1 = std::make_shared<Entity>(); // 引用计数 = 1
        std::shared_ptr<Entity> s2 = s1;                         // 引用计数 = 2
        observer = s1;                                           // 不增加强引用计数

        if (auto locked = observer.lock()) {                     // 安全提升为 shared_ptr
            locked->Print();
            std::cout << "use_count = " << s1.use_count() << '\n'; // 输出 3
        }
    } // s2、s1 销毁，强引用计数归 0 -> Entity Destroyed

    std::cout << "expired = " << observer.expired() << '\n';     // 输出 1 (true)

    // 4. 破除循环引用示例
    auto a = std::make_shared<Node>();
    auto b = std::make_shared<Node>();
    a->next = b;
    b->prev = a;                 // 若此处为 shared_ptr 则双方永不释放
    return 0;
}
```

## 对比与选型

| 指针类型 | 所有权模型 | 拷贝 / 移动 | 引用计数 | 开销 | 创建方式 | 典型场景 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`unique_ptr`** | 独占 | 禁拷贝 / 可移动 | 无 | 几乎零开销 | `std::make_unique<T>()` | 绝大多数堆对象、工厂返回值、Pimpl |
| **`shared_ptr`** | 共享 | 可拷贝 / 可移动 | 原子强/弱计数 | 2 倍指针 + 控制块 | `std::make_shared<T>()` | 多方共同持有且无法确定谁最后释放 |
| **`weak_ptr`** | 非拥有观察 | 可拷贝 / 可移动 | 仅弱计数 | 2 倍指针 | 由 `shared_ptr` 构造 | 打破循环引用、缓存、观察者模式 |

**常用成员函数速查**：

| 成员函数 | 适用类型 | 作用 |
| :--- | :--- | :--- |
| `get()` | `unique_ptr` / `shared_ptr` | 获取底层裸指针（**仅观察，切勿手动 `delete`**） |
| `reset(p)` | `unique_ptr` / `shared_ptr` / `weak_ptr` | 释放或解除当前托管对象，改为接管 `p`（默认置空） |
| `release()` | `unique_ptr` | 放弃所有权并返回裸指针（不销毁对象，交由调用方负责） |
| `use_count()` | `shared_ptr` / `weak_ptr` | 返回当前强引用计数（常用于调试，勿作多线程逻辑判断） |
| `lock()` / `expired()` | `weak_ptr` | 原子地提升为临时 `shared_ptr` / 检查托管对象是否已销毁 |

**现代 C++ 资源选型优先级**：
1. **直接栈对象**（无动态需求时的绝对首选）
2. **`std::unique_ptr`**（90% 以上的堆资源管理场景）
3. **`std::shared_ptr` + `std::weak_ptr`**（确需共享所有权时使用）
4. **裸指针 / 引用**：仅用于**非拥有（Non-owning）**的函数参数传递与临时访问，不再承担 `delete` 职责。

## 避坑与面试要点

- **禁止用同一个裸指针构造多个 `shared_ptr`**：`Entity* raw = new Entity(); shared_ptr<Entity> a(raw), b(raw);` 会创建两份独立控制块，析构时触发**二次释放（Double Free）**崩溃；始终使用 `make_shared` 并通过拷贝 `shared_ptr` 共享。
- **`shared_ptr` 的循环引用陷阱**：只要形成 `shared_ptr` 闭环（如双向链表、父子节点互指、回调捕获自身），引用计数就永远 ≥ 1 导致泄漏，必须在“从属/反向”一侧改用 `weak_ptr`。
- **异常安全与 `make_unique` / `make_shared`**：在 `Foo(shared_ptr<A>(new A), Bar())` 中，若 `new A` 先执行而 `Bar()` 抛异常，老标准下可能泄漏；使用 `make_*` 可彻底规避（且 `make_shared` 合并对象与控制块内存，唯一小代价是存在存活 `weak_ptr` 时内存块需等弱计数也归 0 才归还操作系统）。
- **`shared_ptr` 的线程安全性（高频面试题）**：控制块的**引用计数增减是原子的（线程安全）**；但多个线程并发读写同一个 `shared_ptr` 对象本身，或并发修改其指向的目标对象，**都不是线程安全的**，仍需加锁保护。
- **`std::move` 后的 `unique_ptr` 为空**：转移所有权后原指针自动变为 `nullptr`，切勿继续解引用。
