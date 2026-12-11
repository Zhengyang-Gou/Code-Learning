---
order: 31
id: 141
title: 环形链表
stage: 二、线性数据结构
module: 08_Linked_Lists · 链表
difficulty: 简单
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/linked-list-cycle/
tags:
  - hot100
---

# 141. 环形链表

- **链接**：[力扣 141](https://leetcode.cn/problems/linked-list-cycle/)
- **难度**：简单
- **标签**：`链表` `双指针` `快慢指针` `哈希表`

## 原题
给你一个链表的头节点 `head` ，判断链表中是否有环。

如果链表中有某个节点，可以通过连续跟踪 `next` 指针再次到达，则链表中存在环。为了表示给定链表中的环，评测系统内部使用整数 `pos` 来表示链表尾连接到链表中的位置（索引从 0 开始）。**注意：`pos` 不作为参数进行传递** 。仅仅是为了标识链表的实际情况。

如果链表中存在环 ，则返回 `true` 。否则，返回 `false` 。

**示例 1：**
- 输入：`head = [3,2,0,-4], pos = 1`
- 输出：`true`（链表中有一个环，其尾部连接到第二个节点）

**示例 2：**
- 输入：`head = [1,2], pos = 0`
- 输出：`true`（链表中有一个环，其尾部连接到第一个节点）

**示例 3：**
- 输入：`head = [1], pos = -1`
- 输出：`false`（链表中没有环）

**提示：**
- 链表中节点的数目范围是 `[0, 10^4]`
- `-10^5 <= Node.val <= 10^5`
- `pos` 为 `-1` 或者链表中的一个 **有效索引**
- **进阶**：你能用 $O(1)$（即常量）内存解决此问题吗？

## 题意提炼
检测一条单链表是否存在环（即是否能沿 `next` 指针无限循环），要求时间复杂度 $O(n)$、额外空间复杂度 $O(1)$。

## 思路
### 1. 暴力 / 常规做法与瓶颈
使用哈希集合 `visited` 记录已经遍历过的节点引用：每次前进时检查当前节点是否已在 `visited` 中，若在则存在环，若走到 `None` 则无环。该方法时间复杂度 $O(n)$，但需要 $O(n)$ 额外空间，无法满足进阶的 $O(1)$ 内存约束。

### 2. 核心切入点：Floyd 判圈算法（龟兔赛跑 / 快慢指针）
在环形跑道上，两名速度不同的选手只要一直跑，跑得快的一定会从后面追上并套圈跑得慢的。
我们定义两个指针均从 `head` 出发：
- 慢指针 `slow` 每次前进 **1 步**；
- 快指针 `fast` 每次前进 **2 步**。

分两种情况讨论：
1. **无环**：`fast` 跑得更快，必然先抵达链表末尾（`fast is None` 或 `fast.next is None`），循环终止返回 `False`。
2. **有环**：`slow` 和 `fast` 最终都会进入环内。**为什么 `fast` 绝不会跳过 `slow` 而错过相遇？**
   - 假设二者都已入环，且从 `fast` 沿行进方向到 `slow` 的距离为 $d$（$0 \le d < L$，$L$ 为环长）；
   - 每经过 1 轮，`fast` 前进 2 步、`slow` 前进 1 步，二者之间的距离严格变为 $d - (2 - 1) = d - 1$；
   - 因为距离每次**恰好减 1**，绝不会跨过 `0`，所以至多经过 $L - 1$ 步，距离必然减到 `0`，两指针精准相遇！

### 3. 手动推演示例
以 `head = [3, 2, 0, -4]`、尾节点 `-4` 指向索引 1 的节点 `2` 为例：
1. 初始：`slow = 3`, `fast = 3`
2. 第 1 步：`slow = 2`, `fast = 0`（两者均已入环，此时 `fast` 距 `slow` 沿环距离为 $d = 2$）
3. 第 2 步：`slow = 0`, `fast = 2`（距离减 1，$d = 1$）
4. 第 3 步：`slow = -4`, `fast = -4`（距离减 1，$d = 0$，`slow is fast` 成立）→ 返回 `True` ✅

### 4. 空间优化与步长选择说明
- 相比哈希表法，Floyd 判圈法将空间从 $O(n)$ 降至 $O(1)$，且无需修改节点值或结构。
- 为什么步长选 `(1, 2)` 而不是 `(1, 3)`？若选 `(1, 3)`，每轮相对距离减少 `2`：当环长 $L$ 为**偶数**且两者入环后的初始间距为**奇数**时，间距始终为奇数，快指针每次都会直接跨过慢指针，导致**永远无法相遇**！只有步长差为 `1`（`slow` 走 1、`fast` 走 2）才能对任意环长保证在至多 1 圈内精准相遇。

## 代码实现（Python）
```python
from __future__ import annotations
from typing import Optional

# Definition for singly-linked list.
# class ListNode:
#     def __init__(self, x: int):
#         self.val = x
#         self.next = None


class Solution:
    def hasCycle(self, head: Optional[ListNode]) -> bool:
        slow = fast = head

        while fast is not None and fast.next is not None:
            slow = slow.next
            fast = fast.next.next
            if slow is fast:
                return True

        return False
```

- **时间复杂度**：$O(n)$。无环时 `fast` 走 $\lceil n / 2 \rceil$ 步到达终点；有环时 `slow` 进环前走非环长度，进环后至多再走环长 $L$ 步即被 `fast` 追上，总步数不超过 $n$。
- **空间复杂度**：$O(1)$，仅使用两个指针变量。

## 易错点 & 边界
- **先移动再判等，不能先判等再移动**：因为 `slow` 和 `fast` 均初始化为 `head`，如果把 `if slow is fast:` 放在循环开头，任何非空链表都会在第 0 步直接误判为 `True`。
- **循环条件必须同时检查 `fast` 和 `fast.next`**：因为循环体内要执行 `fast.next.next`，若只判断 `fast is not None`，当 `fast` 停在无环链表的尾节点时访问 `fast.next.next` 会触发 `AttributeError`；同时该条件也自动兼容了空链表和单节点无环链表。
- **判断相等用 `slow is fast` 而非 `slow.val == fast.val`**：不同节点完全可以拥有相同的数值，只有指向同一内存节点才说明成环。

## 关联题
- [142. 环形链表 II](05_142_Linked_List_Cycle_II.md)（本题直接进阶：不仅判环，还要用 $O(1)$ 空间精确定位入环的第一个节点）
- [287. 寻找重复数](../17_Tricks/05_287_Find_The_Duplicate_Number.md)（把数组下标映射 `i -> nums[i]` 视作静态链表，直接套用 Floyd 判圈法找重复元素）
