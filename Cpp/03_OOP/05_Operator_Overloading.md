# 05 - 运算符重载

> 整理自 The Cherno C++ 系列：原第 26 节

## 核心概念

在 C++ 中，`+`、`-`、`*`、`==`、`<<` 等运算符**本质上就是以 `operator@` 命名的普通函数**。运算符重载允许我们为自定义类型（如向量、矩阵、复数、字符串）赋予符合直觉的运算语法，大幅提升表达式可读性。

## 关键语法与机制

### 1. 成员函数重载 vs 非成员函数重载

| 重载方式 | 典型运算符 | 特点与选择依据 |
| :--- | :--- | :--- |
| **成员函数** | `=`、`[]`、`()`、`->`、`+=`、`+`、`*`、`==` | 左侧操作数隐式为 `*this`；赋值、下标、调用、成员访问**必须**作为成员函数 |
| **非成员（或 `friend`）函数** | `<<`、`>>`、对称二元算术运算 | 左侧操作数不是当前类对象（如 `std::cout << v` 左侧是 `std::ostream&`）时**必须**用非成员函数 |

### 2. 普通方法与运算符重载对比

| 写法 | 嵌套公式表现 | 适用场景 |
| :--- | :--- | :--- |
| **具名成员函数** | `Vec2 res = a.Add(b.Multiply(c));` | 语义不直观、需要明确动词解释的操作 |
| **运算符重载** | `Vec2 res = a + b * c;` | 数学类型（向量/矩阵/复数）、容器下标、流输出等**符合常识**的操作 |

> **黄金准则**：重载运算符的唯一目的是让代码**更直观、更易读**。如果读者无法凭常识一眼看懂重载符号的含义（例如把 `+` 拿去写日志或清空数据），就**绝对不要重载**，直接写具名函数。

## 精简示例

```cpp
#include <iostream>

struct Vec2 {
    float x, y;

    Vec2(float x, float y) : x(x), y(y) {}

    // 具名方法写法（用于对比）
    Vec2 Add(const Vec2& other) const {
        return Vec2(x + other.x, y + other.y);
    }

    // 重载 +：本质就是名为 operator+ 的 const 成员函数
    Vec2 operator+(const Vec2& other) const {
        return Vec2(x + other.x, y + other.y);
    }

    // 重载 *：分量乘法
    Vec2 operator*(const Vec2& other) const {
        return Vec2(x * other.x, y * other.y);
    }

    // 重载 == 与 !=（成对提供，复用逻辑）
    bool operator==(const Vec2& other) const {
        return x == other.x && y == other.y;
    }

    bool operator!=(const Vec2& other) const {
        return !(*this == other);
    }
};

// 重载流输出 <<：左操作数是 std::ostream，必须定义为非成员函数
// 返回 std::ostream& 以支持 std::cout << a << b 链式输出
std::ostream& operator<<(std::ostream& stream, const Vec2& other) {
    stream << "(" << other.x << ", " << other.y << ")";
    return stream;
}

int main() {
    Vec2 position(4.0f, 4.0f);
    Vec2 speed(0.5f, 1.5f);
    Vec2 powerup(1.1f, 1.1f);

    // 传统具名函数调用：嵌套繁琐
    Vec2 res1 = position.Add(speed);

    // 运算符重载：直接还原数学直觉，且 * 优先级高于 +
    Vec2 res2 = position + speed * powerup;

    std::cout << "res1 = " << res1 << '\n';
    std::cout << "res2 = " << res2 << '\n';
    std::cout << "equal? " << (res1 == res2 ? "yes" : "no") << '\n';
}
```

## 避坑与面试要点

- **不可重载的 5 个运算符**：作用域解析 `::`、成员访问 `.`、成员指针访问 `.*`、三目运算符 `?:`、`sizeof`（此外不能凭空发明新符号，如 `**`）。
- **不改变既有语法规则**：重载无法修改运算符原有的**优先级、结合性和操作数个数**（例如重载的 `*` 依然优先于 `+`）。
- **`operator<<` 的返回类型**：必须返回 `std::ostream&` 引用（而非值拷贝，流对象不可拷贝），否则无法链式书写 `std::cout << a << '\n'`。
- **参数与 `const` 规范**：二元运算符参数应使用 `const T&` 避免拷贝；不修改自身状态的运算符（如 `+`、`*`、`==`）必须标为 `const` 成员函数，且返回新值而非局部对象引用。
- **对称二元运算推荐非成员**：若需同时支持 `2.0f * vec` 与 `vec * 2.0f`，需把 `operator*` 写成非成员函数（或提供左侧为标量的重载）。
