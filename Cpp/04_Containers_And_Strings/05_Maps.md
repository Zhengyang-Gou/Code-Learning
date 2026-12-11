# 05 - std::map 与 std::unordered_map

> 整理自 The Cherno C++ 系列：原第 70 节

## 核心概念

Map 是存储 **`std::pair<const Key, Value>`** 键值对的关联容器，支持直接通过语义化的 `Key`（如用户名、ID、文件名）检索 `Value`，取代在 `vector` 中 $O(n)$ 线性查找。

C++ 标准库提供两种主力实现：
- **`std::map`**（`#include <map>`）：底层通常为**红黑树**（自平衡二叉搜索树），按键自动升序排列。
- **`std::unordered_map`**（`#include <unordered_map>`）：底层为**哈希表**（桶数组 + 链表），无序但平均查找更快。

## 关键语法与机制

### 1. 插入、查找与 C++17 遍历

- **插入**：`m[key] = val;`、`m.emplace(key, val);` 或 C++17 的 `m.try_emplace(key, args...)`（若 key 已存在，不会白白构造 value）。
- **安全查找**：使用 `auto it = m.find(key);`，通过 `it != m.end()` 判断命中，并用 `it->first`（键）、`it->second`（值）访问；C++20 新增 `m.contains(key)`。
- **现代遍历**：优先使用 C++17 **结构化绑定**（旧写法为 `pair.first` / `pair.second`）：

```cpp
for (const auto& [key, val] : ages)
    std::cout << key << " = " << val << '\n';
```

### 2. `operator[]` 的隐式插入陷阱

`ages["Unknown"]` 的底层语义是**“查找或默认插入”**：
- 若 key 存在，返回对应 value 的引用；
- 若 key **不存在**，它会**静默插入该 key 并默认构造一个 value**（如 `int` 填 `0`），污染容器并增加元素数！
- 此外，`operator[]` 要求 `Value` 必须可默认构造，且**无法在 `const` map 上调用**。纯只读查询务必使用 `find()` 或 `.at(key)`（不存在时抛 `std::out_of_range` 异常）。

```cpp
// ❌ 错误：若 "Ghost" 不存在，不仅输出 0，还会悄悄把它插进 ages！
std::cout << ages["Ghost"];

// ✅ 正确：只读查询使用 find() 或 at()
if (auto it = ages.find("Ghost"); it != ages.end()) std::cout << it->second;
```

### 3. 自定义类型作为 Key

- **用于 `std::map`**：需为 Key 类型定义严格弱序比较 `operator<`（或传入自定义比较仿函数，如 `std::map<Key, Val, Comp>`）。
- **用于 `std::unordered_map`**：必须同时提供两项能力：
  1. **相等判断**：重载 `operator==`（用于哈希冲突时精准比对是否为同一 Key）；
  2. **哈希函数**：在 `namespace std` 中特化 `std::hash<YourKey>`，或在模板第三参数传入独立 Hash 仿函数（`std::unordered_map<Key, Val, MyHash>`）。

## 精简示例

```cpp
#include <functional>
#include <iostream>
#include <map>
#include <string>
#include <tuple>
#include <unordered_map>

struct CityKey {
    std::string name;
    int zipCode;

    bool operator==(const CityKey& other) const {
        return name == other.name && zipCode == other.zipCode;
    }
    bool operator<(const CityKey& other) const { // 供 std::map 按序排列
        return std::tie(name, zipCode) < std::tie(other.name, other.zipCode);
    }
};

// 为自定义类型特化 std::hash，供 std::unordered_map 使用
namespace std {
template <>
struct hash<CityKey> {
    size_t operator()(const CityKey& k) const noexcept {
        size_t h1 = std::hash<std::string>{}(k.name);
        size_t h2 = std::hash<int>{}(k.zipCode);
        return h1 ^ (h2 << 1); // 简易组合（工程常用 boost::hash_combine）
    }
};
} // namespace std

int main() {
    std::unordered_map<std::string, int> ages = { {"Cherno", 25}, {"Alice", 30} };
    ages.try_emplace("Bob", 20); // key 不存在才构造插入

    // 安全查找：不触发隐式插入
    if (auto it = ages.find("Alice"); it != ages.end())
        std::cout << "Alice: " << it->second << '\n';

    // 自定义 Key 用于 unordered_map
    std::unordered_map<CityKey, double> population;
    population[{"Melbourne", 3000}] = 5.1;

    // 有序 std::map：自动按键字典序输出，并支持范围查找
    std::map<std::string, int> sorted(ages.begin(), ages.end());
    for (const auto& [name, age] : sorted)
        std::cout << "[sorted] " << name << ": " << age << '\n';

    auto lb = sorted.lower_bound("B"); // 找到首个 key >= "B" 的元素（"Bob"）
    if (lb != sorted.end())
        std::cout << "lower_bound('B'): " << lb->first << '\n';
}
```

## 对比与选型

| 对比维度 | `std::map` | `std::unordered_map` |
| :--- | :--- | :--- |
| **底层数据结构** | 红黑树（平衡 BST） | 哈希表（桶 + 链表） |
| **元素顺序** | **按键严格有序** | 无序（遍历顺序不确定） |
| **查找 / 插入 / 删除** | 稳定 $O(\log n)$ | 平均 $O(1)$，极端哈希冲突退化 $O(n)$ |
| **范围查询** | 支持 `lower_bound` / `upper_bound` | 不支持 |
| **自定义 Key 要求** | `operator<`（或自定义比较器） | `std::hash` + `operator==` |
| **迭代器失效** | 插入不失效；删除仅当前失效 | 触发 Rehash 时迭代器失效（引用/指针仍有效） |
| **默认选型建议** | 需要按键排序、范围查询或稳定最坏延迟 | **不需要排序、追求快速查询的首选** |

## 避坑与面试要点

- **绝不用 `[]` 做存在性检查**：`if (m["foo"])` 会在 `"foo"` 不存在时悄悄写入一条默认记录；检查一律用 `find()` 或 C++20 `contains()`。
- **Key 是 `const` 不可直接修改**：元素类型是 `std::pair<const Key, Value>`，直接改 Key 会破坏红黑树顺序或哈希桶定位；改键需先删后插（C++17 可用 `m.extract(key)` 零拷贝取出节点改键再插回）。
- **预分配减少 Rehash**：已知 `unordered_map` 大致元素规模时，提前调用 `m.reserve(n)` 一次性分配足够桶数，避免中途多次重建哈希表。
- **小数据量慎用 Map**：`map` 和 `unordered_map` 均为节点式堆分配，内存碎片多且缓存局部性差；元素极少（如十几个）时，直接用 `std::vector` 线性扫描往往因 CPU Cache 命中率高而更快。
- **警惕劣质哈希与碰撞退化**：自定义 `std::hash` 若分布不均，大量 Key 撞进同一桶会使 `unordered_map` 性能从 $O(1)$ 退化至 $O(n)$。
