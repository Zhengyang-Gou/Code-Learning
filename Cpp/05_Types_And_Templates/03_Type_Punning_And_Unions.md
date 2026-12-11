# 03 - 类型双关与 union

> 整理自 The Cherno C++ 系列：原第 48、49 节

## 核心概念

在底层视角下，**内存本身只是一串原始字节（Bytes），变量的“类型”决定了编译器如何解释这串字节**。

- **类型双关（Type Punning）**：绕过正常类型转换，直接把同一块内存按另一种类型来读取或操作（关注底层位模式 Bit Pattern，而非数学数值转换）。
- **`union`（联合体）**：一种特殊复合类型，其所有成员从同一地址开始**共享同一块内存**。`sizeof(union)` 取决于最大成员的大小（并满足最大对齐要求），逻辑上同一时刻通常只应有一个**活跃成员（Active Member）**。

---

## 关键语法与机制

### 1. 指针强转双关与严格别名风险

常见底层写法是通过指针强转直接重解释内存，或转成 `char*` 按字节偏移访问结构体成员：

```cpp
float f = 3.14f;
int bits = *(int*)&f;                          // C 风格指针双关
int bits2 = *reinterpret_cast<int*>(&f);       // C++ 风格指针双关
```

**严格别名规则（Strict Aliasing Rule）风险**：
- C++ 标准允许通过 `char*`、`unsigned char*`、`std::byte*` 检查任意对象的原始字节；但通过不兼容类型指针（如用 `int*` 读写 `float` 对象）解引用属于**未定义行为（UB）**。
- 开启 `-O2`/`-O3` 优化时，编译器会假设 `int*` 与 `float*` 绝不指向同一块内存，从而可能重排读写或缓存旧值导致隐蔽 Bug；此外还可能触发内存对齐（Alignment）违规。

### 2. `union` 内存共享与多视图封装

与 `struct` 为每个成员分配独立空间不同，`union` 所有成员重叠在同一起始地址。图形/引擎开发中常将**匿名 `union` 与匿名 `struct`** 组合，为同一组连续数据提供多套访问语义（例如 `Vector4` 同时支持坐标、子向量与数组下标访问）。

> **标准注意**：在标准 C++ 中，向 `union` 写入成员 A 后直接读取非活跃成员 B（Union Punning）同样属于 UB（C99 允许，但 C++ 仅对标准布局 `struct` 的公共初始序列有特例；此外匿名 `struct` 属于主流编译器扩展，非严格标准 C++）。

### 3. 现代 C++ 安全替代方案

- **位模式重解释（C++11–17）**：使用 `std::memcpy(&dst, &src, sizeof(dst))`。它不通过异构指针解引用，完全符合严格别名规则，且现代编译器会将其直接优化为单条寄存器指令，零额外开销。
- **位模式重解释（C++20）**：直接使用 `<bit>` 中的 `std::bit_cast<int>(value)`，在编译期检查源/目标类型大小相等且可平凡拷贝（Trivially Copyable），并支持 `constexpr`。
- **多选一类型存储（C++17）**：若只是需要一个变量保存“多种类型之一”，用 `std::variant<int, float, std::string>` 替代裸 `union`（自带活跃类型标签，自动调用构造与析构）。

---

## 精简示例

```cpp
#include <bit>      // C++20 std::bit_cast
#include <cstring>  // std::memcpy
#include <iostream>

struct Entity { int x, y; };
struct Vector2 { float x, y; };

struct Vector4
{
    union
    {
        struct { float x, y, z, w; };   // 视图 1：独立分量
        struct { Vector2 a, b; };       // 视图 2：拆成两个 Vector2
        float values[4];                // 视图 3：数组下标访问
    };
};

int main()
{
    // 1. 数值转换 vs 安全位模式重解释
    float pi = 3.14f;
    int truncated = static_cast<int>(pi);         // 数值转换：结果 3
    int bitsMemcpy = 0;
    std::memcpy(&bitsMemcpy, &pi, sizeof(float)); // C++11/17 安全写法
    int bitsCast = std::bit_cast<int>(pi);        // C++20 安全写法（与 bitsMemcpy 一致）
    std::cout << "truncated=" << truncated << ", bits=0x" << std::hex << bitsCast << std::dec << '\n';

    // 2. 合法逐字节查看原始内存（char* / unsigned char* 豁免严格别名规则）
    Entity e{ 5, 8 };
    const auto* rawBytes = reinterpret_cast<const unsigned char*>(&e);
    std::cout << "First byte of Entity: " << static_cast<int>(rawBytes[0]) << '\n';

    // 3. union 共享内存多视图
    Vector4 v = { 1.0f, 2.0f, 3.0f, 4.0f };
    v.z = 500.0f;
    std::cout << "b=(" << v.b.x << ", " << v.b.y << "), values[2]=" << v.values[2] << '\n';
}
```

---

## 对比与选型

| 方式 | 内存模型 / 语义 | 标准安全性 | 典型适用场景 |
| :--- | :--- | :--- | :--- |
| **`reinterpret_cast` 指针双关** | 强行按新类型解引用原地址 | 易触发严格别名与对齐 UB | 仅限 `char*`/`std::byte*` 查看字节或硬件/C API 底层 |
| **裸 `union`** | 多成员共享同一起始内存 | 读非活跃成员在 C++ 中为 UB | 数学库向量多视图、极限紧凑底层结构 |
| **`std::memcpy` / `std::bit_cast`** | 按字节复制位模式到目标类型 | **完全符合标准（零开销）** | 浮点位操作、哈希、底层协议编解码 |
| **`std::variant`（C++17）** | 带类型标签的安全联合体 | **类型安全，支持非平凡类型** | 业务层“多类型之一”值表达（替代 Tagged Union） |

---

## 避坑与面试要点

1. **严格区分“值转换”与“位重解释”**：`static_cast<int>(3.14f)` 做数学截断得到 `3`；位双关读取的是 IEEE 754 浮点二进制编码 `0x4048f5c3`，两者语义完全不同。
2. **不要害怕 `std::memcpy` 的性能开销**：面对定长基础类型（如 `float` ↔ `int`），GCC/Clang/MSVC 均会将其优化为直接寄存器传输，既避免严格别名 UB 又无额外函数调用成本。
3. **二进制序列化不要直接强转整个 `struct`**：结构体可能包含内存填充（Padding）、不同平台字节序（Endianness）差异，且含指针/虚表指针的对象直接 dump 内存毫无意义，应逐字段序列化。
4. **业务代码优先用 `std::variant` 而非裸 `union`**：裸 `union` 不会记录当前活跃成员，且存放 `std::string` 等非平凡类型时需手动调用定位 `new` 与析构函数，极易出错。
