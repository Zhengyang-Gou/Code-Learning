# 01 - 模板（Templates）

> 整理自 The Cherno C++ 系列：原第 35 节

## 核心概念

模板（Template）是 C++ **泛型编程（Generic Programming）** 的核心机制：将“类型”甚至“编译期常量”作为参数，只编写一份通用逻辑，由编译器按实际使用场景自动生成对应版本的代码。

- **编译期蓝图，而非运行时万能函数**：模板本身不直接编译成一份运行时处理任意类型的机器码，而是作为代码生成蓝图（Blueprint）。
- **按需实例化（On-Demand Instantiation）**：编译器在编译阶段遇到具体的模板调用（如 `Print(5)`、`Print(5.5f)`）时，才将模板参数替换为具体类型并生成独立的函数或类定义。未被实例化的模板代码甚至不会被完整生成到目标文件中。

---

## 关键语法与机制

### 1. 函数模板与类型推导

使用 `template<typename T>` 声明类型占位符。在模板参数列表中 `typename` 与 `class` 等价（现代 C++ 推荐 `typename` 以明确语义），但在访问依赖类型的嵌套类型时必须使用 `typename`（如 `typename T::value_type`）：

- **自动推导**：调用 `Print(5)` 时，编译器根据实参自动推导 `T = int`，等价于实例化出独立函数 `void Print(const int&)`。
- **显式指定**：当参数类型存在歧义（如 `std::max<double>(1, 2.5)`）、无法从形参推导（如仅用于返回类型）或需强制转换时，可显式指定 `Print<float>(5)`。

### 2. 类模板

将类的成员变量或接口类型参数化，消除 `IntPrinter`、`StringPrinter` 这类结构完全一致的重复类定义：

- 实例化类模板时需指定模板实参，例如 `Printer<std::string> p("Hello");`（C++17 起支持由构造函数参数自动推导类模板实参 CTAD，如 `Printer p(5);`）。
- 支持**默认模板参数**（如 `template<typename T = int>`）与**模板特化**（为特定类型提供定制实现）。
- 类模板的成员函数也是**按需实例化**的：只有被实际调用到的成员函数才会被编译生成。

### 3. 非类型模板参数（Non-Type Template Parameters）

模板参数不仅可以是类型，还可以是**编译期常量值**（如整数、`std::size_t`、指针等）。典型应用是在栈上创建编译期定长数组（即标准库 `std::array<T, N>` 的核心原理）：

```cpp
template<typename T, int N>
class Array
{
private:
    T m_Array[N]; // N 为编译期常量，直接分配在栈上，零堆开销
public:
    int GetSize() const { return N; }
};
```

> 不同的非类型参数会产生**完全不同的类型**：`Array<int, 5>` 与 `Array<int, 10>` 是两个独立类。

---

## 精简示例

```cpp
#include <iostream>
#include <string>

// 1. 函数模板：一份逻辑适配多种类型
template<typename T>
void Print(const T& value)
{
    std::cout << value << '\n';
}

// 2. 类模板 + 非类型模板参数：编译期确定元素类型与栈数组长度
template<typename T, int N>
class Array
{
private:
    T m_Data[N]{};

public:
    int GetSize() const { return N; }
    T& operator[](int index) { return m_Data[index]; }
    const T& operator[](int index) const { return m_Data[index]; }
};

// 3. 编译期实例化示意：调用 Print(5) 与 Print(5.5f) 后，编译器分别生成独立版本
// void Print(const int& value)   { std::cout << value << '\n'; }
// void Print(const float& value) { std::cout << value << '\n'; }

int main()
{
    Print(5);                        // 自动推导 T = int
    Print(5.5f);                     // 自动推导 T = float
    Print<std::string>("Cherno");    // 显式指定 T = std::string

    Array<int, 5> arr;               // 编译器生成 int[5] 版本
    Array<double, 10> arr2;          // 生成完全独立的 double[10] 类
    arr[0] = 42;
    Print(arr.GetSize());            // 输出 5
    Print(arr[0]);                   // 输出 42
    Print(arr2.GetSize());           // 输出 10
}
```

---

## 对比与选型

| 维度 | 模板（编译期多态） | 虚函数（运行期多态） | `void*` 泛型（C 风格） |
| :--- | :--- | :--- | :--- |
| **类型检查时机** | 编译期强类型检查 | 编译期接口 + 运行期分派 | 无类型检查，易出错 |
| **运行时开销** | 零额外开销，极易内联 | 虚表查表与间接跳转开销 | 需手动强转，难以内联 |
| **二进制体积** | 多类型实例化可能引发代码膨胀 | 仅一份基类调用逻辑 | 体积小 |
| **适用场景** | 容器、算法、数学库、编译期尺寸 | 运行期才能确定具体对象类型 | 仅用于兼容底层 C 接口 |

---

## 避坑与面试要点

1. **模板定义通常必须放在头文件（`.h` / `.hpp`）中**：编译器在调用点需要看到完整实现才能完成实例化；若将实现分离到 `.cpp` 文件且未做显式实例化，链接阶段会报 `undefined reference`。
2. **两阶段查找与延迟报错**：模板中不依赖 `T` 的语法错误会立刻报错，但依赖 `T` 的语义错误（如对不支持 `<<` 的自定义类型调用 `Print`）只在实例化时暴露；多层嵌套模板报错极长，C++20 可用 `concepts` 约束模板参数来改善。
3. **警惕代码膨胀（Code Bloat）与编译耗时**：每种不同的类型或非类型常量组合（如 `Array<int, 5>` 与 `Array<int, 10>`）都会生成独立机器码，大型项目中过度使用模板会明显拖慢编译速度并增大可执行文件体积。
4. **模板参数推导不做隐式类型转换**：如 `template<typename T> T Add(T a, T b)` 调用 `Add(1, 2.5)` 会编译失败（`int` 与 `double` 推导冲突），需显式指定 `Add<double>(1, 2.5)` 或使用双类型参数。
5. **模板用于复用而非炫技**：仅当“算法或数据结构逻辑完全一致、只有类型或编译期常量变化”时使用模板；若逻辑本身差异较大，强行模板化只会破坏可读性。
