# 03 - 函数、声明与头文件

> 整理自 The Cherno C++ 系列：原第 02、03 节

## 核心概念

函数将独立逻辑封装为可复用单元，减少重复代码并隔离职责。在多文件项目中，C++ 通过**编译与链接分离**的模型组织代码：

- **头文件（`.h` / `.hpp`）**：存放**声明（Declaration）**，告诉编译器“有哪些函数/类、签名是什么”。
- **源文件（`.cpp`）**：存放**定义（Definition）**，给出具体实现，每个 `.cpp` 作为一个独立的翻译单元编译为目标文件，最终由链接器把调用与定义关联起来。

## 关键语法与机制

### 1. 函数组成与 `main` 入口

- **函数签名**：由返回类型、函数名、形参列表组成（如 `int Multiply(int a, int b)`）。
- **`main` 函数**：程序唯一入口点，返回类型必须为 `int`。C++ 标准规定 `main` 是唯一允许省略 `return 0;` 的非 `void` 函数（到达末尾自动隐式返回 `0`）。

### 2. `#include` 的本质与查找规则

`#include` 是预处理器指令，本质是在编译前将目标文件的全部文本**直接复制粘贴**到当前位置：

- `#include <iostream>`（尖括号）：优先在标准库与编译器系统包含目录中查找。
- `#include "Multiply.h"`（双引号）：优先在当前文件相对路径/项目目录中查找，找不到再回退到系统目录。

### 3. 防止头文件重复包含（Include Guards）

同一个头文件在单个 `.cpp` 中若被直接或间接 `#include` 多次，会导致类/结构体重复定义编译报错。常用两种防护方式：

- **`#pragma once`**：写在头文件首行，简洁无宏名冲突，GCC / Clang / MSVC 均已原生支持。
- **传统宏守卫**：`#ifndef MULTIPLY_H` / `#define MULTIPLY_H` ... `#endif`，属于 C++ 标准机制，在文件硬链接或物理拷贝场景下更具确定性。

## 精简示例

### 1. 头文件 `Multiply.h`（仅声明）

```cpp
#pragma once

// 函数声明：仅告知签名，无函数体
int Multiply(int a, int b);
```

### 2. 实现文件 `Multiply.cpp`（定义）

```cpp
#include "Multiply.h"

// 函数定义：具体实现，只在一个 .cpp 中存在
int Multiply(int a, int b) {
    return a * b;
}
```

### 3. 调用文件 `main.cpp`

```cpp
#include <iostream>
#include "Multiply.h"

int main() {
    int result = Multiply(3, 4);
    std::cout << result << '\n';
} // main 可省略 return 0;
```

## 对比与选型

| 维度 | 声明（Declaration） | 定义（Definition） |
| :--- | :--- | :--- |
| **作用** | 向编译器承诺“某符号存在及其类型/签名” | 分配内存或生成函数指令实体 |
| **出现次数** | 同一程序内可出现多次 | 遵循 ODR，普通函数/变量整个程序**只能有一次** |
| **典型位置** | `.h` 头文件 | `.cpp` 源文件（模板与 `inline` 函数除外） |

## 避坑与面试要点

- **ODR（One Definition Rule）与链接重定义**：不要在 `.h` 中定义普通函数或非 `const` 全局变量。若该头文件被两个 `.cpp` 包含，链接期会报 `multiple definition` 错误；若必须在头文件写函数体，需标记为 `inline`（或模板函数）。
- **编译错误 vs 链接错误**：忘记 `#include` 头文件（缺少声明）是**编译期报错**（`undeclared identifier`）；包含头文件但忘记把实现 `.cpp` 加入构建（缺少定义）是**链接期报错**（`undefined reference` / `LNK2019`）。
- **善用前置声明减少编译依赖**：头文件中如果只用到某个类的指针或引用，只需写 `class Foo;` 而不必 `#include "Foo.h"`，可显著加快大型项目编译速度并打破循环包含。
- **非 `void` 函数遗漏返回值**：除 `main` 外，若非 `void` 函数执行到结尾未遇到 `return`，属于未定义行为（UB），务必确保所有分支都有返回值。
- **参数传递意识**：内置小类型（`int`、`double`）按值传递即可；大型对象（`std::string`、`std::vector`）在只读场景应使用 `const T&` 避免拷贝。
