# 01 - 并发基础：std::thread 与 std::async

> 整理自 The Cherno C++ 系列：原第 44、61 节

## 核心概念

- **进程 vs 线程**：进程（process）是操作系统分配资源与地址空间的容器；线程（thread）是进程内的独立执行流。同一进程内的多线程共享全局变量与堆内存，通信便捷，但也引入了数据竞争风险。
- **并发 vs 并行**：并发（concurrency）指多任务在时间上交错推进（单核亦可）；并行（parallelism）指多任务在多核 CPU 上真正同时执行。
- **核心价值**：将耗时任务（文件 IO、网络请求、资源加载）移出主线程，避免 UI/游戏主循环卡死，并利用多核缩短总耗时。但线程创建与上下文切换均有成本，并非开得越多越快。
- **两层工具**：`std::thread` 偏底层，手动控制线程生命周期；`std::async` + `std::future` 偏高层，面向“异步任务与结果获取”。

## 关键语法与机制

### 1. `std::thread` 创建与生命周期

引入 `<thread>` 后，向 `std::thread` 传入可调用对象（函数、Lambda 等）即可立即启动新线程：

```cpp
std::thread worker(DoWork); // 传函数本身；切勿写成 DoWork() 导致在当前线程立即调用
```

- **当前线程工具**：`std::this_thread::get_id()` 获取当前线程 ID；`std::this_thread::sleep_for(1s)`（需 `<chrono>` 及 `using namespace std::chrono_literals;`）让当前线程休眠。
- **`join()`**：阻塞当前线程，直到目标线程执行完毕并回收资源。生命周期清晰，**优先使用**。
- **`detach()`**：将线程与 `std::thread` 对象分离，转入后台独立运行直至结束。分离后无法再 `join()`，若后台线程仍访问已销毁的局部变量会导致悬空引用/未定义行为。
- **析构硬约束**：当一个仍处于 `joinable()` 状态的 `std::thread` 对象析构时，程序会直接调用 `std::terminate()` 异常终止。创建后必须在所有执行路径（含异常路径）上明确 `join()` 或 `detach()`。

### 2. 共享数据与同步：`std::atomic` 与 `std::mutex`

多线程同时访问同一内存且至少有一方为写操作、又无同步措施时，构成 **Data Race（数据竞争，未定义行为）**。

- **轻量状态/计数 → `std::atomic<T>`**：如 `std::atomic<bool> finished{false};`，保证读写原子性与跨线程可见性，适合简单的退出标志或计数器。
- **临界区/复合状态 → `std::mutex` + RAII 锁**：保护多步操作或非线程安全容器/输出流时，用 `std::lock_guard<std::mutex>`（或更灵活的 `std::unique_lock`）在构造时加锁、析构时自动解锁，避免因提前 `return` 或抛异常造成死锁。

### 3. `std::async`、`std::future` 与启动策略

引入 `<future>`，`std::async` 用于提交异步任务并返回一个结果占位符 `std::future<T>`（无返回值时为 `std::future<void>`）：

```cpp
std::future<int> fut = std::async(std::launch::async, Compute, 42);
int val = fut.get(); // 同步点：未完成则阻塞等待，取出结果（只能调用一次）
```

| 启动策略 | 行为说明 |
| :--- | :--- |
| `std::launch::async` | 强制异步执行（通常在新线程中立即启动） |
| `std::launch::deferred` | 延迟求值：不创建线程，直到调用 `get()` 或 `wait()` 时才在当前线程同步执行 |
| 省略（默认 `async \| deferred`） | 由标准库实现自行决定是否异步，**可能不会真正并行** |

- 性能优化的关键：**先批量发起多个互不依赖的异步任务，到真正需要结果时再集中调用 `get()`**，使任务执行时间重叠；若任务强顺序依赖（后一步依赖前一步结果），异步无收益。
- `future.get()` 还会把工作线程中未捕获的异常重新抛出到调用线程。

## 精简示例

### 示例 1：`std::thread` + `std::atomic` 退出控制 + `std::mutex` 保护临界区

```cpp
#include <atomic>
#include <chrono>
#include <iostream>
#include <mutex>
#include <thread>

std::atomic<bool> g_Finished{false};
std::mutex g_LogMutex;

void WorkerLoop()
{
    using namespace std::chrono_literals;
    while (!g_Finished)
    {
        {
            std::lock_guard<std::mutex> lock(g_LogMutex);
            std::cout << "[Worker " << std::this_thread::get_id() << "] Working...\n";
        }
        std::this_thread::sleep_for(500ms);
    }
}

int main()
{
    std::thread worker(WorkerLoop);
    std::cin.get();      // 主线程阻塞等待输入时，worker 仍在后台运行
    g_Finished = true;   // 原子通知退出
    worker.join();       // 等待回收，避免 std::terminate()
}
```

### 示例 2：`std::async` 并行加载独立资源

```cpp
#include <chrono>
#include <future>
#include <iostream>
#include <string>
#include <thread>

std::string LoadAsset(const std::string& name)
{
    std::this_thread::sleep_for(std::chrono::seconds(2));
    return name + " data";
}

int main()
{
    // 显式指定 std::launch::async 并保存 future，三个任务并行执行（总耗时约 2s 而非 6s）
    auto texFut   = std::async(std::launch::async, LoadAsset, "Texture");
    auto modelFut = std::async(std::launch::async, LoadAsset, "Model");
    auto audioFut = std::async(std::launch::async, LoadAsset, "Audio");

    std::cout << texFut.get() << '\n'
              << modelFut.get() << '\n'
              << audioFut.get() << '\n';
}
```

## 对比与选型

| 维度 | `std::thread` | `std::async` + `std::future` |
| :--- | :--- | :--- |
| 抽象层级 | 底层线程封装，控制粒度高 | 高层任务抽象，语法更简洁 |
| 生命周期管理 | 必须手动 `join()` 或 `detach()` | 由关联的 `std::future` 自动管理 |
| 返回值与异常 | 需手动通过共享变量/promise 传递 | 直接通过 `future.get()` 获取结果并传播异常 |
| 适用场景 | 长驻后台循环、自定义线程池、精细线程控制 | 一次性独立并行任务、需获取异步计算结果 |

| 对比项 | `join()` | `detach()` |
| :--- | :--- | :--- |
| 调用方是否等待 | 是，阻塞直至线程结束 | 否，立即返回 |
| 生命周期安全性 | 高，便于确保引用的数据仍有效 | 低，极易访问已销毁的栈/全局对象 |
| 使用建议 | 默认首选（C++20 可用 `std::jthread` 自动 join） | 仅在完全隔离且自管理生命周期的后台任务中慎用 |

## 避坑与面试要点

- **丢弃 `std::async` 返回的临时 `future` 会退化为串行**：如直接写 `std::async(std::launch::async, LoadAsset, "Tex");`，临时 `std::future` 在分号处析构并阻塞等待任务完成，彻底失去并行效果；务必用变量或容器保存 `future`。
- **忘记 `join()` / `detach()` 直接崩溃**：`std::thread` 析构时若仍 `joinable()` 会触发 `std::terminate()`；在可能抛异常的代码中应使用 RAII 封装或 C++20 `std::jthread`。
- **不要对极轻量任务开线程**：如对简单加法调用 `std::async` 或 `std::thread`，线程创建与调度开销远大于任务本身，反而更慢；高频细粒度任务应使用线程池（Thread Pool）。
- **警惕隐式 Data Race 与引用悬空**：勿用普通 `bool` 作为跨线程退出标志；多线程写同一变量必须同步（`std::atomic` / `std::mutex`），更佳实践是减少共享可变状态，改用独立返回值或消息队列；向 `std::thread` 传引用需显式包裹 `std::ref()` 并确保对象活过 `join()`。
- **不依赖未同步的执行顺序**：多个线程并发执行与输出时，先后顺序由操作系统调度决定，每次运行都可能不同，任何顺序要求都必须通过显式同步原语保证。
