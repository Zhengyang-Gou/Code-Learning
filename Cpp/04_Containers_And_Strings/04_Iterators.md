# 04 - 迭代器（Iterators）

> 整理自 The Cherno C++ 系列：原第 68 节

## 核心概念

**迭代器（Iterator）**是“广义指针”，它把底层内存结构迥异的容器（连续数组的 `std::vector`、红黑树的 `std::map`、双向链表的 `std::list`）抽象成统一的元素访问接口。

- **解耦容器与算法**：STL 算法（如 `std::find`、`std::sort`）只需接收一对迭代器 `[begin, end)`，完全不必关心容器内部如何组织内存。
- **左闭右开区间 `[begin(), end())`**：`begin()` 指向首元素，`end()` 指向**最后一个元素之后的哨兵位置**（不含有效数据，仅作结束边界）。
- **范围 `for` 的底层基石**：现代 C++ 的范围 `for` 本质上是编译器基于 `begin()` / `end()` 展开的语法糖：

```cpp
// 写法：for (const auto& x : container) { ... }
// 编译器等价展开：
for (auto it = container.begin(), end = container.end(); it != end; ++it) {
    const auto& x = *it;
}
```

## 关键语法与机制

### 1. 标准遍历与 `const` 迭代器

- **核心三操作**：`*it`（解引用读写）、`++it`（步进到下一元素）、`it != c.end()`（判停）。
- **使用 `auto` 简化**：用 `auto it = c.begin()` 替代冗长的 `std::vector<std::string>::iterator`。
- **只读保护**：不修改元素时优先使用 `c.cbegin()` / `c.cend()`（返回 `const_iterator`）或 `for (const auto& x : c)`。

### 2. 手写最小迭代器的核心思路

让自定义容器无缝支持范围 `for` 和标准遍历，只需满足两件事：
1. **容器侧**：暴露 `begin()`（指向首元素）与 `end()`（指向尾后哨兵位置）。
2. **迭代器侧**：封装底层元素指针或节点指针，并重载最小运算符集：
   - `operator*()` / `operator->()`：解引用访问当前元素；
   - `operator++()`（前置自增，以及可选后置 `operator++(int)`）：移动到下一位置；
   - `operator!=(const Iterator&)` / `operator==(const Iterator&)`：判断是否到达 `end()`。

## 精简示例

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <vector>

// 手写最小连续数组容器与迭代器，直接支持 range-based for
template <typename T, size_t N>
class FixedArray {
public:
    class Iterator {
    public:
        explicit Iterator(T* ptr) : m_Ptr(ptr) {}
        T& operator*() const { return *m_Ptr; }
        T* operator->() const { return m_Ptr; }
        Iterator& operator++() { ++m_Ptr; return *this; } // 前置 ++：无临时对象拷贝
        bool operator!=(const Iterator& other) const { return m_Ptr != other.m_Ptr; }
    private:
        T* m_Ptr;
    };

    T& operator[](size_t i) { return m_Data[i]; }
    Iterator begin() { return Iterator(m_Data); }
    Iterator end() { return Iterator(m_Data + N); } // 尾后哨兵位置

private:
    T m_Data[N]{};
};

int main() {
    // 1. 标准容器迭代器遍历与修改
    std::vector<std::string> names = { "Cherno", "C++", "Iterator" };
    for (auto it = names.begin(); it != names.end(); ++it)
        *it += "!";

    // 2. 边遍历边安全删除：必须接收 erase() 返回的新迭代器
    for (auto it = names.begin(); it != names.end(); ) {
        if (*it == "C++!") it = names.erase(it);
        else ++it;
    }

    // 3. 算法解耦：传入迭代器区间即可查找
    if (auto it = std::find(names.begin(), names.end(), "Cherno!"); it != names.end())
        std::cout << "Found: " << *it << '\n';

    // 4. 使用手写迭代器驱动范围 for
    FixedArray<int, 3> arr;
    arr[0] = 10; arr[1] = 20; arr[2] = 30;
    for (int v : arr)
        std::cout << v << ' ';
    std::cout << '\n';
}
```

## 对比与选型

不同容器的迭代器能力分级决定了它能配合哪些 STL 算法：

| 迭代器类别 | 支持的操作 | 典型容器 | 能否直接 `std::sort` |
| :--- | :--- | :--- | :--- |
| **前向迭代器（Forward）** | `++`、`*`、`==`、`!=` | `unordered_map`、`forward_list` | 否 |
| **双向迭代器（Bidirectional）** | 前向 + `--` | `std::map`、`std::set`、`std::list` | 否（`list` 用 `list.sort()`） |
| **随机访问（Random Access）** | 双向 + `it + n`、`<`、`[]` | `std::vector`、`std::array`、`std::deque` | **是** |

## 避坑与面试要点

- **严禁解引用 `end()`**：`end()` 是尾后哨兵，执行 `*c.end()` 属于未定义行为（UB）；查找类函数（如 `find`）返回 `end()` 表示未找到。
- **循环条件写 `!=` 而非 `<`**：只有随机访问迭代器支持 `<`，而 `std::list`、`std::map` 等仅支持 `!=`，统一写 `it != c.end()` 才具泛型通用性。
- **警惕迭代器失效**：修改容器结构常导致旧迭代器失效——例如 `std::vector` 扩容时全部失效，插入/删除点之后全部失效。边遍历边删除务必写成 `it = c.erase(it)`，不要在 `erase` 后继续对旧 `it` 执行 `++it`。
- **优先前置 `++it` 而非后置 `it++`**：后置自增通常需要拷贝一份旧迭代器对象再返回，对 `map` / `list` 等非裸指针迭代器会产生额外开销。
- **简单遍历优先范围 `for`**：仅当需要控制位置、边遍历边删除、反向遍历（`rbegin/rend`）或传给 STL 算法时再显式操作迭代器。
