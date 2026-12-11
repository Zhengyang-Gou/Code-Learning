# 02 - 多返回值与结构化绑定

> 整理自 The Cherno C++ 系列：原第 34、57 节

## 核心概念

C++ 函数在语法上一次只能 `return` 一个对象，但可以将多个结果打包成**复合对象**返回。

- **多返回值的设计目标**：不是“强行返回多个变量”，而是用清晰、可维护的方式表达函数结果。
- **结构化绑定（Structured Bindings，C++17）**：用 `auto [a, b] = obj;` 直接将复合对象的成员拆解为具名局部变量，彻底消除 `.first` / `.second` 和 `std::get<0>()` 的可读性痛点。

## 多返回值的常见方案对比

| 方案 | 典型写法 | 优点 | 缺点 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **自定义 `struct`** | `return ParseResult{dir, file};` | 字段有名字，语义与可维护性最好 | 需额外定义结构体 | **工程首选**，字段具备明确业务关联 |
| **`std::pair`** | `return {id, name};` | 轻量免定义，标准库原生支持 | 仅限 2 个值，`first`/`second` 语义弱 | 临时返回两个简单值（如 `map::insert`） |
| **`std::tuple`** | `return std::make_tuple(a, b, c);` | 支持任意数量与不同类型 | `std::get<N>()` 难读 | 临时组合 3+ 个值，配合结构化绑定 |
| **引用输出参数** | `void Parse(std::string& out);` | 零包装类型，可复用外部缓冲区 | 输入/输出难区分，调用点混乱 | 旧代码兼容、极端性能敏感复用内存 |

> 选型原则：能建模为独立语义对象时优先返回 `struct`；仅在局部临时组合少量值时使用 `std::pair` / `std::tuple` 并搭配结构化绑定。

## C++17 结构化绑定

### 支持解包的类型

1. **`std::pair` 与 `std::tuple`**（及实现 `std::tuple_size` / `std::tuple_element` / `get` 协议的类型）
2. **定长数组与 `std::array`**
3. **聚合 `struct` / `class`**（所有非静态数据成员均为 `public` 且定义在同一个类层次中）

### 值拷贝与引用修饰

| 写法 | 语义 | 是否拷贝 | 是否可修改原对象 |
| :--- | :--- | :--- | :--- |
| `auto [a, b] = obj;` | 按值拷贝底层隐藏副本 | 是 | 否 |
| `auto& [a, b] = obj;` | 绑定到原对象引用 | 否 | 是 |
| `const auto& [a, b] = obj;` | 绑定到只读引用 | 否 | 否 |

## 精简示例

```cpp
#include <iostream>
#include <map>
#include <string>
#include <tuple>

struct FilePathInfo
{
    std::string Directory;
    std::string Filename;
};

FilePathInfo ParsePath()
{
    return { "assets/textures", "brick.png" };
}

std::tuple<std::string, int, float> CreatePlayer()
{
    return { "Hero", 100, 4.5f };
}

int main()
{
    // 1. 返回 struct：直接访问具名字段，也可结构化绑定
    auto [dir, file] = ParsePath();
    std::cout << dir << '/' << file << '\n';

    // 2. 返回 tuple：结构化绑定替代 std::get<0/1/2>
    auto [name, hp, speed] = CreatePlayer();
    std::cout << name << " HP=" << hp << " Speed=" << speed << '\n';

    // 3. auto& 绑定引用，原地修改原结构体成员
    FilePathInfo info = ParsePath();
    auto& [dRef, fRef] = info;
    fRef = "wood.png";  // info.Filename 同步变为 "wood.png"

    // 4. 遍历 std::map：const auto& 零拷贝且语义直观
    std::map<std::string, int> scores = { { "Alice", 90 }, { "Bob", 85 } };
    for (const auto& [player, score] : scores)
    {
        std::cout << player << ": " << score << '\n';
    }

    // 5. 高频习语：配合 C++17 if 初始化语句接住 map::insert 的 pair<iterator, bool>
    if (auto [it, inserted] = scores.emplace("Charlie", 95); inserted)
    {
        std::cout << "Inserted " << it->first << '\n';
    }
}
```

### 传统写法对比（为什么现代 C++ 推荐结构化绑定）

```cpp
// 传统 tuple 取值：只能按位置索引，语义模糊
auto player = CreatePlayer();
std::string name = std::get<0>(player);
int hp = std::get<1>(player);

// 传统输出参数：调用处看不出哪些是输入、哪些会被改写
void GetNameAndAge(std::string& outName, int& outAge);
```

## 避坑与面试要点

1. **绑定数量必须严格匹配**：左侧 `[a, b]` 的标识符数量必须等于目标对象的成员/元素个数，不能多也不能少。
2. **默认 `auto [...]` 会产生拷贝**：遍历 `std::map` 或解包大 `struct` 时，务必使用 `const auto& [k, v]` 避免无谓复制。
3. **不能直接指定具体类型**：只能写 `auto`（可带 `const` / `&` / `&&` 修饰），不支持 `int [a, b] = ...`。
4. **忽略多余字段**：C++17/20 结构化绑定不支持通配忽略（C++26 才引入 `_` 占位）；若只需部分字段且不想定义无用变量，可改用 `std::tie(a, std::ignore) = func();`。
5. **返回 `struct` 不必担心拷贝开销**：C++17 起保证纯右值返回值优化（Guaranteed Copy Elision / RVO），直接 `return { ... };` 往往零拷贝。
