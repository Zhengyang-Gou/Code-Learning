# 04 - C++ 类型转换与 RTTI

> 整理自 The Cherno C++ 系列：原第 51、55 节

## 核心概念

类型转换（Casting）是将值、指针或引用从一种类型转为另一种类型的过程，分为编译器自动执行的**隐式转换**（如 `int → double`、派生类指针到基类指针的 Upcast）和程序员主动声明的**显式转换**。

C 语言风格的强转 `(T)expr` 过于宽泛，可能在不经意间同时执行数值转换、去掉 `const` 甚至底层指针重解释。C++ 引入了 **4 种命名类型转换运算符**，将不同意图的转换严格拆分：语义更清晰、编译器检查更细粒度，也便于在大型代码库中全局检索审计。

---

## 关键语法与机制

### 1. 四种 C++ 类型转换

- **`static_cast<T>(expr)`**：编译期静态转换。用于常规数值转换、`void*` 转回具体类型指针、类层次间的向上/向下转换。注意向下转换（Downcast）**不做运行期类型检查**，类型不匹配时会导致未定义行为。
- **`dynamic_cast<T>(expr)`**：运行期动态转换。专用于多态继承体系的安全向下转型（Downcast）或交叉转型（Crosscast），在运行期校验对象的真实动态类型。
- **`const_cast<T>(expr)`**：唯一能移除或添加底层 `const` / `volatile` 限定符的转换，主要用于对接未正确声明 `const` 的遗留接口。
- **`reinterpret_cast<T>(expr)`**：最底层的比特/指针重解释（如 `int*` 转 `char*`、指针与整数类型 `uintptr_t` 互转），几乎不做类型安全检查。

### 2. `dynamic_cast` 的前提与失败行为

- **硬性前提**：源类型（通常是基类）必须是**多态类型（至少拥有一个 `virtual` 函数，常见做法是声明 `virtual ~Base() = default;`）**，否则编译直接报错。
- **指针转型** `dynamic_cast<Derived*>(basePtr)`：对象真实类型匹配时返回有效指针，失败返回 `nullptr`——**调用前必须判空**。
- **引用转型** `dynamic_cast<Derived&>(baseRef)`：引用不能为空，失败时抛出 `std::bad_cast` 异常（日常工程中指针形式更常见）。

### 3. RTTI 原理与运行时开销

`dynamic_cast`（以及 `typeid`）依赖 **RTTI（Run-Time Type Information，运行时类型信息）**：

- **底层机制**：多态对象头部隐藏的 `vptr` 指向虚函数表 `vtable`，而 `vtable` 中关联了该类的 `std::type_info` 元数据。执行 `dynamic_cast` 时，运行期需通过 `vptr` 读取真实类型并遍历继承关系图完成匹配（多重/虚继承下还需调整指针偏移）。
- **开销与替代**：RTTI 会增大二进制体积（为每个多态类生成类型信息）并带来运行期查表开销。游戏引擎、高频交易与嵌入式项目常通过编译选项关闭 RTTI（GCC/Clang `-fno-rtti`，MSVC `/GR-`），改用**虚函数多态分派**或**手动维护 `enum class Type` 标签 + `static_cast`**。

---

## 精简示例

```cpp
#include <iostream>
#include <typeinfo>
#include <vector>

class Entity
{
public:
    virtual ~Entity() = default; // 既保证正确虚析构，也使 Entity 成为多态类以支持 RTTI
};

class Player : public Entity
{
public:
    void Jump() const { std::cout << "Player jumps\n"; }
};

class Enemy : public Entity {};

int main()
{
    // 1. static_cast：明确的编译期数值转换（直接截断小数）与 void* 还原
    double d = 5.75;
    int i = static_cast<int>(d); // 5
    void* raw = &i;
    int* pInt = static_cast<int*>(raw);

    // 2. dynamic_cast（指针形式）：多态容器中安全向下转型，失败返回 nullptr
    std::vector<Entity*> entities = { new Player(), new Enemy() };
    for (Entity* e : entities)
    {
        if (Player* p = dynamic_cast<Player*>(e))
            p->Jump();
        else
            std::cout << "Not a Player\n";
    }

    // 3. dynamic_cast（引用形式）：失败抛出 std::bad_cast
    try
    {
        Player& badRef = dynamic_cast<Player&>(*entities[1]); // entities[1] 实际为 Enemy
        badRef.Jump();
    }
    catch (const std::bad_cast& ex)
    {
        std::cout << "Reference cast failed: " << ex.what() << '\n';
    }
    for (Entity* e : entities) delete e;

    // 4. reinterpret_cast：底层按字节查看内存
    int val = 65;
    auto* bytes = reinterpret_cast<unsigned char*>(&val);
    std::cout << "First byte: " << static_cast<int>(bytes[0]) << '\n';

    // 5. const_cast：仅当原对象本身非 const 时，去掉 const 后修改才合法
    int mutableVal = 20;
    const int* cp = &mutableVal;
    *const_cast<int*>(cp) = 30;
    std::cout << "mutableVal=" << mutableVal << ", *pInt=" << *pInt << '\n';
}
```

---

## 对比与选型

| 转换方式 | 检查时机 | 核心用途 | 运行期开销 | 失败行为 / 风险 |
| :--- | :--- | :--- | :--- | :--- |
| `static_cast` | 编译期 | 数值转换、`void*` 还原、已知安全的继承转型 | 无 | 错误 Downcast 引发 UB |
| `dynamic_cast` | 运行期 | 多态类安全 Downcast / Crosscast | 有（依赖 RTTI） | 指针返回 `nullptr`；引用抛 `std::bad_cast` |
| `const_cast` | 编译期 | 添加/移除 `const` 或 `volatile` | 无 | 修改原本声明为 `const` 的对象是 UB |
| `reinterpret_cast` | 编译期 | 底层指针/整数互转、字节视图 | 无 | 极易违反严格别名规则与对齐要求 |
| C 风格 `(T)x` | 编译期 | 历史遗留（会隐蔽组合上述非动态转换） | 无 | 意图不明、难搜索，**现代 C++ 应避免** |

---

## 避坑与面试要点

1. **严禁通过 `const_cast` 修改真常量**：如果原对象定义为 `const int x = 10;`，强行去掉 `const` 后写入属于未定义行为（编译器可能将其放在只读内存或直接内联常量值）。
2. **向上转型（Upcast）不需要 `dynamic_cast`**：派生类指针/引用转为基类天生安全且自动隐式完成，直接写 `Entity* e = player;` 即可，不要平白付出查表开销。
3. **频繁写 `dynamic_cast` 通常是架构坏味道**：若代码充斥着 `if (dynamic_cast<A*>(e)) ... else if (dynamic_cast<B*>(e)) ...`，说明违背了开闭原则，应优先改为基类定义虚函数接口实现多态分派。
4. **关闭 RTTI 时的替代方案**：在禁用 RTTI（`-fno-rtti`）的引擎代码中，可在基类增加轻量的 `virtual EntityType GetType() const`（返回 `enum class`）配合 `static_cast`，以极小成本换取确定性性能。
5. **安全与危险梯度**：日常优先 `static_cast`；确实需要运行期验型再用 `dynamic_cast`；`const_cast` 与 `reinterpret_cast` 仅在底层/兼容旧接口时谨慎使用，坚决淘汰 C 风格强转 `(T)x`。
