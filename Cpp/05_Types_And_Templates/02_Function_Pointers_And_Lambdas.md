# 02 - 函数指针与 Lambda 表达式

> 整理自 The Cherno C++ 系列：原第 40、41 节

## 核心概念

函数编译后对应内存代码段中的一段机器指令，因此函数本身拥有入口地址，可以像数据一样被保存、传递与间接调用——这就是 **回调（Callback）** 机制的基础，用于将“遍历/调度骨架”与“具体执行行为”解耦。

- **函数指针（Function Pointer）**：存放函数入口地址的原始指针，签名必须与目标函数严格匹配，无法携带局部状态。
- **Lambda 表达式（C++11）**：可在调用现场就地定义的匿名可调用对象。编译器会为其生成一个唯一的匿名类（Closure Type）并重载 `operator()`，支持**捕获外部作用域变量**，是现代 C++ 编写回调与配合 STL 算法的首选。

---

## 关键语法与机制

### 1. 函数指针语法与类型别名

普通函数名在赋值或传参时会自动退化为函数指针（`HelloWorld` 代表地址，`HelloWorld()` 代表调用）：

```cpp
void (*funcPtr)(int) = PrintValue;       // 原始声明：返回 void、接收 int 的函数指针
using IntCallback = void(*)(int);        // 推荐：现代 C++ using 别名（比 typedef 更直观）
auto autoFunc = PrintValue;              // 局部快速保存，底层仍为 void(*)(int)
```

调用时 `funcPtr(5)` 与 `(*funcPtr)(5)` 完全等价，日常直接写 `funcPtr(5)` 即可。

### 2. Lambda 语法与捕获列表

完整结构为 `[捕获列表](参数列表) mutable -> 返回类型 { 函数体 }`（返回类型通常可自动推导，多分支返回类型不一致时再显式写 `-> Type`）：

| 捕获写法 | 含义 | 说明 |
| :--- | :--- | :--- |
| `[]` | 不捕获任何外部变量 | 无状态，**可隐式转换为同签名函数指针** |
| `[a]` / `[&a]` | 按值 / 按引用捕获 `a` | 值捕获为定义时的拷贝；引用捕获指向原变量 |
| `[=]` / `[&]` | 默认按值 / 按引用捕获 | 仅实际在函数体内用到的局部变量会被捕获 |
| `[a, &b]` / `[=, &b]` | 混合捕获 | 精确区分只读副本与需修改的外部变量 |
| `[this]` / `[*this]` | 捕获当前对象指针 / 副本 | 成员函数内访问类成员（`*this` 为 C++17） |

### 3. Lambda 底层本质与 `mutable`

Lambda 并非运行时魔法，编译器会将其展开为一个**匿名闭包类（Closure Class）**，捕获变量变为成员变量，函数体变为 `operator()`：

```cpp
// [a](int x) { return a + x; } 在编译期大致等价于：
struct __AnonymousLambda
{
    int a;                                       // 按值捕获成为成员变量
    int operator()(int x) const { return a + x; } // 默认带 const，禁止修改值捕获成员
};
```

- 因为 `operator()` **默认带 `const`**，所以按值捕获进来的副本默认只读。
- 加上 `mutable` 会移除 `operator()` 的 `const` 限定，允许修改**闭包内部的那份副本**，但不会影响外部原变量。
- **C++14 补充**：支持泛型 Lambda（形参写 `auto`，底层生成模板 `operator()`）以及初始化捕获（如 `[ptr = std::move(uptr)]` 实现移动捕获）。

### 4. `std::function` 与有状态回调

裸函数指针 `void(*)(int)` 只存一个代码地址，**无法接收带捕获列表的 Lambda**（因为捕获变量需要额外对象空间保存状态）。解决方式有两种：

1. **`std::function<void(int)>`**（`<functional>`）：通用多态可调用包装器（通过类型擦除机制），可统一接收普通函数、函数指针、带捕获 Lambda 和仿函数。
2. **函数模板参数**（`template<typename Func> void ForEach(..., Func func)`）：零额外开销，编译器直接内联闭包调用，适合高频热路径。

---

## 精简示例

```cpp
#include <functional>
#include <iostream>
#include <vector>

void PrintRaw(int value) { std::cout << "Raw: " << value << '\n'; }

// 1. 裸函数指针回调：仅支持普通函数或无捕获 Lambda
using RawCallback = void(*)(int);
void ForEachRaw(const std::vector<int>& values, RawCallback func)
{
    for (int v : values)
        func(v);
}

// 2. std::function 回调：支持任意可调用对象（含带捕获 Lambda）
void ForEach(const std::vector<int>& values, const std::function<void(int)>& func)
{
    for (int v : values)
        func(v);
}

int main()
{
    std::vector<int> values = { 1, 5, 4, 2, 3 };

    ForEachRaw(values, PrintRaw);
    ForEachRaw(values, [](int v) { std::cout << v << ' '; }); // 无捕获可退化为函数指针
    std::cout << '\n';

    int threshold = 3;
    int count = 0;
    // 混合捕获：按值读 threshold，按引用累加 count
    ForEach(values, [threshold, &count](int v)
    {
        if (v > threshold)
            ++count;
    });
    std::cout << "Greater than 3: " << count << '\n'; // 输出 2

    // mutable：允许修改按值捕获的内部副本，外部变量保持不变
    int base = 5;
    auto copyMutate = [base]() mutable
    {
        base += 10;
        std::cout << "Inside lambda: " << base << '\n'; // 15
    };
    copyMutate();
    std::cout << "Outside lambda: " << base << '\n';    // 仍为 5
}
```

---

## 对比与选型

| 对比维度 | 裸函数指针 | `std::function` | 模板泛型回调（`template<typename F>`） |
| :--- | :--- | :--- | :--- |
| **接收带捕获 Lambda** | 不支持（仅 `[]` 可转换） | 支持 | 支持 |
| **运行期开销** | 间接调用，难内联 | 类型擦除间接调用（大捕获可能堆分配） | **零开销，编译器可完全内联** |
| **统一存入容器** | 可存（同签名） | 可存（异构可调用对象统一类型） | 不可直接存（每个 Lambda 类型唯一） |
| **典型场景** | 对接 C API、无状态回调 | 事件系统、回调注册表、接口隔离 | STL 算法、`ForEach` 等热路径 |

---

## 避坑与面试要点

1. **警惕引用捕获导致悬空引用（Dangling Reference）**：若 Lambda 被异步延迟执行或返回到作用域之外，捕获的局部变量已销毁，解引用 `[&]` / `[&x]` 会直接引发未定义行为（UB）；跨生命周期传递务必按值捕获。
2. **慎用默认捕获 `[=]` 与 `[&]`**：显式列出捕获变量能避免意外捕获无关状态。特别注意在成员函数中 `[=]` 实际捕获的是 `this` 指针而非对象成员副本，对象析构后调用仍会悬空（C++20 已弃用 `[=]` 隐式捕获 `this`）。
3. **每个 Lambda 都有独一无二的匿名类型**：即使两个 Lambda 参数和函数体完全一致，它们的类型也互不相同，因此局部必须用 `auto` 接收，跨函数存储则借助 `std::function`。
4. **理解 `mutable` 的作用域**：`mutable` 修改的是该 Lambda 对象内部保存的成员变量副本；多次调用同一个 `mutable` Lambda 会累积修改这份内部状态，但始终不影响外部原变量。
5. **警惕 `std::function` 的小对象优化（SOO）边界**：当捕获状态较小（如 1–2 个指针/整数）时，`std::function` 通常存放在栈内缓冲区；一旦捕获大型对象超出阈值，会触发堆内存动态分配，热路径应优先使用模板参数传递 Lambda。
