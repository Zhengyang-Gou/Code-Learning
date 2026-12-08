---
order: 36
id: 24
title: 两两交换链表中的节点
stage: 二、线性数据结构
module: 08_Linked_Lists · 链表
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/swap-nodes-in-pairs/
tags:
  - hot100
---

# 24. 两两交换链表中的节点

- **链接**：[力扣 24](https://leetcode.cn/problems/swap-nodes-in-pairs/)
- **难度**：中等
- **标签**：`链表` `哑节点` `迭代` `递归`

## 原题
给你一个链表，两两交换其中相邻的节点，并返回交换后链表的头节点。你必须在不修改节点内部的值的情况下完成本题（即，只能进行节点交换）。

**示例 1：**
- 输入：`head = [1,2,3,4]`
- 输出：`[2,1,4,3]`

**示例 2：**
- 输入：`head = []`
- 输出：`[]`

**示例 3：**
- 输入：`head = [1]`
- 输出：`[1]`

**提示：**
- 链表中节点的数目在范围 `[0, 100]` 内
- `0 <= Node.val <= 100`

## 题意提炼
对单链表按每 2 个相邻节点为一组进行**原地指针交换**（禁止只修改 `val`，奇数长度时最后一个节点保持不动），目标时间 $O(n)$、额外空间 $O(1)$。

## 思路
### 1. 暴力做法与瓶颈
如果把节点依次放进数组，再把相邻下标 `(0, 1), (2, 3), ...` 交换后重新串起 `next` 指针，逻辑虽然简单，但需要 $O(n)$ 额外数组空间。既然链表节点只需调整局部 3 条引用即可交换，我们可以直接在原链表上迭代完成。

### 2. 核心切入点：哑节点 + 维护每组前驱 `prev` 的三步重连
交换相邻两个节点 `first` 和 `second` 时，**不仅要改 `first` 和 `second` 之间的指向，还必须修改指向 `first` 的前驱节点 `prev.next`**，否则链表会断裂。

因此引入哑节点 `dummy = ListNode(0, head)`，令 `prev = dummy`。只要 `prev` 后面**至少还有两个节点**（`prev.next and prev.next.next`），就记：
- `first = prev.next`
- `second = first.next`

当前局部结构为：`prev -> first -> second -> next_group`，只需执行**三步固定指针重连**将其变为 `prev -> second -> first -> next_group`：
1. `prev.next = second`（前驱改指新组头 `second`）
2. `first.next = second.next`（`first` 接住下一组开头，防止后续链表丢失）
3. `second.next = first`（`second` 反向指向 `first`，完成本组交换）

交换完成后，`first` 位于本组末尾，恰好就是**下一组的前驱**，于是令 `prev = first` 进入下一轮循环。

### 3. 手动推演示例
以 `head = [1, 2, 3, 4]` 为例，初始为 `dummy -> 1 -> 2 -> 3 -> 4 -> None`：
1. 初始：`prev = dummy`。检查 `prev.next(1)` 和 `prev.next.next(2)` 均非空：
   - `first = 1`，`second = 2`
   - `dummy.next = 2`，`1.next = 3`，`2.next = 1`
   - 链表变为：`dummy -> 2 -> 1 -> 3 -> 4 -> None`
   - 推进：`prev = first = 1`
2. 第二轮：`prev = 1`。检查 `prev.next(3)` 和 `prev.next.next(4)` 均非空：
   - `first = 3`，`second = 4`
   - `1.next = 4`，`3.next = None`，`4.next = 3`
   - 链表变为：`dummy -> 2 -> 1 -> 4 -> 3 -> None`
   - 推进：`prev = first = 3`
3. 第三轮：`prev = 3`，`prev.next` 为 `None`，循环终止。
4. 返回 `dummy.next`，得到 `[2, 1, 4, 3]` ✅。

### 4. 对比递归写法与迭代写法
- **递归写法**：把原问题拆成「交换前两个节点 `head` 与 `new_head`，再把 `head.next` 指向递归处理后的剩余链表 `swapPairs(new_head.next)`，最后 `new_head.next = head`」。代码仅 6 行，非常优雅，但递归调用栈占用 $O(n)$ 空间。
- **迭代写法（推荐）**：只需常数级指针变量，空间严格为 $O(1)$，且不存在超长链表栈溢出风险，是面试标准最优解。

## 代码实现（Python）
```python
from __future__ import annotations
from typing import Optional

# class ListNode:
#     def __init__(self, val: int = 0, next: Optional[ListNode] = None):
#         self.val = val
#         self.next = next


class Solution:
    def swapPairs(self, head: Optional[ListNode]) -> Optional[ListNode]:
        dummy = ListNode(0, head)
        prev = dummy

        # 只有后面至少存在两个节点时才需要交换
        while prev.next and prev.next.next:
            first = prev.next
            second = first.next

            # 三步重连：prev -> second -> first -> (原 second.next)
            prev.next = second
            first.next = second.next
            second.next = first

            # 交换后 first 成为本组尾节点，即下一组的前驱
            prev = first

        return dummy.next
```

- **时间复杂度**：$O(n)$，每个节点被访问和重连一次。
- **空间复杂度**：$O(1)$，仅使用哑节点与固定数量的临时指针。

## 易错点 & 边界
- **三步赋值的先后顺序不可随意打乱**：必须先执行 `first.next = second.next` 再执行 `second.next = first`（或者提前用临时变量存下 `second.next`），否则提前覆写 `second.next` 会直接丢失后面的整段链表，甚至造成 `first <-> second` 死循环成环。
- **更新 `prev` 时容易误写成 `prev = second`**：交换完成后顺序已变成 `prev -> second -> first`，`first` 才是末尾节点；若错写成 `prev = second`，下一轮会把刚换好的 `first` 再拿去和第 3 个节点交换！
- **空链表、单节点与奇数长度链表**：循环条件 `while prev.next and prev.next.next:` 必须把 `prev.next` 写在前面利用短路求值，否则空链表或偶数结尾时访问 `prev.next.next` 会报 `AttributeError`。

## 关联题
- [25. K 个一组翻转链表](10_25_Reverse_Nodes_In_K_Group.md)（本题的一般化版本，本题即 `k = 2` 的特例）
- [206. 反转链表](02_206_Reverse_Linked_List.md)（掌握单链表指针反转的底层基本功）
