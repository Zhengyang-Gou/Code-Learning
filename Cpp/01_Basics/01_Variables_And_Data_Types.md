# 01 - 变量与数据类型

> 整理自 The Cherno C++ 系列：原第 01 节

## 核心概念

变量的本质是**内存中的一块命名区域**，而数据类型决定了编译器对这块内存的两个核心认知：

1. **占用大小**：分配多少字节（可用编译期运算符 `sizeof(T)` 查询）。
2. **解释方式**：如何解读这些二进制位（有符号整数、无符号整数、IEEE 754 浮点数或字符）。

## 关键语法与机制

### 1. 基本内置类型速查（常见 64 位平台）

| 分类 | 关键字 | 典型大小 | 取值范围 / 精度 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| **布尔** | `bool` | 1 byte | `false`(0) / `true`(1) | 最小可寻址单位为字节 |
| **字符/整数** | `char` / `unsigned char` | 1 byte | -128 ~ 127 / 0 ~ 255 | 既可存 ASCII 字符也可作小整数 |
| **短整型** | `short` / `unsigned short` | 2 bytes | -32,768 ~ 32,767 / 0 ~ 65,535 | 节省内存的整数类型 |
| **整型** | `int` / `unsigned int` | 4 bytes | -2³¹ ~ 2³¹-1 / 0 ~ 2³²-1 | 最常用默认整型 |
| **长长整型** | `long long` / `unsigned long long` | 8 bytes | -2⁶³ ~ 2⁶³-1 / 0 ~ 2⁶⁴-1 | 大整数与时间戳 |
| **单精度浮点** | `float` | 4 bytes | ~6–7 位有效数字 | 字面量需加后缀 `f`，如 `5.5f` |
| **双精度浮点** | `double` | 8 bytes | ~15–17 位有效数字 | 小数字面量默认类型，如 `5.5` |

### 2. 字面量后缀与固定宽度整数

- **无符号与长整型后缀**：`u`（无符号）、`ll`（`long long`）、`ull`（`unsigned long long`），浮点后缀 `f`（`float`）。
- **固定宽度整数（`<cstdint>`）**：标准只保证 `sizeof(char) == 1 <= short <= int <= long <= long long`（例如 `long` 在 Windows 为 4B，在 Linux/macOS 为 8B）。需要精确位宽（网络协议、文件格式、嵌入式）时，优先使用 `int8_t`、`uint16_t`、`int32_t`、`uint64_t` 及表示大小/索引的 `size_t`。

## 精简示例

```cpp
#include <cstdint>
#include <iostream>

int main() {
    // 1. 常用基本类型（推荐列表初始化 {}，可防止隐式窄化丢失精度）
    char c = 'A';                   // 1 byte，底层即整数 65
    unsigned char byteVal = 255;    // 1 byte，无符号翻倍正数上限
    int count{42};                  // 4 bytes
    long long bigNum = 100'000'000'000LL; // C++14 单引号数字分隔符

    // 2. 浮点与布尔
    float f = 5.5f;                 // 带 f 后缀，避免从 double 隐式转换
    double d = 5.5;                 // 默认 double
    bool isReady = true;            // 1 byte

    // 3. 跨平台固定宽度整数
    uint32_t mask = 0xFF00u;
    size_t memSize = sizeof(bigNum);

    std::cout << "sizeof(bool)=" << sizeof(bool)
              << ", sizeof(double)=" << sizeof(double)
              << ", bigNum bytes=" << memSize << '\n';
    return 0;
}
```

## 对比与选型

| 需求场景 | 推荐类型 | 原因 |
| :--- | :--- | :--- |
| 常规计数与运算 | `int` / `int64_t` | 避免无符号减法下溢，运算直观 |
| 容器大小、数组索引、`sizeof` | `size_t` | 与标准库接口一致，适配 32/64 位平台 |
| 协议、序列化、位操作 | `uint8_t` / `uint32_t` / `uint64_t` | 明确字节宽度，无符号位操作无符号位扩展隐患 |
| 通用小数计算 | `double`（图形/SIMD 批处理用 `float`） | `double` 精度更高；GPU/大规模数组用 `float` 省带宽 |

## 避坑与面试要点

- **`bool` 占 1 字节而非 1 bit**：CPU 按字节寻址，单个 `bool` 至少占 1 byte；若需极致压缩大量布尔标志，使用位掩码或 `std::bitset`。
- **有符号溢出是 UB，无符号溢出是回绕**：有符号整数溢出属于未定义行为（Undefined Behavior），编译器可基于“不会溢出”做激进优化；无符号整数溢出则严格按 2ⁿ 取模。
- **警惕有符号与无符号混用**：例如 `int a = -1; unsigned int b = 1; a < b` 为 `false`，因为 `a` 会被隐式提升为极大的无符号数。
- **浮点比较不要直接用 `==`**：浮点数存在二进制舍入误差（如 `0.1 + 0.2 != 0.3`），应使用差值小于阈值 `std::abs(a - b) < eps`。
- **局部变量未初始化含垃圾值**：栈上未初始化的内置类型变量读取即为 UB，务必在声明时初始化。
