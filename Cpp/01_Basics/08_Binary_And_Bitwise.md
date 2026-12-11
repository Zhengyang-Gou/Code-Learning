# 08 - 二进制与位运算符

> 整理自 The Cherno C++ 系列：原第 69 节

## 核心概念

计算机底层以二进制位（**bit**，8 bits = 1 byte）表示一切数据。位运算符（Bitwise Operators）不把整数当作普通数值做加减乘除，而是直接对其**每一个 bit 逐位操作**。典型应用场景包括：**状态标志位（Bit Flags / Bitmask）**、权限控制、图形/网络协议字段打包与底层硬件寄存器操作。

## 关键语法与机制

### 1. 六大位运算符速查

| 运算符 | 名称 | 逐位规则 | 常见用途 |
| :--- | :--- | :--- | :--- |
| `&` | 按位与（AND） | 两 bit 均为 1 时结果为 1 | 检测某位、掩码提取、清零指定位 |
| `\|` | 按位或（OR） | 任一 bit 为 1 时结果为 1 | 组合多个标志位、置 1 指定位 |
| `^` | 按位异或（XOR） | 两 bit 不同时结果为 1 | 翻转指定位、简单校验/消重 |
| `~` | 按位取反（NOT） | `0 -> 1`，`1 -> 0` | 配合 `&` 构造清零掩码 |
| `<<` | 左移（Left Shift） | 高位丢弃，低位补 0 | 生成 `1u << k` 掩码；无符号下等价 × 2ᵏ |
| `>>` | 右移（Right Shift） | 低位丢弃，高位补 0（无符号） | 提取高位字段；无符号下等价 ÷ 2ᵏ |

> C++14 起支持二进制字面量与分隔符，如 `uint8_t val = 0b0000'0101;`（即十进制 `5`）；调试打印二进制可借助 `<bitset>` 的 `std::bitset<8>(val)`。

### 2. 位掩码（Bitmask）四大核心操作

假设使用 `1u << k` 定义第 `k` 位的掩码（例如 `Visible = 1u << 0`，`Alive = 1u << 1`，`Moving = 1u << 2`）：

- **置位（开启标志）**：`flags |= Visible;`
- **清位（关闭标志）**：`flags &= ~Visible;`
- **翻转（切换标志）**：`flags ^= Visible;`
- **检测（查询标志）**：`(flags & Visible) != 0`（检查多个标志**同时**开启：`(flags & (Visible | Alive)) == (Visible | Alive)`）。

## 精简示例

```cpp
#include <bitset>
#include <cstdint>
#include <iostream>

// 用无符号整型定义互斥的单 bit 标志位
constexpr uint32_t kVisible = 1u << 0; // 00000001
constexpr uint32_t kAlive   = 1u << 1; // 00000010
constexpr uint32_t kMoving  = 1u << 2; // 00000100

int main() {
    uint32_t flags = 0;

    // 1. 开启标志位（置 1）
    flags |= (kVisible | kAlive);
    std::cout << "init:   " << std::bitset<8>(flags) << '\n'; // 00000011

    // 2. 查询标志位（注意给 & 加括号）
    if ((flags & kVisible) != 0) std::cout << "Visible\n";
    if ((flags & kMoving) == 0)  std::cout << "Not moving\n";

    // 3. 清除标志位（先取反再按位与）
    flags &= ~kVisible;
    std::cout << "clear:  " << std::bitset<8>(flags) << '\n'; // 00000010

    // 4. 翻转标志位（异或）
    flags ^= kMoving;
    std::cout << "toggle: " << std::bitset<8>(flags) << '\n'; // 00000110

    // 5. 实战延伸：打包/解包 32 位 RGBA 颜色（每通道 8 bit）
    uint32_t rgba = 0xFF'80'40'FFu; // R=0xFF, G=0x80, B=0x40, A=0xFF
    uint8_t r = (rgba >> 24) & 0xFFu;
    uint8_t g = (rgba >> 16) & 0xFFu;
    uint8_t b = (rgba >> 8)  & 0xFFu;
    uint8_t a = rgba & 0xFFu;
    std::cout << "RGBA: " << +r << ',' << +g << ',' << +b << ',' << +a << '\n';
    return 0;
}
```

### 常用位运算高频技巧速查

| 目标 | 写法（`x` 为无符号整数） | 原理简述 |
| :--- | :--- | :--- |
| 判断奇偶 | `(x & 1u) != 0` | 最低位为 1 即奇数 |
| 判断是否为 2 的幂 | `x != 0 && (x & (x - 1)) == 0` | 2 的幂二进制中仅含一个 1 |
| 消除最低位的 1 | `x &= (x - 1)` | 常用于统计二进制 1 的个数（Brian Kernighan 算法） |

## 对比与选型

| 方案 | 内存占用 | 可读性 | 适用场景 |
| :--- | :--- | :--- | :--- |
| 多个 `bool` 成员 | 每个占 1 byte | 最高 | 状态数量少、非内存/协议敏感的常规业务逻辑 |
| `uint32_t` 位掩码 | 32 个状态仅 4 bytes | 中 | 游戏引擎实体状态、图形 API 参数、权限/协议标志 |
| `std::bitset<N>` | 紧致按位存储 | 较高 | 编译期已知大量固定 bit 集合，需便捷 `set/reset/count` |

## 避坑与面试要点

- **严禁混淆位运算符与逻辑运算符**：`&`/`|` 逐位运算且无短路，`&&`/`||` 做布尔逻辑判断且会短路（例如 `1 & 2` 结果为 `0`，而 `1 && 2` 结果为 `true`）。
- **清除标志位忘记取反**：`flags &= ~Visible` 才是清零 `Visible`；误写成 `flags &= Visible` 会把除 `Visible` 之外的其余标志全部抹掉。
- **位运算符优先级低于 `==` / `!=`**：`if (flags & kMoving == 0)` 会被解析为 `flags & (kMoving == 0)`！涉及位与和比较混用时**务必显式加括号** `if ((flags & kMoving) == 0)`。
- **一律优先对无符号整型做位运算**：对有符号负数移位可能触发未定义行为（UB）或依赖实现的符号位扩展；移位位数 `< 0` 或 ≥ 类型总位数同样是 UB。
- **避免为炫技滥用位运算**：现代编译器已能自动将 `x * 2` 优化为左移；若普通 `bool` 更清晰且无内存瓶颈，直接用 `bool`。
