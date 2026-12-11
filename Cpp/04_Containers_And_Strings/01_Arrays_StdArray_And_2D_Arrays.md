# 01 - 原生数组、std::array 与多维数组

> 整理自 The Cherno C++ 系列：原第 17、39、46 节

## 核心概念

数组在内存中分配一整块**连续存储空间**，消除独立变量散落分布的开销，也是 CPU 缓存最友好的基础数据结构。

- **数组与指针本质**：原生数组名即首元素地址（`arr == &arr[0]`），索引运算 `arr[i]` 底层等价于指针偏移与解引用 `*(arr + i)`。
- **现代静态数组 `std::array`**：C++11 引入的编译期定长容器，零额外运行时开销，弥补原生 C 数组接口简陋与传参退化缺陷。
- **多维数组的线性本质**：物理内存本质是一维线性的，所谓 2D/3D 数组只是通过坐标公式映射线性内存；C++ 默认采用**行主序（Row-Major）**逐行连续排列。

## 关键语法与机制

### 1. 原生 C 数组与指针退化（Decay）

原生数组在定义作用域内可用 `sizeof(arr) / sizeof(arr[0])` 计算元素个数；但**一旦作为函数参数传递，立刻退化为普通指针 `T*`**，丢失长度信息：

```cpp
int example[5];                                   // 栈上分配 5 个连续 int
int count = sizeof(example) / sizeof(example[0]); // 仅在本地作用域有效：结果为 5

void Print(int* arr, size_t size);                // 形参写成 int arr[] 同样退化为 int*，必须额外传长度
```

### 2. 现代静态数组 `std::array`

头文件 `#include <array>`，声明形式为 `std::array<T, N>`：

- **长度属于类型的一部分**：`std::array<int, 5>` 与 `std::array<int, 10>` 是完全不同的两种类型，编译期确定且无法扩容。
- **完整 STL 接口与零额外开销**：内置 `.size()`、`.at(i)`（带越界检查）、`.fill(val)`、`.data()`（取底层裸指针兼容 C 接口）及 `.begin()` / `.end()`，直接支持范围 `for` 和 `std::sort` 等算法。
- **模板泛化传参**：因长度属于类型，接收任意长度的 `std::array` 需借助模板并配合 `const&` 避免整块数组拷贝（也可固定元素类型仅泛化长度 `template <size_t N>`）。

### 3. 多维数组与一维化（缓存局部性）

动态 2D 数组有两种经典堆分配方式，内存布局与缓存命中率天差地别：

```text
// 方式 A：int** 指针数组（1 + height 次堆分配，各行地址散落，极易 Cache Miss）
array (int**) ─┬─> row 0: [0][1][2][3]   (堆地址 0x1040)
               ├─> row 1: [0][1][2][3]   (堆地址 0x28A0)
               └─> row 2: [0][1][2][3]   (堆地址 0x1F00)

// 方式 B：一维化连续存储（仅 1 次分配，整块连续，顺着 Cache Line 极速预取）
grid (int*) ──> [row 0: 0 1 2 3 | row 1: 0 1 2 3 | row 2: 0 1 2 3]
```

- **一维映射公式（行主序）**：
  - 2D 坐标 `(x, y)`：`index = x + y * width`（`y` 为行，`x` 为列）
  - 3D 坐标 `(x, y, z)`：`index = x + y * width + z * width * height`
- **行主序 vs 列主序**：C++ 默认行主序（按行连续）；部分图形 API / 数学库（如 OpenGL / GLM）采用列主序，跨库传递矩阵数据时需留意内存布局。
- **现代工程写法**：用 `std::vector<int>(width * height)` 替代裸 `new int[width * height]`，兼具单次连续分配与 RAII 自动释放。

## 精简示例

```cpp
#include <algorithm>
#include <array>
#include <iostream>
#include <vector>

// 模板 + 常量引用：接收任意元素类型与编译期长度的 std::array
template <typename T, size_t N>
void PrintArray(const std::array<T, N>& arr) {
    for (const auto& val : arr)
        std::cout << val << ' ';
    std::cout << '\n';
}

// 若元素类型固定，也可仅泛化长度 N
template <size_t N>
void FillSequential(std::array<int, N>& arr) {
    for (size_t i = 0; i < arr.size(); ++i)
        arr[i] = static_cast<int>(i + 1);
}

int main() {
    // 1. std::array：兼容 STL 算法与现代接口
    std::array<int, 5> nums = { 5, 3, 1, 4, 2 };
    std::sort(nums.begin(), nums.end());
    PrintArray(nums);

    // 2. 一维化 2D 网格（推荐：单次连续分配 + 自动释放）
    constexpr int width = 4, height = 3;
    std::vector<int> grid(width * height);
    auto at2D = [&](int x, int y) -> int& { return grid[x + y * width]; };

    // 外层 y（行）、内层 x（列）：顺着行主序连续访问内存
    for (int y = 0; y < height; ++y) {
        for (int x = 0; x < width; ++x) {
            at2D(x, y) = y * 10 + x;
        }
    }

    // 3. 3D 坐标一维化示意（例如体素/三维网格）
    constexpr int depth = 2;
    std::vector<int> volume(width * height * depth, 0);
    volume[1 + 2 * width + 1 * width * height] = 42;

    // 4. 反例对比：传统 int** 需要多次堆分配与逆序逐行释放
    int** jagged = new int*[height];
    for (int y = 0; y < height; ++y) jagged[y] = new int[width];
    for (int y = 0; y < height; ++y) delete[] jagged[y];
    delete[] jagged;
}
```

> **C++20 延伸**：若函数只想只读/读写任意连续内存（无论是原生数组、`std::array` 还是 `std::vector`），可用 `std::span<const T>` 统一接收，既不退化丢失长度，也无需为不同 `std::array` 长度实例化多份模板代码。

## 对比与选型

### 定长数组与动态数组

| 特性 | C 风格数组 `T[N]` | `std::array<T, N>` | `std::vector<T>` |
| :--- | :--- | :--- | :--- |
| **大小确定时机** | 编译期固定 | 编译期固定 | 运行期动态可变 |
| **内存位置** | 栈（局部） | 栈（随对象存放） | 堆（连续内存） |
| **获取长度** | 需 `sizeof` 手算 | `.size()` | `.size()` |
| **函数传参** | 退化为 `T*` 丢长度 | 不退化（需模板 + 引用） | `const std::vector<T>&` |
| **适用场景** | 仅 C 互操作 / 底层 | **固定大小数据首选** | 运行期定长或需增删扩容 |

### 二维数组实现方式

| 方案 | 分配次数 | 内存连续性 | Cache 局部性 | 内存管理 |
| :--- | :--- | :--- | :--- | :--- |
| 固定 `int a[H][W]` | 0（栈） | 连续 | 极佳 | 自动（大数组易栈溢出） |
| `int**` 指针数组 | `1 + H` 次堆分配 | 各行分散 | 差（多一层解引用） | 繁琐，易泄漏（仅锯齿数组用） |
| **一维 `vector<T>(W*H)`** | **1 次堆分配** | **完全连续** | **极佳** | **RAII 自动释放（工程首选）** |

## 避坑与面试要点

- **数组退化陷阱**：原生数组传参（哪怕形参写成 `int arr[]`）都会退化为 `int*`，函数内用 `sizeof(arr) / sizeof(int)` 测出的是指针大小（64 位下 8B），无法得到真实长度。
- **栈溢出风险**：`std::array` 与栈上固定 2D 数组均占用线程栈（通常仅 1–8 MB），大尺寸图像、地图或矩阵务必分配在堆上（优先 `std::vector`）。
- **`int**` 不是真正的 2D 数组**：它本质是“指向指针数组的指针”，各行堆地址随机分布；性能敏感场景（图像处理、棋盘/瓦片地图、矩阵运算）务必一维化存储。
- **遍历顺序决定缓存命中率**：行主序下，外层 `y` 内层 `x` 顺序访问步长为 1；若写成外层 `x` 内层 `y`，每次跨越 `width` 个元素，大数据量下会因高频 Cache Miss 慢上数倍。
- **默认选型原则**：编译期定长小数组一律用 `std::array` 替代 C 数组；其余一律用 `std::vector`（多维则一维化并用辅助函数/类封装 `(x, y)` 索引）。
