# 02 - std::vector 与性能优化

> 整理自 The Cherno C++ 系列：原第 31、32 节

## 核心概念

`std::vector`（头文件 `#include <vector>`）是 C++ 标准库最常用的**动态连续数组**。对象本身轻量地存在栈上（通常维护 3 个成员：堆内存首指针、`size` 与 `capacity`，64 位下共 24 字节），实际元素连续存放在**堆内存**中，离开作用域自动释放，彻底解决原生数组定长与手动管理内存的痛点。

`std::vector` 性能优化的核心思想只有两句话：**减少不必要的堆内存重新分配，消除多余的对象拷贝**。

## 关键语法与机制

### 1. 基础操作与遍历规范

| 操作 | 写法 | 说明 |
| :--- | :--- | :--- |
| **尾插元素** | `v.push_back(x)` / `v.emplace_back(args...)` | 容量不足时自动几何扩容 |
| **随机访问** | `v[i]` / `v.at(i)` | `[]` 无边界检查最快；`at()` 越界抛 `std::out_of_range` |
| **大小与容量** | `v.size()` / `v.capacity()` | `size` 为已有元素个数，`capacity` 为当前已分配槽位数 |
| **预留空间** | `v.reserve(n)` | 仅提升 `capacity`，不构造元素、不改变 `size` |
| **清空元素** | `v.clear()` | 析构所有元素并置 `size = 0`，**不释放已分配的 `capacity`** |

遍历优先使用现代范围 `for`，但**必须加引用 `&`**（只读用 `const auto&`），否则每次迭代都会把元素完整拷贝到临时变量中：

```cpp
for (const Vertex& v : vertices) { /* 零拷贝只读访问 */ }
```

### 2. 扩容代价与“6 次拷贝”解剖

当 `size == capacity` 继续添加元素时，`std::vector` 必须执行代价高昂的扩容三步曲：
1. **分配（Allocate）**：在堆上申请一块更大的连续新内存（通常按 1.5 倍或 2 倍几何增长，保证均摊尾插 $O(1)$）；
2. **搬迁（Copy / Move）**：将旧内存中的已有元素逐一拷贝（或移动）到新内存；
3. **释放（Free）**：析构旧对象并释放旧内存块。

以向空 `vector` 连续 `push_back(Vertex(...))` 3 次为例（未写移动构造、按 1→2→3/4 扩容）：

| 步骤 | 触发操作 | 扩容搬迁拷贝 | 新元素临时拷贝 | 本步拷贝数 |
| :--- | :--- | :---: | :---: | :---: |
| 第 1 次 `push_back` | 分配容量 1，拷贝临时对象 | 0 | 1 | **1** |
| 第 2 次 `push_back` | 扩容至 2，搬迁旧 1 个 + 拷贝新对象 | 1 | 1 | **2** |
| 第 3 次 `push_back` | 扩容至 3/4，搬迁旧 2 个 + 拷贝新对象 | 2 | 1 | **3** |
| **合计** | **3 次堆分配** | **3** | **3** | **6 次拷贝** |

### 3. 两大核心优化手段

- **`reserve(n)` 消除中途扩容**：提前已知大致数量时一次性预分配空间，直接砍掉所有搬迁与反复堆分配开销（6 次 → 3 次拷贝）。
- **`emplace_back(args...)` 实现原地构造**：`push_back(Vertex(1, 2, 3))` 会先在当前栈帧构造临时对象再拷贝进容器；而 `emplace_back(1, 2, 3)` 直接把构造参数完美转发到 `vector` 尾部预留内存中**原地构造（placement new）**，彻底实现 **0 次拷贝**。

### 4. 扩容因子与均摊复杂度

- **为何几何增长（1.5x / 2x）而非线性增长（+10）**：若每次只固定增加常数容量，连续尾插 $n$ 次总搬迁代价会退化为 $O(n^2)$；按固定倍率扩容时，总搬迁次数受等比数列求和约束，使尾插**均摊时间复杂度保持 $O(1)$**。
- **常见实现**：GCC libstdc++ 与 Clang libc++ 通常采用 **2 倍**扩容；MSVC STL 采用 **1.5 倍**扩容（更利于复用先前释放的旧内存块）。

## 精简示例

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

struct Vertex {
    float x, y, z;
    Vertex(float x, float y, float z) : x(x), y(y), z(z) {}
    Vertex(const Vertex& other) : x(other.x), y(other.y), z(other.z) {
        std::cout << "Copied!\n";
    }
    // 提示：实际工程类应提供 noexcept 移动构造，让扩容时优先移动而非拷贝
    // Vertex(Vertex&&) noexcept = default;
};

int main() {
    // 场景 1：未优化 —— 多次扩容搬迁 + 临时对象拷贝（打印 6 次 Copied!）
    std::vector<Vertex> v1;
    v1.push_back(Vertex(1, 2, 3));
    v1.push_back(Vertex(4, 5, 6));
    v1.push_back(Vertex(7, 8, 9));

    std::cout << "-----\n";

    // 场景 2：仅 reserve —— 消除扩容搬迁，但仍有临时对象拷贝（打印 3 次 Copied!）
    std::vector<Vertex> v2;
    v2.reserve(3);
    v2.push_back(Vertex(1, 2, 3));
    v2.push_back(Vertex(4, 5, 6));
    v2.push_back(Vertex(7, 8, 9));

    std::cout << "-----\n";

    // 场景 3：终极优化 —— reserve + emplace_back 原地构造（0 次拷贝！）
    std::vector<Vertex> v3;
    v3.reserve(3);
    v3.emplace_back(1, 2, 3);
    v3.emplace_back(4, 5, 6);
    v3.emplace_back(7, 8, 9);

    // 场景 4：删除元素与容量变化
    v3.pop_back(); // 仅减 size，不缩容
    std::cout << "size=" << v3.size() << ", cap=" << v3.capacity() << '\n';

    // 按条件删除元素：C++11 erase-remove 惯用法（C++20 可直接用 std::erase_if）
    std::vector<int> nums = { 1, 2, 3, 2, 4 };
    nums.erase(std::remove(nums.begin(), nums.end(), 2), nums.end()); // {1, 3, 4}
}
```

## 对比与选型

| 对比项 | 前者 | 后者 | 选型建议 |
| :--- | :--- | :--- | :--- |
| **`reserve(n)` vs `resize(n)`** | 只改 `capacity`，不构造元素 | 改 `size` 并默认构造 `n` 个元素 | 预留空间配合 `emplace_back` 用 `reserve`；需立刻按索引 `v[i]` 读写用 `resize` |
| **`push_back` vs `emplace_back`** | 接收现成对象（拷贝 / 移动） | 直接传构造参数原地构造 | 传已有变量两者等价；就地构造新对象优先 `emplace_back` |

## 避坑与面试要点

- **扩容导致迭代器与引用全失效**：`vector` 扩容会释放旧堆块，**所有指向旧元素的指针、引用和迭代器全部失效**，继续解引用属未定义行为（UB）。
- **`reserve` 后不可直接下标写入**：`v.reserve(10)` 后 `v.size()` 仍为 `0`，直接写 `v[0] = ...` 属于越界未定义行为，必须用 `emplace_back` / `push_back` 或改用 `resize`。
- **`clear()` 不释放内存**：清空后 `capacity()` 保持不变以复用堆块；若确需归还内存给系统，调用 `v.shrink_to_fit()`（非强制）或 `std::vector<T>().swap(v)`。
- **移动构造必须标 `noexcept`**：`vector` 扩容时只有当元素的移动构造函数声明为 `noexcept` 才会使用移动搬迁，否则为满足强异常安全保证会退回昂贵的拷贝构造。
- **优先存对象值而非裸指针**：`std::vector<Vertex>` 元素完全连续、CPU 缓存命中率极高；除非对象不可移动或需要基类多态（此时用 `std::vector<std::unique_ptr<Base>>`），否则优先直接存值。
