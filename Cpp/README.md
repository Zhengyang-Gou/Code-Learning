# C++ 学习笔记（The Cherno 系列精简重构版）

> 由原 01–70 节（69 篇）合并精简并按知识体系重排为 **7 大专题、37 篇高密度笔记**，每篇顶部均保留原课程集数对照。

---

## 目录总览

| 目录 | 专题 | 篇数 | 核心内容 |
| --- | --- | :---: | --- |
| [`01_Basics`](01_Basics/) | 基础语法、作用域与位运算 | 8 | 变量、控制流、函数与头文件、枚举、static、命名空间、宏与位运算 |
| [`02_Memory_And_Pointers`](02_Memory_And_Pointers/) | 指针、引用与内存管理 | 3 | 指针与引用、栈与堆/new、对象生命周期（RAII）与智能指针 |
| [`03_OOP`](03_OOP/) | 面向对象与类设计 | 7 | 类基础与可见性、构造析构与初始化列表、const/mutable、explicit、运算符重载、继承多态虚析构与单例 |
| [`04_Containers_And_Strings`](04_Containers_And_Strings/) | 数组、字符串与 STL 容器 | 6 | 原生数组/std::array/二维数组、vector 优化、string/SSO/string_view、迭代器、Map 与排序 |
| [`05_Types_And_Templates`](05_Types_And_Templates/) | 模板、可调用对象与类型系统 | 4 | 模板、函数指针与 Lambda、类型双关与 union、C++ 四大类型转换 |
| [`06_Modern_Cpp`](06_Modern_Cpp/) | 现代 C++ 特性与移动语义 | 5 | auto、多返回值与结构化绑定、optional/variant/any、左右值与移动语义、现代 C++ 安全准则 |
| [`07_Concurrency_And_Tooling`](07_Concurrency_And_Tooling/) | 并发、性能分析与工程工具 | 4 | std::thread 与 std::async、计时与基准测试、预编译头文件、断点调试 |

---

## 完整目录

### 01_Basics（基础语法、作用域与位运算 · 8 篇）
- [01 - 变量与数据类型](01_Basics/01_Variables_And_Data_Types.md)
- [02 - 控制流与三元运算符](01_Basics/02_Control_Flow_And_Ternary.md)
- [03 - 函数、声明与头文件](01_Basics/03_Functions_And_Header_Files.md)
- [04 - 枚举（enum 与 enum class）](01_Basics/04_Enums.md)
- [05 - static 关键字全解](01_Basics/05_Static_Keyword.md)
- [06 - 命名空间与使用规范](01_Basics/06_Namespaces.md)
- [07 - 宏与条件编译](01_Basics/07_Macros.md)
- [08 - 二进制与位运算符](01_Basics/08_Binary_And_Bitwise.md)

### 02_Memory_And_Pointers（指针、引用与内存管理 · 3 篇）
- [01 - 指针、引用与箭头操作符](02_Memory_And_Pointers/01_Pointers_References_And_Arrow.md)
- [02 - 栈/堆内存、对象实例化与 new/delete](02_Memory_And_Pointers/02_Stack_Heap_And_New.md)
- [03 - 对象生命周期、RAII 与智能指针](02_Memory_And_Pointers/03_Object_Lifetime_And_Smart_Pointers.md)

### 03_OOP（面向对象与类设计 · 7 篇）
- [01 - 类、结构体、可见性与 this 指针](03_OOP/01_Classes_Visibility_And_This.md)
- [02 - 构造、析构与成员初始化列表](03_OOP/02_Constructors_Destructors_And_Initializer_Lists.md)
- [03 - const 与 mutable](03_OOP/03_Const_And_Mutable.md)
- [04 - 隐式转换与 explicit 关键字](03_OOP/04_Explicit_And_Implicit_Conversion.md)
- [05 - 运算符重载](03_OOP/05_Operator_Overloading.md)
- [06 - 继承、多态、接口与虚析构函数](03_OOP/06_Inheritance_Polymorphism_And_Virtual_Destructor.md)
- [07 - 单例模式（Singleton）](03_OOP/07_Singleton.md)

### 04_Containers_And_Strings（数组、字符串与 STL 容器 · 6 篇）
- [01 - 原生数组、std::array 与多维数组](04_Containers_And_Strings/01_Arrays_StdArray_And_2D_Arrays.md)
- [02 - std::vector 与性能优化](04_Containers_And_Strings/02_Vector_And_Optimization.md)
- [03 - std::string、SSO 与 std::string_view](04_Containers_And_Strings/03_Strings_SSO_And_StringView.md)
- [04 - 迭代器（Iterators）](04_Containers_And_Strings/04_Iterators.md)
- [05 - std::map 与 std::unordered_map](04_Containers_And_Strings/05_Maps.md)
- [06 - std::sort 排序](04_Containers_And_Strings/06_Sorting.md)

### 05_Types_And_Templates（模板、可调用对象与类型系统 · 4 篇）
- [01 - 模板（Templates）](05_Types_And_Templates/01_Templates.md)
- [02 - 函数指针与 Lambda 表达式](05_Types_And_Templates/02_Function_Pointers_And_Lambdas.md)
- [03 - 类型双关与 union](05_Types_And_Templates/03_Type_Punning_And_Unions.md)
- [04 - C++ 类型转换与 RTTI](05_Types_And_Templates/04_Casting_And_Dynamic_Cast.md)

### 06_Modern_Cpp（现代 C++ 特性与移动语义 · 5 篇）
- [01 - auto 类型推导](06_Modern_Cpp/01_Auto.md)
- [02 - 多返回值与结构化绑定](06_Modern_Cpp/02_Multiple_Return_And_Structured_Bindings.md)
- [03 - C++17 optional / variant / any](06_Modern_Cpp/03_Optional_Variant_And_Any.md)
- [04 - 左值右值、移动语义与 std::move](06_Modern_Cpp/04_Lvalues_Rvalues_And_Move_Semantics.md)
- [05 - 现代 C++ 安全编程要点](06_Modern_Cpp/05_Modern_Cpp_Safety.md)

### 07_Concurrency_And_Tooling（并发、性能分析与工程工具 · 4 篇）
- [01 - 并发基础：std::thread 与 std::async](07_Concurrency_And_Tooling/01_Threads_And_Async.md)
- [02 - 计时与基准测试](07_Concurrency_And_Tooling/02_Timing_And_Benchmarking.md)
- [03 - 预编译头文件（PCH）](07_Concurrency_And_Tooling/03_Precompiled_Headers.md)
- [04 - 断点调试技巧](07_Concurrency_And_Tooling/04_Debugging_And_Breakpoints.md)
