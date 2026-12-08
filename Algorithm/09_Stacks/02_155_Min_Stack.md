---
order: 43
id: 155
title: 最小栈
stage: 二、线性数据结构
module: 09_Stacks · 栈
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/min-stack/
tags:
  - hot100
---

# 155. 最小栈

- **链接**：[力扣 155](https://leetcode.cn/problems/min-stack/)
- **难度**：中等
- **标签**：`栈` `设计` `辅助栈`

## 原题
设计一个支持 `push` ，`pop` ，`top` 操作，并能在常数时间内检索到最小元素的栈。

实现 `MinStack` 类：
- `MinStack()` 初始化堆栈对象。
- `void push(int val)` 将元素 `val` 推入堆栈。
- `void pop()` 删除堆栈顶部的元素。
- `int top()` 获取堆栈顶部的元素。
- `int getMin()` 获取堆栈中的最小元素。

**示例 1：**
- 输入：
  `["MinStack","push","push","push","getMin","pop","top","getMin"]`
  `[[],[-2],[0],[-3],[],[],[],[]]`
- 输出：`[null,null,null,null,-3,null,0,-2]`
- 解释：
  - `MinStack minStack = new MinStack();`
  - `minStack.push(-2);`
  - `minStack.push(0);`
  - `minStack.push(-3);`
  - `minStack.getMin();` → 返回 `-3`
  - `minStack.pop();`
  - `minStack.top();` → 返回 `0`
  - `minStack.getMin();` → 返回 `-2`

**提示：**
- `-2^31 <= val <= 2^31 - 1`
- `pop`、`top` 和 `getMin` 操作总是在 **非空栈** 上调用
- `push`、`pop`、`top` 和 `getMin` 最多被调用 `3 * 10^4` 次

## 题意提炼
设计一个自定义栈，在支持标准栈操作的同时，保证 `push`、`pop`、`top`、`getMin` 四个操作全部达到**严格 $O(1)$ 时间复杂度**。

## 思路
### 1. 暴力做法与瓶颈
- **临时遍历**：仅维护普通栈，`getMin()` 时扫描栈内全部元素，时间 $O(n)$，不满足常数时间要求。
- **单变量维护 `min_val`**：入栈时更新 `min_val = min(min_val, val)` 虽然能 $O(1)$ 查询，但一旦当前最小值被 `pop()` 弹出，栈中剩下的「次小值」信息已经丢失，无法在 $O(1)$ 内恢复。

### 2. 核心切入点：前缀最小值快照（同步辅助栈）
栈的操作严格限制在**栈顶**进行，由此带来一个关键不变量：
> 当某个元素 `val` 入栈后，只要它还没有被弹出，**位于它下方的所有元素集合是永远不会发生变化的**！

这意味着：**从栈底到当前位置 `i` 的前缀最小值是静态固定的**。我们只需用一个与数据栈 `stack` 严格等高的辅助栈 `min_stack`，同步记录「当前栈状态下的最小值」：
- `push(val)`：
  - 数据栈 `stack.append(val)`；
  - 辅助栈压入当前前缀最小值：若 `min_stack` 为空则压入 `val`，否则压入 `min(val, min_stack[-1])`。
- `pop()`：两个栈同时执行 `pop()`，栈顶快照自动回退到上一个状态的最小值。
- `top()`：返回 `stack[-1]`。
- `getMin()`：直接返回 `min_stack[-1]`。

### 3. 手动推演示例
按示例 1 操作序列逐步观察双栈状态（左侧为栈底，右侧为栈顶）：
1. `push(-2)`：`stack = [-2]`，`min_stack = [-2]`
2. `push(0)`：`stack = [-2, 0]`，`min_stack = [-2, -2]`（`min(0, -2) = -2`）
3. `push(-3)`：`stack = [-2, 0, -3]`，`min_stack = [-2, -2, -3]`（`min(-3, -2) = -3`）
4. `getMin()`：返回 `min_stack[-1] = -3`
5. `pop()`：双栈同步弹出 → `stack = [-2, 0]`，`min_stack = [-2, -2]`
6. `top()`：返回 `stack[-1] = 0`
7. `getMin()`：返回 `min_stack[-1] = -2` ✅

### 4. 空间优化与进阶对比
- **非同步压缩辅助栈**：只在 `val <= min_stack[-1]` 时才向 `min_stack` 压栈，出栈时只有当 `stack.pop() == min_stack[-1]` 才同步弹出 `min_stack`。在递增输入下可显著节省空间（最坏仍为 $O(n)$），但容易漏写等号。
- **单栈存差值法（额外空间 $O(1)$）**：栈中只存 `val - min_val`，配合一个 `min_val` 变量在入栈出栈时还原原值与旧最小值。但该方法逻辑隐晦，且在定长整型语言中有溢出风险。**面试与工程中最推荐「同步辅助栈」或单栈存元组 `(val, cur_min)`**，逻辑零歧义。

## 代码实现（Python）
```python
class MinStack:
    def __init__(self) -> None:
        self.stack: list[int] = []
        self.min_stack: list[int] = []

    def push(self, val: int) -> None:
        self.stack.append(val)
        cur_min = val if not self.min_stack else min(val, self.min_stack[-1])
        self.min_stack.append(cur_min)

    def pop(self) -> None:
        self.stack.pop()
        self.min_stack.pop()

    def top(self) -> int:
        return self.stack[-1]

    def getMin(self) -> int:
        return self.min_stack[-1]
```

- **时间复杂度**：所有操作（`push`、`pop`、`top`、`getMin`）均为 $O(1)$。
- **空间复杂度**：$O(n)$，辅助栈与数据栈等长，存储 $n$ 个历史最小值快照。

## 易错点 & 边界
- **压缩辅助栈漏写等号**：若采用「非同步辅助栈」优化，当连续压入两个相同最小值（如 `push(0)`、`push(0)`）时，`val <= min_stack[-1]` 必须带等号入栈，否则弹出第一个 `0` 时会把 `min_stack` 中唯一的 `0` 误删。
- **空栈首元素入栈**：首次调用 `push` 时 `min_stack` 为空，切忌直接写 `min(val, self.min_stack[-1])` 引发越界（也可以预先在 `min_stack` 放入哨兵，但判空写法无需处理浮点 `math.inf` 类型问题）。
- **差值法的整型溢出隐患**：数据范围达到 $[-2^{31}, 2^{31}-1]$，若用差值法在 C++/Java 中计算 `val - min_val` 会超出 32 位有符号整数范围，必须改用 64 位整数；同步辅助栈完全规避此问题。

## 关联题
- [239. 滑动窗口最大值](../07_Substrings/02_239_Sliding_Window_Maximum.md)（从「栈内实时极值」扩展到「队列/窗口实时极值」，使用单调队列维护）
- [146. LRU 缓存](../08_Linked_Lists/14_146_LRU_Cache.md)（同为经典数据结构设计题，通过组合数据结构让全部接口达到 $O(1)$）
