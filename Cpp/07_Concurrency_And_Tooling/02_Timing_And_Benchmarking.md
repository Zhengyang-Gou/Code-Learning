# 02 - 计时与基准测试

> 整理自 The Cherno C++ 系列：原第 45、56 节

## 核心概念

- **测量先于优化**：不要凭直觉猜哪段代码慢。正确流程是：写出正确代码 → 测量定位瓶颈 → 针对性优化 → 复测验证收益（例如 60 FPS 游戏单帧预算仅 `16.67 ms`，144 FPS 仅 `6.94 ms`）。
- **Timing / Profiling vs Benchmarking**：
  - **Timing / Profiling** 关注“某函数或某帧实际花了多久”，用于定位热点瓶颈；
  - **Benchmarking** 关注“在相同可控条件下，可重复地对比不同实现（如 `vector` 是否 `reserve`）的性能差异”。

## 关键语法与机制

### 1. `<chrono>` 三大时钟与时间差

现代 C++ 应使用跨平台、类型安全的 `#include <chrono>`，避免平台专属旧 API：

| 时钟类型 | 特性 | 适用场景 |
| :--- | :--- | :--- |
| `std::chrono::steady_clock` | **单调递增**，不受系统校时影响 | **性能计时与基准测试首选** |
| `std::chrono::high_resolution_clock` | 当前平台最高精度时钟（常为前两者之一的别名，标准不保证单调） | 简单演示或确认平台实现单调时使用 |
| `std::chrono::system_clock` | 真实世界挂钟时间，可能随 NTP/手动校时回拨 | 仅用于日志时间戳、日期显示，**勿用于性能计时** |

核心计时模式为记录两个 `time_point` 并求差：

```cpp
auto start = std::chrono::steady_clock::now();
// ... 被测代码 ...
auto end = std::chrono::steady_clock::now();

std::chrono::duration<double, std::milli> ms = end - start;                 // 浮点毫秒
auto us = std::chrono::duration_cast<std::chrono::microseconds>(end - start); // 整数微秒
```

配合 `using namespace std::chrono_literals;` 可直观书写 `1s`、`500ms`、`10us`、`100ns` 等字面量。

### 2. RAII 作用域计时器（Scoped Timer）

手动写 `start` / `end` 既繁琐又易遗漏。利用 **RAII** 将“开始计时”放进构造函数、“结束并输出”放进析构函数，只需在函数或 `{}` 代码块开头声明一个局部对象，离开作用域（包括提前 `return` 或抛异常）即可自动统计耗时。

### 3. 科学 Benchmark 的核心原则

1. **必须在 Release 模式测试**：Debug 模式关闭编译器优化，且可能附带迭代器调试与边界检查，测得结果不能代表真实性能。
2. **防止编译器优化掉被测代码（DCE）**：若计算结果未被任何后续逻辑使用，Release 下的编译器会判定为无副作用死代码并直接删除整个循环。需将结果输出、累加到全局/防优化变量，或使用专业库（如 Google Benchmark 的 `benchmark::DoNotOptimize`）。
3. **剔除无关干扰**：切勿在被测热循环中放入 `std::cout`、文件 IO 等慢操作，否则测到的主要是 IO 开销而非算法本身。
4. **预热与多次采样**：单次运行受 CPU 缓存冷启动、频率升降和 OS 调度抖动影响极大，应先预热再重复多次，观察均值、中位数或最小值。

## 精简示例

基于 `steady_clock` 的 RAII `ScopedTimer` 与 `std::vector::reserve()` 对比基准测试：

```cpp
#include <chrono>
#include <iostream>
#include <vector>

class ScopedTimer
{
public:
    explicit ScopedTimer(const char* name)
        : m_Name(name), m_Start(std::chrono::steady_clock::now()) {}

    ~ScopedTimer()
    {
        auto end = std::chrono::steady_clock::now();
        auto us = std::chrono::duration_cast<std::chrono::microseconds>(end - m_Start).count();
        double ms = us * 0.001;
        std::cout << m_Name << ": " << us << " us (" << ms << " ms)\n";
    }

private:
    const char* m_Name;
    std::chrono::steady_clock::time_point m_Start;
};

int main()
{
    constexpr int kCount = 1'000'000;
    volatile long long sink = 0; // 防止 Release 模式下被测循环被编译器整体优化掉

    {
        ScopedTimer timer("Without reserve");
        std::vector<int> values;
        for (int i = 0; i < kCount; ++i)
            values.push_back(i); // 多次触发扩容、搬移与旧内存释放
        sink += values.back();
    }

    {
        ScopedTimer timer("With reserve");
        std::vector<int> values;
        values.reserve(kCount);  // 一次性预分配容量，消除中途重分配
        for (int i = 0; i < kCount; ++i)
            values.push_back(i);
        sink += values.back();
    }

    std::cout << "Check: " << sink << '\n';
}
```

## 对比与选型

| 方式 | 优点 | 局限 | 适用场景 |
| :--- | :--- | :--- | :--- |
| 手动 `now()` 相减 | 零封装，直观 | 代码重复，易忘写结束点 | 一次性临时粗测 |
| RAII `ScopedTimer` | 作用域自动结束，侵入小，支持命名 | 缺少统计分析与防优化机制 | 日常开发快速 profiling、函数/帧耗时统计 |
| 专业基准/分析工具 | 自动预热、防优化、统计分布、火焰图 | 需引入工具链或库（如 Google Benchmark / Tracy / perf） | 严谨微基准对比与大型项目性能剖析 |

## 避坑与面试要点

- **Debug 结果毫无参考价值**：面试或工程中给出性能数据前，务必确认是在 Release（如 `-O2`/`-O3`）构建下测得。
- **警惕“0 ms 假象”**：Release 下如果被测代码结果没被观察到，编译器可能将其常量折叠或彻底删除，得出虚假的极速结论。
- **避免在计时区间打印日志**：`std::cout`（尤其是带 `std::endl` 强制刷缓冲）耗时远高于常规内存/算术操作，会彻底淹没真实算法耗时。
- **勿用 `system_clock` 算耗时，勿用 `sleep_for` 做精确同步**：`system_clock` 遇到系统时间调整可能算出负耗时；`sleep_for(d)` 仅保证休眠**至少** `d`，受调度粒度影响并不精确。
