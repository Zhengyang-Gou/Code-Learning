# 07 - 单例模式（Singleton）

> 整理自 The Cherno C++ 系列：原第 63 节

## 核心概念

**单例模式（Singleton）**保证一个类在整个程序生命周期内**仅存在唯一一个实例**，并提供统一的全局访问点。常见于天然全局唯一的子系统：日志器（`Logger`）、配置中心（`Config`）、随机数生成器（`Random`）、渲染器（`Renderer`）与资源管理器（`AssetManager`）。

> 本质上，单例是“用类封装起来的受控全局变量”——它既拥有类的状态与生命周期管理能力，也同时具备全局状态带来的架构耦合风险。

## 关键语法与机制

### 1. Meyer's Singleton（现代 C++ 推荐实现）

通过**函数内局部 `static` 对象**实现延迟初始化（懒汉式），具备 4 个关键要素：

1. **构造函数私有化（`private`）**：阻止外部直接实例化 `Singleton s;`。
2. **显式删除拷贝构造与拷贝赋值（`= delete`）**：防止外部通过 `auto copy = Singleton::Get();` 悄悄复制出第二个实例。
3. **静态访问入口 `static T& Get()`**：返回唯一实例的**引用**（避免返回裸指针导致被误 `delete`）。
4. **函数内 `static T instance;`**：首次调用 `Get()` 时才创建，程序结束时自动析构；自 **C++11 起标准保证局部静态变量初始化是线程安全的**（Magic Statics）。

### 2. Static 包装函数（The Cherno 推荐风格）

直接暴露 `Random::Get().FloatInternal()` 调用略显啰嗦。可在类内额外封装 `static` 门面方法，外部只需写 `Random::Float()`，内部再转发给唯一实例的成员函数——兼顾调用简洁性与实例状态封装。

## 精简示例

```cpp
#include <iostream>
#include <random>

class Random {
public:
    // 1. 禁止拷贝构造与拷贝赋值，彻底杜绝复制出第二份实例
    Random(const Random&) = delete;
    Random& operator=(const Random&) = delete;

    // 2. Meyer's Singleton：延迟初始化 + C++11 线程安全初始化
    static Random& Get() {
        static Random instance;
        return instance;
    }

    // 3. Static 门面包装：外部直接调用 Random::Float()
    static float Float() {
        return Get().FloatInternal();
    }

private:
    // 4. 私有构造函数：禁止外部 Random r;
    Random()
        : m_Engine(std::random_device{}()),
          m_Dist(0.0f, 1.0f) {}

    float FloatInternal() {
        return m_Dist(m_Engine);
    }

private:
    std::mt19937 m_Engine;
    std::uniform_real_distribution<float> m_Dist;
};

int main() {
    // Random r;                     // 编译错误：构造函数为 private
    // Random copy = Random::Get();  // 编译错误：拷贝构造函数已 delete

    std::cout << Random::Float() << '\n';
    std::cout << Random::Float() << '\n';
}
```

## 对比与选型

### 单例优缺点

| 优势 | 代价与局限 |
| :--- | :--- |
| 严格保证全局唯一实例，防止状态分裂 | 本质仍是**全局状态**，隐藏模块间的真实依赖关系 |
| 延迟初始化，首次使用时才分配资源 | 单元测试难以 Mock 或重置独立状态 |
| 调用便捷，可封装私有状态与 RAII 生命周期 | 容易被滥用，导致代码高度耦合 |

### 常见替代方案选型

| 方案 | 适用场景 | 推荐度 |
| :--- | :--- | :--- |
| **`namespace` + 自由函数** | 纯无状态工具集（数学函数、字符串工具） | 首选 |
| **依赖注入（传递引用/指针）** | 需要共享实例但希望依赖显式、易测（如传入 `Logger&`） | **工程最推荐** |
| **Meyer's Singleton** | 明确全局唯一且需延迟初始化的底层服务（如全局随机数/日志门面） | 谨慎使用 |

## 避坑与面试要点

- **千万别漏删拷贝构造/赋值**：仅把默认构造设为 `private` 是不够的，`Random copy = Random::Get();` 会调用编译器默认生成的拷贝构造，直接破坏唯一性（C++11 起建议顺带理解移动构造不会在删除拷贝后自动生成）。
- **C++11 线程安全≠成员操作线程安全**：局部 `static` 只保证**实例初始化过程**不会竞态；若多线程并发调用 `Random::Float()` 修改内部 `m_Engine` 状态，仍需自行加锁（`std::mutex`）或改用 `thread_local`。
- **静态析构顺序陷阱（Static Destruction Order Fiasco）**：不同翻译单元的静态/单例对象析构顺序不可控，切忌在某个单例的析构函数中再去访问另一个可能已被销毁的单例。
- **别为“好用”滥用单例**：如果一个模块只是放无状态工具函数，直接用 `namespace`；如果只是希望共享同一对象，优先考虑**依赖注入**（把对象引用显式传入需要的模块），只在对象确实需要全局唯一时才用单例。
