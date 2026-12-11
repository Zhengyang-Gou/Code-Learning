# 02 - 控制流与三元运算符

> 整理自 The Cherno C++ 系列：原第 04、05、22 节

## 核心概念

控制流语句决定指令的**分支跳转**与**重复执行**。C++ 中所有条件表达式最终都会转换为 `bool`：`0` 和 `nullptr` 视为 `false`，其余非零值均为 `true`。三元运算符（`?:`）则是条件分支的**表达式形式**，能直接求值并参与变量初始化。

## 关键语法与机制

### 1. 条件分支（`if / else if / else`）

- **关系运算符**：`==`、`!=`、`>`、`<`、`>=`、`<=`，返回 `bool`。
- **逻辑运算符与短路求值**：`&&`（左假右不算）、`||`（左真右不算）、`!`（取反）。短路特性常用于安全判空：`if (ptr != nullptr && ptr->valid)`。
- **扁平化多分支**：优先使用 `if ... else if ... else` 链或**早返回（Early Return）**，避免深层嵌套的 `else { if (...) }`。

### 2. 循环结构与跳转控制

| 关键字 | 执行特点 | 典型场景 |
| :--- | :--- | :--- |
| `for (init; cond; step)` | 初始化、条件、步进集中在一行 | 已知次数、需要索引的遍历 |
| 范围 `for (auto& x : c)` | C++11 语法，自动遍历容器/数组 | 只需元素值、无需手动维护下标 |
| `while (cond)` | 先判断条件再执行循环体 | 次数未知，依赖运行时状态（如读取流） |
| `do { ... } while (cond);` | 先执行一次循环体再判断条件 | 至少需要执行一次的交互或重试逻辑 |

- **`break`**：立即终止当前**最内层**循环（或 `switch`）。
- **`continue`**：跳过本次循环剩余语句，直接进入下一次条件判断（在 `for` 中会先执行 `step` 更新）。

### 3. 三元运算符（`?:`）

- **语法**：`condition ? expr_if_true : expr_if_false`（C++ 唯一的三目运算符）。
- **核心优势**：作为**表达式**可直接参与声明时初始化，因此能初始化 `const` 变量（传统 `if-else` 必须先声明再赋值，无法给 `const` 赋值），同时也能减少临时对象的默认构造开销。

## 精简示例

```cpp
#include <iostream>

int main() {
    // 1. 多分支 if / else if / else（避免深层嵌套）
    int num = 6;
    if (num == 5) {
        std::cout << "five\n";
    } else if (num == 6) {
        std::cout << "six\n";
    } else {
        std::cout << "other\n";
    }

    // 2. for 循环 + continue：仅打印 0, 1, 2
    for (int i = 0; i < 5; ++i) {
        if (i > 2) continue;
        std::cout << "for i=" << i << '\n';
    }

    // 3. 范围 for（C++11）：简洁遍历数组或容器
    int scores[] = {80, 90, 100};
    for (int s : scores) {
        std::cout << s << ' ';
    }
    std::cout << '\n';

    // 4. while 循环 + break：执行 2 次后提前退出
    int step = 0;
    while (step < 5) {
        ++step;
        if (step == 2) break;
    }

    // 5. 三元运算符 vs 传统 if-else：前者支持直接初始化 const 变量
    int level = 6;
    int speedNormal = 0;              // 传统写法必须先声明再赋值，无法加 const
    if (level > 5) speedNormal = 10;
    else           speedNormal = 5;

    const int speedTernary = (level > 5) ? 10 : 5;
    std::cout << "speed=" << speedNormal << " / " << speedTernary << '\n';
    return 0;
}
```

## 对比与选型

| 写法 | 能否初始化 `const` | 适用场景 | 可读性建议 |
| :--- | :--- | :--- | :--- |
| `if / else` | 不能（需配合 lambda） | 包含多条语句或副作用的复杂分支 | 优先用早返回减少缩进层数 |
| 三元运算符 `?:` | **能** | 简单的二选一求值与常量初始化 | 严禁超过一层嵌套，复杂逻辑改用函数或 `if` |
| `switch` | 不能 | 同一整型/枚举值的多路等值分发 | 每个 `case` 明确写 `break` 或 `[[fallthrough]]` |

## 避坑与面试要点

- **误把 `==` 写成 `=`**：`if (num = 5)` 合法但会先赋值再判断为真，务必开启编译器 `-Wall` 告警。
- **三元运算符分支类型需兼容**：`expr_true` 与 `expr_false` 必须类型相同或可隐式转换为同一公共类型，否则编译失败；注意其优先级很低，嵌入复杂表达式时建议加括号。
- **循环中 `++i` 优于 `i++`**：对 `int` 两者生成相同汇编，但对 STL 迭代器，前置 `++i` 避免创建临时副本，养成统一写 `++i` 的习惯。
- **C++17 带初始化语句的 `if`**：支持 `if (auto val = Compute(); val > 0) { ... }`，能将临时变量作用域严格限制在 `if/else` 块内，避免污染外层作用域。
- **死循环与无符号倒序陷阱**：写 `for (size_t i = n - 1; i >= 0; --i)` 会死循环，因为无符号数 `0 - 1` 会回绕为极大正数。
