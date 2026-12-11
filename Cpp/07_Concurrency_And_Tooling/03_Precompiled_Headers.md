# 03 - 预编译头文件（PCH）

> 整理自 The Cherno C++ 系列：原第 54 节

## 核心概念

- **痛点来源**：C++ 的 `#include` 本质是预处理阶段的文本展开。大型项目中几十上百个 `.cpp`（翻译单元）反复包含 `<vector>`、`<string>`、`<iostream>` 等庞大头文件时，编译器会重复做词法/语法分析，导致构建极慢。
- **PCH 原理**：预编译头文件（Precompiled Header）将“高频使用、体积庞大、极少修改”的公共头文件提前编译为二进制中间产物（如 `.pch` / `.gch`），后续编译各 `.cpp` 时直接加载复用，跳过重复解析。
- **核心边界**：PCH **只优化编译时间（compile time），对最终可执行文件的运行性能零影响**。

## 关键语法与机制

### 1. 标准文件组织与构建方式

- **`pch.h`**（早期 MSVC 项目常见命名为 `stdafx.h`）：集中 `#include` 公共且稳定的头文件。
- **`pch.cpp`**：仅包含一行 `#include "pch.h"`，用于向 MSVC 等构建系统指定由该翻译单元生成 PCH 二进制产物；其余 `.cpp` 在文件首行 `#include "pch.h"` 以复用该产物。
- **现代构建工具**：CMake 3.16+ 可直接用 `target_precompile_headers(MyApp PRIVATE pch.h)` 跨平台配置，无需手动维护编译器特定选项（MSVC `/Yc` `/Yu`、GCC/Clang 预编译头命令）。

### 2. 放入原则（稳定 vs 易变）

| 适合放入 `pch.h` | 不应放入 `pch.h` |
| :--- | :--- |
| C++ 标准库（`<vector>`、`<string>`、`<memory>`、`<algorithm>` 等） | 项目中频繁修改的业务类头文件（如 `Player.h`、`Scene.h`） |
| 操作系统 API（如 `<Windows.h>`） | 仅少数文件用到的冷门头文件 |
| 稳定且广泛使用的第三方基础库（如数学库、日志库核心头） | 仍在高频迭代的内部模块接口 |

## 精简示例

```cpp
// pch.h —— 仅放稳定且高频的公共头文件
#pragma once
#include <algorithm>
#include <iostream>
#include <memory>
#include <string>
#include <vector>
```

```cpp
// pch.cpp —— 专用于生成预编译产物
#include "pch.h"
```

```cpp
// main.cpp —— 使用 PCH 时应放在第一行 include
#include "pch.h"
#include "Entity.h" // Entity.h 自身仍应显式 #include <string> 以保持头文件自洽

int main()
{
    std::vector<Entity> entities;
    entities.emplace_back("Player");
    std::cout << entities.front().GetName() << '\n';
}
```

## 避坑与面试要点

- **PCH 不提升运行速度**：它只作用于编译前端的头文件解析阶段；小项目因生成 PCH 本身有固定开销，提速不明显甚至略慢，大型项目收益显著。
- **严禁塞入频繁变动的业务头**：PCH 内的任意头文件一旦修改，PCH 会失效并触发依赖它的**所有 `.cpp` 全量重新编译**，适得其反。
- **避免“隐式依赖”破坏头文件自洽（IWYU）**：`.h` 文件不要依赖 `pch.h` 间接提供类型声明；谁用了 `<string>` 就自己 `#include <string>`，确保关闭 PCH 或单独包含该头文件时仍能编译通过。
- **首行包含约束与演进方向**：在 MSVC 等环境中，`#include "pch.h"` 必须是使用它的 `.cpp` 文件中第一条有效代码（其前面的内容会被忽略）；长期来看，**C++20 Modules** 旨在从语言层彻底解决头文件重复解析与宏污染问题，是 PCH 的现代替代方向。
