---
order: 34
id: 2
title: 两数相加
stage: 二、线性数据结构
module: 08_Linked_Lists · 链表
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/add-two-numbers/
tags:
  - hot100
---

# 2. 两数相加

- **链接**：[力扣 2](https://leetcode.cn/problems/add-two-numbers/)
- **难度**：中等
- **标签**：`链表` `数学` `模拟` `哑节点`

## 原题
给你两个 **非空** 的链表，表示两个非负的整数。它们每位数字都是按照 **逆序** 的方式存储的，并且每个节点只能存储 **一位** 数字。

请你将两个数相加，并以相同形式返回一个表示和的链表。

你可以假设除了数字 0 之外，这两个数都不会以 0 开头。

**示例 1：**
- 输入：`l1 = [2,4,3], l2 = [5,6,4]`
- 输出：`[7,0,8]`（解释：`342 + 465 = 807`）

**示例 2：**
- 输入：`l1 = [0], l2 = [0]`
- 输出：`[0]`

**示例 3：**
- 输入：`l1 = [9,9,9,9,9,9,9], l2 = [9,9,9,9]`
- 输出：`[8,9,9,9,0,0,0,1]`

**提示：**
- 每个链表中的节点数在范围 `[1, 100]` 内
- `0 <= Node.val <= 9`
- 题目数据保证列表表示的数字不含前导零

## 题意提炼
两个非负大整数以**低位在前（逆序）**的单链表形式存储，逐位模拟十进制竖式加法并处理进位，返回同样逆序的结果链表，目标时间 $O(\max(m, n))$、额外辅助空间 $O(1)$。

## 思路
### 1. 暴力做法与瓶颈
将两条链表还原成整数相加后再逐位拆回链表。虽然 Python 原生支持大整数不会溢出，但在 C++/Java 等强类型语言中，长度高达 `100` 位的整数远远超出 `64` 位整型上限，且违背了本题「按位高精度模拟与链表构造」的考察意图。

### 2. 核心切入点：逆序天然对齐低位 + 单循环统一处理进位
因为链表的头节点恰好对应**个位**，从头到尾遍历的顺序与小学竖式加法「从个位向高位逐位相加、满十进一」完全一致，无需提前反转链表！

利用哑节点 `dummy` 锚定结果链表头部，维护进位 `carry = 0`，将循环条件设为：
> **`while l1 is not None or l2 is not None or carry:`**

这一个条件可以把三种常见分支完美融为一体：
1. **两链表均未走完**：取出 `v1 = l1.val`、`v2 = l2.val` 参与求和；
2. **两链表长度不等**：已走完的那一条当前位自动补 `0`，无需在循环外再写两个收尾循环；
3. **最高位仍有进位**（如 `99 + 1 = 100`）：即使 `l1` 和 `l2` 均已为空，只要 `carry != 0`，循环仍会多执行一轮自动追加最高位节点 `1`。

每轮核心计算：
- `total = v1 + v2 + carry`
- 新进位 `carry = total // 10`，当前位数字 `digit = total % 10`（可用 `divmod(total, 10)` 一次算出）；
- 构造 `ListNode(digit)` 接到 `tail.next` 并推进 `tail`。

### 3. 手动推演示例
以 `l1 = [2, 4, 3]`（342）、`l2 = [5, 6, 4]`（465）为例：
1. 初始：`dummy -> None`, `tail = dummy`, `carry = 0`
2. 第 1 轮：`v1 = 2, v2 = 5, carry = 0` → `total = 7` → `carry = 0, digit = 7`；结果 `7`，`l1 = 4, l2 = 6`
3. 第 2 轮：`v1 = 4, v2 = 6, carry = 0` → `total = 10` → `carry = 1, digit = 0`；结果 `7 -> 0`，`l1 = 3, l2 = 4`
4. 第 3 轮：`v1 = 3, v2 = 4, carry = 1` → `total = 8` → `carry = 0, digit = 8`；结果 `7 -> 0 -> 8`，`l1 = None, l2 = None`
5. 此时 `l1 is None, l2 is None, carry == 0`，循环结束，返回 `dummy.next` → `[7, 0, 8]` ✅

### 4. 空间优化与变体延伸
- **辅助空间分析**：返回结果链表本身属于输出空间，除此之外只用到常数个变量，额外辅助空间为 $O(1)$；若题目允许就地修改输入，也可直接复用较长链表的节点写回结果以省去新建节点开销，但通常保持输入只读更安全。
- **延伸思考（若数字改为正序存储）**：高位在前时无法直接从头进位，可借助两个栈将数字压栈弹出（或先反转链表相加再反转结果）转化为本题。

## 代码实现（Python）
```python
from __future__ import annotations
from typing import Optional

# Definition for singly-linked list.
# class ListNode:
#     def __init__(self, val: int = 0, next: Optional[ListNode] = None):
#         self.val = val
#         self.next = next


class Solution:
    def addTwoNumbers(
        self, l1: Optional[ListNode], l2: Optional[ListNode]
    ) -> Optional[ListNode]:
        dummy = ListNode(0)
        tail = dummy
        carry = 0

        while l1 is not None or l2 is not None or carry:
            v1 = l1.val if l1 is not None else 0
            v2 = l2.val if l2 is not None else 0

            carry, digit = divmod(v1 + v2 + carry, 10)
            tail.next = ListNode(digit)
            tail = tail.next

            if l1 is not None:
                l1 = l1.next
            if l2 is not None:
                l2 = l2.next

        return dummy.next
```

- **时间复杂度**：$O(\max(m, n))$，其中 $m, n$ 分别为 `l1` 和 `l2` 的长度，循环次数至多为 $\max(m, n) + 1$。
- **空间复杂度**：$O(1)$（不计返回值本身占用的 $O(\max(m, n))$ 输出链表空间）。

## 易错点 & 边界
- **漏掉最高位进位**：如 `[5] + [5] = [0, 1]` 或示例 3 中连续进位，如果循环条件只写 `while l1 or l2` 而忘了在结束后补 `carry`，就会丢失最高位的 `1`；把 `or carry` 直接写进 `while` 条件最简洁且永不遗漏。
- **链表不等长时的空指针异常**：当其中一条链表先遍历完变为 `None` 时，取值和后移都必须先判空（`if l1 is not None`），否则访问 `l1.val` 或 `l1.next` 会直接报 `AttributeError`。
- **双零输入 `[0] + [0]`**：两条链表均非空，会正常进入循环一次生成节点 `0` 并退出，返回 `[0]` 符合预期。

## 关联题
- [21. 合并两个有序链表](06_21_Merge_Two_Sorted_Lists.md)（同样借助哑节点 `dummy` 与双指针同步推进构造新链表）
- [19. 删除链表的倒数第 N 个结点](08_19_Remove_Nth_Node_From_End_Of_List.md)（同样利用哑节点消除头节点特判的经典链表模板）
