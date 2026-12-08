---
order: 28
id: 160
title: 相交链表
stage: 二、线性数据结构
module: 08_Linked_Lists · 链表
difficulty: 简单
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/intersection-of-two-linked-lists/
tags:
  - hot100
---

# 160. 相交链表

- **链接**：[力扣 160](https://leetcode.cn/problems/intersection-of-two-linked-lists/)
- **难度**：简单
- **标签**：`链表` `双指针` `哈希表`

## 原题
给你两个单链表的头节点 `headA` 和 `headB` ，请你找出并返回两个单链表相交的起始节点。如果两个链表不存在相交节点，返回 `null` 。

图示两个链表在节点 `c1` 开始相交：
- 链表 A：`a1 -> a2 -> c1 -> c2 -> c3`
- 链表 B：`b1 -> b2 -> b3 -> c1 -> c2 -> c3`

题目数据 **保证** 整个链式结构中不存在环。

**注意**，函数返回结果后，链表必须 **保持其原始结构** 。

**示例 1：**
- 输入：`intersectVal = 8, listA = [4,1,8,4,5], listB = [5,6,1,8,4,5], skipA = 2, skipB = 3`
- 输出：`Intersected at '8'`（相交节点的值为 `8`，注意：若两个链表相交则不能为 `0`；两链表在各自跳过的节点数之后指向同一个内存地址的节点）

**示例 2：**
- 输入：`intersectVal = 2, listA = [1,9,1,2,4], listB = [3,2,4], skipA = 3, skipB = 1`
- 输出：`Intersected at '2'`

**示例 3：**
- 输入：`intersectVal = 0, listA = [2,6,4], listB = [1,5], skipA = 3, skipB = 2`
- 输出：`null`（两链表不相交，返回 `null`）

**提示：**
- `listA` 中节点数目为 `m`，`listB` 中节点数目为 `n`
- `1 <= m, n <= 3 * 10^4`
- `1 <= Node.val <= 10^5`
- `0 <= skipA <= m`，`0 <= skipB <= n`
- 如果 `listA` 和 `listB` 没有交点，`intersectVal` 为 `0`；否则为 `listA[skipA]`（也等于 `listB[skipB]`）
- **进阶**：你能否设计一个时间复杂度 $O(m + n)$ 、仅用 $O(1)$ 内存的解决方案？

## 题意提炼
在两个无环单链表中找到**第一个共享内存地址（引用相同）的节点**；要求不破坏原链表结构，并以时间 $O(m + n)$、额外空间 $O(1)$ 完成。

## 思路
### 1. 暴力做法与瓶颈
- **双重循环**：对链表 A 的每个节点遍历链表 B 判断引用是否相同，时间 $O(m \times n)$，效率过低。
- **哈希集合**：先把链表 A 的所有节点引用存入 `set`，再遍历链表 B 查找第一个命中 `set` 的节点。时间 $O(m + n)$，但需要 $O(m)$ 额外空间，不满足进阶的 $O(1)$ 空间要求。

### 2. 核心切入点：双指针拼接路径，自动消除长度差
两个链表之所以不能直接同步遍历就相遇，唯一原因是**相交前的独有段长度不同**。设：
- 链表 A 独有段长度为 $a$，链表 B 独有段长度为 $b$，公共尾部长度为 $c$（若不相交则 $c = 0$）。

让指针 `pA` 从 `headA` 出发、`pB` 从 `headB` 出发，每次各走一步；当谁走到末尾 `None` 时，就无缝切换到**另一条链表的头节点**继续走：
- **若两链表相交（$c > 0$）**：
  - `pA` 走过路径 `A独有 -> 公共段 -> B独有`，到达交点时总步数为 $a + c + b$；
  - `pB` 走过路径 `B独有 -> 公共段 -> A独有`，到达交点时总步数为 $b + c + a$；
  - 二者步数严格相等，必然在**第一个相交节点**相遇！
- **若两链表不相交（$c = 0$）**：
  - `pA` 走完 A 再走完 B，共 $m + n$ 步后到达 `None`；
  - `pB` 走完 B 再走完 A，共 $n + m$ 步后同时到达 `None`；
  - 此时 `pA is pB`（同为 `None`），循环自然结束并返回 `None`。

### 3. 手动推演示例
以 `A: 4 -> 1 -> 8 -> 4 -> 5`（$a = 2, c = 3$）、`B: 5 -> 6 -> 1 -> 8 -> 4 -> 5`（$b = 3, c = 3$）为例：
1. 初始：`pA = 4(A)`, `pB = 5(B)`
2. 走 5 步后：`pA` 走完 A 变成 `None`，`pB` 停在 `5(尾)`
3. 第 6 步：`pA` 切到 `headB = 5(B)`，`pB` 走完 B 变成 `None`
4. 第 7 步：`pA` 到 `6(B)`，`pB` 切到 `headA = 4(A)`
5. 第 8 步：`pA` 到 `1(B)`，`pB` 到 `1(A)`（注意地址不同）
6. 第 9 步：`pA` 和 `pB` 同时到达共享节点 `8`，`pA is pB` 成立 → 返回节点 `8` ✅

### 4. 对比另一种 $O(1)$ 空间解法：显式计算长度差
也可以先各遍历一遍求出长度 $m, n$，让较长链表的指针先走 $|m - n|$ 步对齐到距尾部相同位置，再双指针同步前进寻找首次 `pA is pB`。二者时间均为 $O(m + n)$、空间均为 $O(1)$，但**路径拼接法无需显式计数，代码仅需 6 行且逻辑高度统一**。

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
    def getIntersectionNode(
        self, headA: Optional[ListNode], headB: Optional[ListNode]
    ) -> Optional[ListNode]:
        pA, pB = headA, headB

        # 最多走 m + n 步：相交则在交点相遇，不相交则同时变为 None
        while pA is not pB:
            pA = pA.next if pA else headB
            pB = pB.next if pB else headA

        return pA
```

- **时间复杂度**：$O(m + n)$，两个指针至多各自遍历 `headA` 和 `headB` 一次。
- **空间复杂度**：$O(1)$，仅使用两个指针变量。

## 易错点 & 边界
- **切换时机必须判断 `if pA` 而非 `if pA.next`**：如果在 `pA.next is None` 时就直接跳到 `headB`，两链表就会跳过共同的 `None` 节点；当两链表**不相交且长度不同**时，`pA` 和 `pB` 永远无法同时到达 `None`，从而陷入死循环！
- **相交判断的是节点引用（`is`）而非节点值（`val`）**：例如示例 1 中两链表在交点 `8` 之前都出现过值为 `1` 的节点，但它们是不同的内存对象，绝不能比较 `pA.val == pB.val`。
- **一链表是另一链表的后缀或两链表等长不相交**：前者在第一趟即可直接相遇（无需切链），后者在第一趟末尾同时到达 `None` 退出循环，均能自然兼容。

## 关联题
- [142. 环形链表 II](05_142_Linked_List_Cycle_II.md)（若将其中一条链表尾节点连到头节点，本题可直接转化为找环入口问题）
- [236. 二叉树的最近公共祖先](../11_Binary_Trees/14_236_Lowest_Common_Ancestor_Of_A_Binary_Tree.md)（在带父指针的树中，找最近公共祖先本质上就是两条到根路径的相交链表问题）
