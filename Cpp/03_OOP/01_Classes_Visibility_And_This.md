# 01 - 类、结构体、可见性与 this 指针

> 整理自 The Cherno C++ 系列：原第 08、16、27 节

## 核心概念

- **类（`class`）与结构体（`struct`）**：将数据（成员变量）与行为（成员函数）封装为自定义类型，通过访问控制隐藏内部状态、暴露受控接口。
- **可见性（Visibility）**：纯**编译期语法约束**，用于划分接口边界与防止误用；对程序性能、内存布局和最终生成的机器码**零影响**。
- **`this` 指针**：隐藏在每个**非静态成员函数**中的隐式指针，指向调用该函数的当前对象实例的内存地址。

## 关键语法与机制

### 1. `class` 与 `struct` 的区别

在 C++ 中，`class` 与 `struct` 唯一的语法区别仅在于**默认访问权限**（以及默认继承方式），其余语义完全等价：

| 特性 | `class` | `struct` |
| :--- | :--- | :--- |
| **默认成员权限** | `private` | `public` |
| **默认继承方式** | `private` 继承 | `public` 继承 |
| **工程习惯用途** | 含复杂行为、需要封装与不变量保护的对象 | 纯数据集合（POD，如 `Vec2`、`Color`） |

### 2. 可见性（访问修饰符）

| 修饰符 | 类内部 | 派生类（子类） | 类外部 | 典型用途 |
| :--- | :---: | :---: | :---: | :--- |
| `private` | 可访问 | 不可访问 | 不可访问 | 隐藏内部状态（如 `m_LogLevel`），强制经由接口修改 |
| `protected` | 可访问 | 可访问 | 不可访问 | 允许子类复用但对外部屏蔽的内部数据或辅助方法 |
| `public` | 可访问 | 可访问 | 可访问 | 对外暴露的契约接口（Getter/Setter、业务方法） |

### 3. `this` 指针的三大用途

在 `class T` 的普通成员函数中，`this` 的类型是 `T* const`（在 `const` 成员函数中为 `const T* const`）：

| 场景 | 原理 | 典型写法 |
| :--- | :--- | :--- |
| **消除同名冲突** | 参数名与成员变量名相同时，显式区分当前对象的成员 | `this->age = age;` |
| **实现链式调用** | 返回当前对象自身引用，支持连续调用多个方法 | `Counter& add(int x) { ... return *this; }` |
| **获取/传递自身地址** | 将当前对象指针传给外部系统、回调或用于调试 | `Register(this);` |

## 精简示例

```cpp
#include <iostream>

// 1. struct：默认 public，适合轻量数据结构
struct Vec2 {
    float x = 0.0f, y = 0.0f;
};

// 2. class 与可见性：通过 private 封装状态，仅暴露受控接口
class Log {
public:
    enum Level { LevelError = 0, LevelWarning, LevelInfo };

private:
    int m_LogLevel = LevelInfo; // 编码规范：成员变量常以 m_ 开头

public:
    void SetLevel(int level) { m_LogLevel = level; }

    void Warn(const char* msg) const {
        if (m_LogLevel >= LevelWarning)
            std::cout << "[WARN]: " << msg << '\n';
    }
};

// 3. protected 可见性：外部不可见，子类可访问
class Entity {
private:
    int m_Secret = 0;
protected:
    int m_Hp = 100;
public:
    int m_Id = 1;
};

class Player : public Entity {
public:
    void Heal(int delta) {
        // m_Secret = 1; // 编译错误：父类 private 成员不可访问
        m_Hp += delta;   // 合法：子类可访问父类 protected 成员
    }
};

// 4. this 指针：解决同名冲突 + 返回 *this 实现链式调用
class Counter {
private:
    int value;
public:
    Counter(int value) {
        this->value = value; // 区分成员变量与形参
    }

    Counter& Add(int x) {
        value += x;
        return *this;        // 返回当前对象引用
    }

    void Print() const {
        std::cout << "Value: " << value << " (addr=" << this << ")\n";
    }
};

int main() {
    Log log;
    log.SetLevel(Log::LevelWarning);
    log.Warn("Low memory");

    Entity e;
    e.m_Id = 42;
    // e.m_Hp = 200; // 编译错误：外部不可访问 protected 成员

    Counter c(10);
    c.Add(5).Add(3).Print(); // 链式调用，输出 Value: 18
}
```

## 避坑与面试要点

- **零运行时开销**：`private` / `protected` / `public` 只在编译期检查，不会增加对象体积或影响访问速度。
- **`static` 成员函数没有 `this`**：静态函数属于类而非具体对象，因此无法直接访问非静态成员变量，也不能声明为 `const`。
- **链式调用必须返回引用 `T&`**：若写成按值返回 `Counter Add(int x)`，后续调用作用在临时副本上，不会修改原对象。
- **封装的价值在于维护不变量**：将成员变量设为 `private` 并配合 `m_` 前缀命名，既能防止外部绕过校验逻辑，也能从源头减少成员与形参同名冲突。
- **`struct` 也能写方法和继承**：C++ 中切忌以“有没有成员函数”区分 `class` 与 `struct`，它们在语法能力上完全一致，区别只是默认访问权限与团队语义约定。
