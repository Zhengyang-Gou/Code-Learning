# 03 - std::string、SSO 与 std::string_view

> 整理自 The Cherno C++ 系列：原第 18、62、64 节

## 核心概念

C++ 字符串的演进围绕两个核心目标——**内存安全**与**零堆分配 / 零拷贝**：

- **C 风格字符串**：以空字符 `\0`（Null Terminator）结尾的连续字符数组，轻量但无长度记录、易越界。
- **`std::string` + SSO**：标准库拥有所有权的动态字符串，管理底层字符缓冲；主流实现内置 **SSO（Small String Optimization，小字符串优化）**，短字符串直接内联存在对象内部，免去堆分配。
- **`std::string_view`（C++17）**：**非拥有**的只读字符串窗口，仅保存指针与长度，专为零拷贝传参与 $O(1)$ 切片而生。

## 关键语法与机制

### 1. C 风格字符串、编码前缀与字面量

- **只读字面量 vs 栈数组**：`const char* p = "Cherno";` 指向可执行文件的只读数据段（实际占 7 字节含 `\0`），不可修改；若需修改，需拷贝到栈上数组 `char arr[] = "Cherno";`。
- **字符编码前缀**：

| 编码 | 前缀 | 字符类型 | 单字符大小 | 备注 |
| :--- | :--- | :--- | :--- | :--- |
| UTF-8 | `u8` | `char` / `char8_t` (C++20) | 1 字节 | 现代跨平台主流编码 |
| 宽字符 | `L` | `wchar_t` | 2B (Win) / 4B (Linux) | 平台相关，跨平台慎用 |
| UTF-16 | `u` | `char16_t` | 2 字节 | 常用于 Windows / Java / C# 互操作 |
| UTF-32 | `U` | `char32_t` | 4 字节 | 固定宽度 Unicode 码点 |

- **便捷字面量**：引入 `using namespace std::string_literals;` 后，`"Cherno"s` 直接生成 `std::string`（支持 `"Hello "s + "C++"`）；原始字符串 `R"(...)"` 无视转义符，适合写路径与多行文本，如 `R"(C:\Users\Code)"`。

### 2. `std::string` 与 SSO（小字符串优化）

`std::string` 常用接口：`+` 拼接、`.size()`、`.find(sub) != std::string::npos`。

```text
// std::string 典型 SSO 内部布局示意（通过 union 复用栈空间）
┌────────────────────────────────────────────────────────┐
│ size (8B) │ union {                                    │
│           │   短串模式：char inlineBuf[16];  // 0 堆分配 │
│           │   长串模式：{ char* heapPtr; size_t cap; }  │
│           │ }                                          │
└────────────────────────────────────────────────────────┘

// std::string_view 布局（仅 16B，不拥有内存，按值传参极轻量）
┌───────────────────────────┐
│ const char* data (8B)     │ ──> 指向已有字符串某段区间
│ size_t      size (8B)     │
└───────────────────────────┘
```

- **SSO 原理**：短字符串直接存入对象自身的 `inlineBuf`，触发 **0 次堆分配**；一旦长度超出阈值才自动切换为堆分配。
- **实现细节属性**：C++ 标准不规定具体 SSO 阈值（常见实现 MSVC/GCC libstdc++ 约 15 字节，Clang libc++ 约 22 字节），切勿在业务逻辑中依赖具体字节数。

### 3. `std::string_view`（C++17 零拷贝视图）

头文件 `#include <string_view>`。它消除了 `const std::string&` 接收字面量时的隐藏堆分配：

```cpp
void PrintRef(const std::string& s);  // 传入长字面量会隐式构造临时 std::string（触发堆分配）
void PrintView(std::string_view sv);  // 接收 string / const char* / 字面量 / 切片，全程 0 拷贝 0 分配
```

- **$O(1)$ 零拷贝切片**：`std::string::substr()` 会拷贝并可能分配堆内存，而 `std::string_view::substr(pos, count)` 仅移动内部指针并调整长度，零内存分配。

## 精简示例

```cpp
#include <cstdlib>
#include <iostream>
#include <string>
#include <string_view>

static int s_AllocCount = 0;

// 重载全局 operator new：实测堆分配次数
void* operator new(std::size_t size) {
    ++s_AllocCount;
    return std::malloc(size);
}
void operator delete(void* ptr) noexcept { std::free(ptr); }

// 只读切片：全程零堆分配
void PrintNameParts(std::string_view fullName) {
    size_t space = fullName.find(' ');
    std::string_view first = fullName.substr(0, space);
    std::string_view last = (space == std::string_view::npos) ? "" : fullName.substr(space + 1);
    std::cout << first << " | " << last << '\n';
}

// 零拷贝去首尾空格：仅收缩视图边界，不修改原串也不分配内存
std::string_view TrimView(std::string_view sv) {
    while (!sv.empty() && sv.front() == ' ') sv.remove_prefix(1);
    while (!sv.empty() && sv.back() == ' ')  sv.remove_suffix(1);
    return sv;
}

// ❌ 两大经典反例：悬垂视图 & 误用 data() 当 C 字符串
std::string_view BadView() {
    std::string local = "Temporary";
    return local; // 局部对象销毁后立刻悬垂（UB）
}
// std::string_view sub = std::string_view("HelloWorld").substr(0, 5);
// printf("%s\n", sub.data()); // ❌ 错误！sub 末尾没有 '\0'，会越界打印出 "HelloWorld"

int main() {
    using namespace std::string_literals;

    s_AllocCount = 0;
    std::string shortStr = "Hello"s; // 命中 SSO：通常 0 次堆分配
    std::cout << "Short allocs: " << s_AllocCount << '\n';

    s_AllocCount = 0;
    std::string longStr = "This string is long enough to bypass Small String Optimization";
    std::cout << "Long allocs:  " << s_AllocCount << '\n'; // 超出 SSO 阈值：>= 1 次堆分配

    s_AllocCount = 0;
    PrintNameParts(longStr);                  // 接收 std::string：0 分配
    PrintNameParts(TrimView("  Cherno C++ ")); // 零拷贝裁剪并切片：0 分配
    std::cout << "View allocs:  " << s_AllocCount << '\n';

    const char* path = R"(C:\Users\Demo\file.txt)"; // 原始字符串免转义
    std::cout << path << '\n';
}
```

## 对比与选型

| 特性 | `const char*` | `std::string`（含 SSO） | `std::string_view`（C++17） |
| :--- | :--- | :--- | :--- |
| **是否拥有内存** | 否（常指只读段） | **是**（RAII 自动管理） | 否（仅观察窗口） |
| **堆内存分配** | 无 | 短串免分配，长串堆分配 | **无** |
| **是否可修改** | 否 | 是 | 否（只读视图） |
| **`\0` 结尾保证** | 是 | 是（`.c_str()`） | **不保证** |
| **`substr()` 开销** | 无此方法 | $O(n)$ 拷贝 + 可能堆分配 | **$O(1)$ 零拷贝** |
| **核心场景** | C 接口互操作 | 存储、拼接、修改字符串 | **只读函数参数、解析切片** |

## 避坑与面试要点

- **悬垂视图（Dangling View）陷阱**：`string_view` 不拥有底层内存。**切忌返回指向局部 `std::string` 的 `string_view`**，也不要绑定临时表达式（如 `std::string_view sv = a + b;` 语句结束即悬垂）。
- **无 `\0` 结尾陷阱**：`string_view` 切片的 `data()` 末尾紧跟原串后续字符而非 `\0`，**严禁将 `sv.data()` 直接传给 `printf`、`fopen` 等期望 C 字符串的 API**。
- **传参最佳实践**：C++17+ 只读字符串参数优先**按值传 `std::string_view`**（仅 16B，适合寄存器传递）；若内部需转发给要求 `\0` 的 C API，则用 `const std::string&`；需要保存副本时可按值传 `std::string` 再 `std::move`。
- **勿依赖具体 SSO 阈值**：不同标准库实现甚至 Debug/Release 构建下的 SSO 长度均可能不同，性能调优应通过基准测试或 `operator new` 计数实测验证。
- **原串变更使视图失效**：对原 `std::string` 执行 `append`、`push_back` 等触发重新分配的操作后，所有指向该串的 `string_view` 全部失效。
