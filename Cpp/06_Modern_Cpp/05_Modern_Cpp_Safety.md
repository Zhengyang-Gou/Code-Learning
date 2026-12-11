# 05 - 现代 C++ 安全编程要点

> 整理自 The Cherno C++ 系列：原第 53 节

## 核心理念

C++ 之所以常被贴上“不安全”标签，源于手工管理 `new` / `delete`、裸指针与对象生命周期时极易引入**内存泄漏、空指针解引用、数组越界和悬垂引用**。

现代 C++ 的安全观并不是禁止底层控制，而是：

> **默认编写安全、自动化管理资源的代码；只有在确有性能或底层交互需求时，才显式下沉到底层抽象。**

## 安全替代速查表

| 传统高危写法 | 现代 C++ 安全替代 | 核心收益 |
| :--- | :--- | :--- |
| `new T[n]` / `delete[]` | `std::vector<T>` / `std::array<T, N>` | 自动管理堆/栈数组生命周期，提供 `.size()` 与范围遍历 |
| 裸 `new` / `delete`（独占） | `std::unique_ptr` + `std::make_unique` | 明确独占所有权（Ownership），离开作用域自动释放，零额外开销 |
| 裸指针共享同一资源 | `std::shared_ptr` + `std::make_shared` | 引用计数共享所有权（但应克制使用，避免生命周期复杂化） |
| 裸指针作只读/必传参数 | `const T&` / `T&` | 避免空指针与隐式拷贝，清晰表达是否允许修改 |
| 手动 Open / Close 资源 | **RAII**（构造获取、析构释放） | 即使中途 `return` 或抛异常也能确保资源释放 |
| 魔数 `""` / `-1` / `nullptr` | `std::optional<T>` / `std::variant` | 将“无值”或“多类型”状态显式编码进类型系统 |

## 精简示例

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <vector>

class Entity
{
public:
    explicit Entity(std::string name) : m_Name(std::move(name)) {}
    void PrintName() const { std::cout << m_Name << '\n'; }

private:
    std::string m_Name;
};

void PrintEntities(const std::vector<std::unique_ptr<Entity>>& entities)
{
    for (const auto& entity : entities)
    {
        if (entity)  // 智能指针仍可能为空，解引用前检查有效性
            entity->PrintName();
    }
}

int main()
{
    std::vector<std::unique_ptr<Entity>> entities;
    entities.push_back(std::make_unique<Entity>("Player"));
    entities.push_back(std::make_unique<Entity>("Enemy"));

    PrintEntities(entities);
    // 离开作用域自动按序销毁 vector -> unique_ptr -> Entity，全程零 new/delete
}
```

## 避坑与实践准则

1. **优先栈分配与值语义**：能直接放在栈上（或作为类的值成员）就不要上堆；必须堆分配时，默认 `std::make_unique`，仅在确实存在共享所有权时才考虑 `std::shared_ptr`。
2. **让所有权一目了然**：`std::unique_ptr` 表示拥有资源，非拥有型观察引用优先用 `const T&` / `T&`，仅在允许为空时使用非拥有型裸指针 `T*`（绝不对非拥有指针执行 `delete`）。
3. **杜绝返回局部变量的引用或指针**：局部变量在函数返回时立即销毁，返回 `int&` 指向栈上局部变量必然导致悬垂引用（UB）。
4. **贯彻 `const` 正确性**：只读形参写 `const T&`，不修改成员状态的成员函数末尾加 `const`，把误修改拦截在编译期。
5. **智能指针并非不会为空**：被 `std::move` 走或默认构造的 `std::unique_ptr` 为空，访问前需保证非空不变式或显式 `if (ptr)` 判空。
