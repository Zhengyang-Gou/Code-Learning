# 06 - 继承、多态、接口与虚析构函数

> 整理自 The Cherno C++ 系列：原第 13、14、15、50 节

## 核心概念

- **继承（Inheritance）**：通过 `class Derived : public Base` 复用父类成员并建立 **"Is-A"** 层次关系；子类对象在内存中连续存放**父类子对象 + 子类新增成员**。
- **多态与虚函数（Virtual Functions）**：用 `virtual` 开启**运行时动态分派**，使基类指针/引用能够根据对象的**实际类型**调用子类重写的方法。
- **接口与抽象类（Interfaces）**：C++ 没有独立 `interface` 关键字，而是用包含**纯虚函数（`= 0`）**的抽象类定义纯契约，强制子类实现。
- **虚析构函数（Virtual Destructor）**：多态基类的生命线——确保通过基类指针 `delete` 派生对象时，按 `Derived -> Base` 顺序完整释放资源，避免内存泄漏与未定义行为（UB）。

## 关键语法与机制

### 1. 继承与内存布局

```cpp
class Entity { public: float X, Y; };                   // sizeof = 8
class Player : public Entity { public: const char* Name; }; // sizeof = 16 (含对齐)
```

子类自动获得父类 `public` / `protected` 成员，且可向上转型（Upcasting）为 `Entity*` 或 `Entity&` 供统一接口处理。

### 2. 虚函数、虚函数表（vtable）与动态分派

| 分派机制 | 触发方式 | 解析时机 | 行为结果 |
| :--- | :--- | :--- | :--- |
| **静态分派** | 普通成员函数（默认） | 编译期（看指针/引用静态类型） | `Entity* p = new Player(); p->GetName();` 调用父类版本 |
| **动态分派** | 父类标 `virtual`，子类标 `override` | 运行期（查 `vptr -> vtable`） | 根据实际对象类型执行 `Player::GetName()` |

- **底层实现与开销**：含虚函数的类会生成一张静态**虚函数表（vtable）**，每个对象实例头部隐式增加一个**虚表指针（vptr，64 位下占 8 字节）**；每次虚调用多一次间接指针寻址。对绝大多数非极端热循环代码，此开销微乎其微。
- **`override` 与 `final`（C++11）**：
  - `override` 写在子类重写函数末尾，强制编译器校验函数名、参数列表、`const` 修饰是否与父类虚函数严格一致，防止拼写失误默默变成新函数。
  - `final` 可修饰类（禁止被继承）或虚函数（禁止子类继续重写），有助于编译器做去虚化优化。

### 3. 纯虚函数与接口（抽象类）

- 在虚函数声明末尾加 `= 0` 即为**纯虚函数**（如 `virtual std::string GetClassName() const = 0;`）。
- 含有至少一个纯虚函数的类是**抽象类**，**无法直接实例化**；继承它的子类必须实现全部纯虚函数，否则子类也保持抽象状态。
- 业务函数只需接收接口指针/引用（如 `void Print(const Printable& obj)`），即可彻底解耦具体实现类。

### 4. 虚析构函数（核心必考）

当存在多态删除场景时：

```cpp
Base* obj = new Derived();
delete obj;
```

- **若 `~Base()` 非 `virtual`**：C++ 标准明确规定通过无虚析构的基类指针删除派生对象属于**未定义行为（UB）**！常见后果是跳过 `~Derived()`，导致子类管理的堆内存、文件句柄、GPU 资源全部泄漏。
- **若 `~Base()` 为 `virtual`**：`delete obj` 经由虚表定位到真实类型，先执行 `~Derived()`，再自动向上链式调用 `~Base()`。
- **构造与析构顺序完全相反**：构造 `Base -> Derived`（地基先建）；析构 `Derived -> Base`（上层先拆）。
- **智能指针与多态容器同样适用**：无论是 `std::unique_ptr<Base>` 还是 `std::vector<Entity*>` 统一存放 `Player` / `Enemy` / `NPC` 后遍历 `delete`，底层均经由 `Base*` 销毁对象，因此 `Base` **依然必须有虚析构**。
- **基类标了 `virtual`，子类自动继承虚属性**：子类可写 `~Derived() override` 以表明意图（非强制但清晰）。
- **纯虚析构函数写法**：若希望类成为抽象类但没有其他纯虚函数，可写 `virtual ~Base() = 0;`，但**必须在类外提供定义** `Base::~Base() {}`（因为派生类销毁时必然回调基类析构）。

## 精简示例

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <vector>

// 1. 接口（抽象类）：纯虚函数 + 虚析构
class Printable {
public:
    virtual ~Printable() = default; // 接口作为多态基类，必须提供虚析构
    virtual std::string GetClassName() const = 0;
};

// 2. 多态基类：实现接口 + 提供可重写的虚函数
class Entity : public Printable {
public:
    Entity() { std::cout << "Entity constructed\n"; }
    ~Entity() override { std::cout << "Entity destroyed\n"; }

    virtual std::string GetName() const { return "Entity"; }
    std::string GetClassName() const override { return "Entity"; }
};

// 3. 派生类：管理独立堆资源 + override 重写
class Player : public Entity {
private:
    std::string m_Name;
    int* m_Inventory;
public:
    explicit Player(const std::string& name)
        : m_Name(name), m_Inventory(new int[16])
    {
        std::cout << "Player constructed\n";
    }

    ~Player() override {
        delete[] m_Inventory; // 若基类无虚析构，此处不会被执行 -> 内存泄漏 + UB！
        std::cout << "Player destroyed (inventory freed)\n";
    }

    std::string GetName() const override { return m_Name; }
    std::string GetClassName() const override { return "Player"; }
};

// 面向接口编程：接收任何实现了 Printable 的对象
void PrintInfo(const Printable& obj) {
    std::cout << "[Class]: " << obj.GetClassName() << '\n';
}

int main() {
    // 使用多态容器持有不同派生类对象（基类智能指针）
    std::vector<std::unique_ptr<Entity>> entities;
    entities.push_back(std::make_unique<Entity>());
    entities.push_back(std::make_unique<Player>("Cherno"));

    for (const auto& e : entities) {
        std::cout << "[Name]:  " << e->GetName() << '\n'; // 动态分派
        PrintInfo(*e);                                    // 接口多态
    }

    // 离开作用域自动按 Player -> Entity 顺序安全析构，无内存泄漏
}
/* 预期输出（关键片段）：
Entity constructed
Entity constructed
Player constructed
[Name]:  Entity
[Class]: Entity
[Name]:  Cherno
[Class]: Player
Entity destroyed
Player destroyed (inventory freed)
Entity destroyed
*/
```

## 对比与选型

| 声明形式 | 是否可实例化 | 子类必须重写 | 适用场景 |
| :--- | :---: | :---: | :--- |
| 普通函数 `void F()` | 可 | 否 | 非多态逻辑，零虚表开销 |
| 虚函数 `virtual void F()` | 可 | 否（有默认实现） | 允许子类按需定制的多态行为 |
| 纯虚函数 `virtual void F() = 0;` | **不可**（抽象类） | **是** | 定义接口契约，强制子类实现 |
| 虚析构 `virtual ~Base() = default;` | 可 | 否 | **所有多态基类与接口的标配** |
| 纯虚析构 `virtual ~Base() = 0;` | **不可**（抽象类） | 否 | 希望类成为抽象类但无其他纯虚函数时（**必须在类外提供空定义 `Base::~Base() {}`**） |

## 避坑与面试要点

- **多态基类铁律**：只要一个类包含任意 `virtual` 函数（或打算被通过基类指针 `delete`），就**必须**补上 `virtual ~Base() = default;`；相反，对于不打算被继承的轻量值类型（如 `Vec2`），**不要**盲目加 `virtual`，以免引入不必要的 `vptr` 内存与查表开销。
- **构造函数不能是 `virtual`**：构造基类时子类部分尚未诞生，`vptr` 此时指向基类虚表，动态分派无从谈起；同理，**切勿在构造/析构函数内调用虚函数**，它只会静态绑定到当前层级的实现。
- **纯虚析构必须提供定义**：即使写了 `virtual ~Base() = 0;`，销毁派生类时仍必然调用基类析构，缺少类外定义会导致链接期 `undefined reference` 报错。
- **警惕“对象切片（Object Slicing）”**：多态必须通过**指针或引用**传递（如 `const Entity&`、`std::unique_ptr<Entity>`）；按值传递 `void Foo(Entity e)` 会截断派生类部分，彻底丧失多态性。
- **防泄漏技巧：`protected` 非虚析构**：若某基类只用于代码复用、刻意禁止通过基类指针 `delete`，可将其非虚析构设为 `protected`，在编译期直接堵死误删风险。
