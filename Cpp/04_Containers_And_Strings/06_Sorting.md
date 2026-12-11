# 06 - std::sort 排序

> 整理自 The Cherno C++ 系列：原第 47 节

## 核心概念

`std::sort`（头文件 `#include <algorithm>`）是 C++ 标准库的高性能通用就地排序算法，对左闭右开区间 `[first, last)` 排序，主流实现采用**内省排序（Introsort = 快速排序 + 堆排序 + 插入排序）**，平均与最坏时间复杂度均为 $O(n \log n)$。

- **迭代器硬约束**：`std::sort` 要求**随机访问迭代器**，适用于 `std::vector`、`std::array`、`std::deque` 和原生数组；**不适用于 `std::list`**（需调用其成员函数 `list.sort()`）。
- **默认规则**：不传比较器时默认调用元素的 `operator<` 按升序排列。

## 关键语法与机制

### 1. 默认排序与原生数组

```cpp
std::sort(vec.begin(), vec.end());                 // 容器默认升序
int arr[] = { 5, 1, 4, 2, 3 };
std::sort(std::begin(arr), std::end(arr));         // 原生数组（<iterator>）
```

### 2. 自定义比较器（Comparator）

第三参数接收 Lambda、`std::greater<>()`（`<functional>`）或自定义仿函数：

- **核心语义**：`comp(a, b)` 返回 `true` 意味着 **`a` 应当排在 `b` 前面**（并非“是否交换”）。因此 `a < b` 为升序，`a > b` 为降序。
- **传参规范**：对自定义结构体排序时，比较器参数务必写 `const T&`，避免每次比较都拷贝对象。

### 3. 严格弱序（Strict Weak Ordering）铁律

自定义比较器必须满足严格弱序，否则 `std::sort` 行为未定义（常见症状：**越界访问导致段错误 / 死循环**）：
1. **非自反性（最常踩坑）**：`comp(a, a)` 必须恒为 `false` —— **绝对不能使用 `<=` 或 `>=`**；
2. **非对称性**：若 `comp(a, b)` 为 `true`，则 `comp(b, a)` 必须为 `false`；
3. **传递性**：若 `comp(a, b)` 且 `comp(b, c)` 为 `true`，则 `comp(a, c)` 必为 `true`。

## 精简示例

```cpp
#include <algorithm>
#include <functional>
#include <iostream>
#include <string>
#include <vector>

struct Player {
    std::string name;
    int score;
};

int main() {
    std::vector<int> values = { 3, 5, 1, 4, 2 };

    // 1. 默认升序 & 标准库降序
    std::sort(values.begin(), values.end());
    std::sort(values.begin(), values.end(), std::greater<int>());

    // 2. 自定义业务规则：把 1 放到最后，其余升序
    // 注意先判 a == 1 返回 false：确保 a==1 && b==1 时 comp(1, 1) 为 false（满足严格弱序）
    std::sort(values.begin(), values.end(), [](int a, int b) {
        if (a == 1) return false;
        if (b == 1) return true;
        return a < b;
    }); // 结果：2 3 4 5 1

    // 3. 自定义结构体排序：const& 避免拷贝，多字段排序
    std::vector<Player> players = { {"Bob", 80}, {"Alice", 95}, {"Tom", 80} };
    std::sort(players.begin(), players.end(), [](const Player& a, const Player& b) {
        if (a.score != b.score) return a.score > b.score; // 分数降序
        return a.name < b.name;                           // 同分按名字升序
    });

    for (const auto& p : players)
        std::cout << p.name << ":" << p.score << ' ';
    std::cout << '\n';
}
```

## 对比与选型

| 算法 | 稳定性（保留等值相对顺序） | 时间复杂度 | 适用容器 |
| :--- | :--- | :--- | :--- |
| **`std::sort`** | 不稳定 | $O(n \log n)$ | 随机访问容器（`vector`、`array`、`deque`） |
| **`std::stable_sort`** | **稳定** | $O(n \log n)$（内存不足时 $O(n \log^2 n)$） | 随机访问容器（需要保持同分先后顺序时用） |
| **`list.sort()`** | **稳定**（归并排序） | $O(n \log n)$ | `std::list` / `std::forward_list` |

## 避坑与面试要点

- **禁用 `<=` / `>=`**：`[](int a, int b) { return a <= b; }` 违反非自反性，在快排分区指针扫描时可能一路越界引发崩溃（SIGSEGV）。
- **自定义规则注意相等分支顺序**：如示例“把 1 放最后”，若把 `if (b == 1) return true;` 写在前面，当 `a == 1 && b == 1` 时会返回 `true`，同样破坏严格弱序。
- **避免在比较器中做昂贵操作**：排序过程会调用比较器 $O(n \log n)$ 次，切勿在内部执行磁盘 I/O、正则匹配或重复耗时计算，应提前算出排序键（Schwartzian 变换思路）再排。
- **稳定性按需选型**：常规排序直接用 `std::sort` 速度最快、无额外堆内存开销；若业务逻辑要求相等元素保持原有相对次序（如多列表格排序），切换为 `std::stable_sort`。
