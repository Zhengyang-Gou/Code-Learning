---
order: 33
id: 21
title: 合并两个有序链表
stage: 二、线性数据结构
module: 08_Linked_Lists · 链表
difficulty: 简单
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/merge-two-sorted-lists/
tags:
  - hot100
---

# 21. 合并两个有序链表

- **链接**：[力扣 21](https://leetcode.cn/problems/merge-two-sorted-lists/)
- **难度**：简单
- **标签**：`链表` `双指针` `哑节点` `递归`

## 原题
将两个升序链表合并为一个新的 **升序** 链表并返回。新链表是通过拼接给定的两个链表的所有节点组成的。

**示例 1：**
- 输入：`l1 = [1,2,4], l2 = [1,3,4]`
- 输出：`[1,1,2,3,4,4]`

**示例 2：**
- 输入：`l1 = [], l2 = []`
- 输出：`[]`

**示例 3：**
- 输入：`l1 = [], l2 = [0]`
- 输出：`[0]`

**提示：**
- 两个链表的节点数目范围是 `[0, 50]`
- `-100 <= Node.val <= 100`
- `l1` 和 `l2` 均按 **非递减顺序** 排列

## 题意提炼
复用两条已按非递减排列的单链表节点，原地拼接成一条新的升序链表，目标时间复杂度 $O(m + n)$、额外空间复杂度 $O(1)$。

## 思路
### 1. 暴力做法与瓶颈
收集两条链表的所有节点值到数组后排序，再重新构造新链表。虽然实现简单，但排序耗时 $O((m + n) \log(m + n))$ 且需要 $O(m + n)$ 额外空间，完全浪费了**两条链表原本已经有序**的关键信息。

### 2. 核心切入点：哑节点（Dummy Head）+ 归并双指针
类比归并排序中的 `merge` 过程，用两个指针 `list1`、`list2` 分别指向两条链表当前尚未合并的最小节点：
- 引入**哑节点（哨兵节点）** `dummy = ListNode(0)` 和尾指针 `tail = dummy`，彻底省去「判断新链表头节点来自 `list1` 还是 `list2`」的繁琐分支；
- 当 `list1` 和 `list2` 均非空时，比较两者头节点的值：
  - 若 `list1.val <= list2.val`，将 `list1` 接到 `tail.next`，`list1` 后移一步；
  - 否则将 `list2` 接到 `tail.next`，`list2` 后移一步；
  - 随后统一令 `tail = tail.next` 保持 `tail` 始终指向结果链表的末尾；
- 循环结束时**至多还有一条链表剩余**，由于剩余部分本身有序且所有元素均 $\ge$ 已合并末尾，只需一次 $O(1)$ 指针拼接：`tail.next = list1 if list1 else list2`。

### 3. 手动推演示例
以 `list1 = [1, 2, 4]`、`list2 = [1, 3, 4]` 为例：
1. 初始：`dummy -> None`，`tail = dummy`，`list1 = 1(a)`，`list2 = 1(b)`
2. 第 1 步：`1 <= 1`，接 `1(a)` → `dummy -> 1`，`list1 = 2`，`tail = 1`
3. 第 2 步：`2 > 1`，接 `1(b)` → `dummy -> 1 -> 1`，`list2 = 3`，`tail = 1`
4. 第 3 步：`2 <= 3`，接 `2` → `dummy -> 1 -> 1 -> 2`，`list1 = 4`，`tail = 2`
5. 第 4 步：`4 > 3`，接 `3` → `dummy -> 1 -> 1 -> 2 -> 3`，`list2 = 4`，`tail = 3`
6. 第 5 步：`4 <= 4`，接 `4(a)` → `dummy -> 1 -> 1 -> 2 -> 3 -> 4`，`list1 = None`，循环结束
7. 收尾：`tail.next = list2`（挂上剩余的 `4(b)`），返回 `dummy.next` → `[1, 1, 2, 3, 4, 4]` ✅

### 4. 对比另一种解法：递归法
也可以递归定义 `mergeTwoLists(l1, l2)`：
- 若其一为空，直接返回另一条；
- 否则比较头节点值，较小者的 `.next` 指向剩余部分的递归合并结果，并返回较小者。

递归代码仅 6 行非常优雅，但递归深度可达 $m + n$，额外空间复杂度为 $O(m + n)$；**迭代 + 哑节点法空间严格为 $O(1)$，无栈溢出风险，是更稳健的实战方案**。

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
    def mergeTwoLists(
        self, list1: Optional[ListNode], list2: Optional[ListNode]
    ) -> Optional[ListNode]:
        dummy = ListNode(0)
        tail = dummy

        while list1 is not None and list2 is not None:
            if list1.val <= list2.val:
                tail.next = list1
                list1 = list1.next
            else:
                tail.next = list2
                list2 = list2.next
            tail = tail.next

        # 将剩余非空链表整体挂到末尾
        tail.next = list1 if list1 is not None else list2
        return dummy.next
```

- **时间复杂度**：$O(m + n)$，每次循环至少让一条链表前进一个节点，总步数不超过两链表长度之和。
- **空间复杂度**：$O(1)$，仅创建 1 个哑节点和常数级指针，复用原节点拼接。

## 易错点 & 边界
- **空链表边界**：当 `list1` 或 `list2` 为空（或全为空）时，`while` 循环不执行，直接通过 `tail.next = list1 if list1 is not None else list2` 正确返回另一条链表或 `None`。
- **漏写 `tail = tail.next`**：每挂接一个节点后必须同步推进 `tail`，否则下一轮会覆盖掉刚刚挂好的节点，最终只保留最后一个元素。
- **不要直接移动 `dummy` 且最后返回 `dummy.next`**：`dummy` 只用来锚定头节点位置，推进必须交给游标 `tail`，返回值切记去掉哨兵节点。

## 关联题
- [23. 合并 K 个升序链表](13_23_Merge_K_Sorted_Lists.md)（将双路归并扩展为 $k$ 路归并，可结合最小堆或两两分治复用本题逻辑）
- [148. 排序链表](12_148_Sort_List.md)（链表归并排序中，拆分后的合并子过程就是本题）
