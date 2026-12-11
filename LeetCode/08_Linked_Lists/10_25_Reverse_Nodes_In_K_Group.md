---
order: 37
id: 25
title: K 个一组翻转链表
stage: 二、线性数据结构
module: 08_Linked_Lists · 链表
difficulty: 困难
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/reverse-nodes-in-k-group/
tags:
  - hot100
---

# 25. K 个一组翻转链表

- **链接**：[力扣 25](https://leetcode.cn/problems/reverse-nodes-in-k-group/)
- **难度**：困难
- **标签**：`链表` `哑节点` `模拟`

## 原题
给你链表的头节点 `head` ，每 `k` 个节点一组进行翻转，请你返回修改后的链表。

`k` 是一个正整数，它的值小于或等于链表的长度。如果节点总数不是 `k` 的整数倍，那么请将最后剩余的节点保持原有顺序。

你不能只是单纯的改变节点内部的值，而是需要实际进行节点交换。

**进阶：**你可以设计一个只用 $O(1)$ 额外内存空间的算法解决此问题吗？

**示例 1：**
- 输入：`head = [1,2,3,4,5], k = 2`
- 输出：`[2,1,4,3,5]`

**示例 2：**
- 输入：`head = [1,2,3,4,5], k = 3`
- 输出：`[3,2,1,4,5]`

**提示：**
- 链表中的节点数目为 `n`
- `1 <= k <= n <= 5000`
- `0 <= Node.val <= 1000`

## 题意提炼
按固定分组大小 `k` 对单链表进行**局部原地翻转**，末尾不足 `k` 个节点的部分保持原顺序；禁止修改节点值，要求时间 $O(n)$、额外空间 $O(1)$。

## 思路
### 1. 暴力做法与瓶颈
- **栈/数组辅助法**：每读满 `k` 个节点压栈再依次弹出串接，末尾不足 `k` 个直接保留。需要 $O(k)$ 额外空间，不满足进阶 $O(1)$ 空间要求。
- **递归分组法**：每层翻转前 `k` 个再递归处理剩余部分，调用栈深度为 $O(n / k)$，同样不是严格 $O(1)$ 空间。

### 2. 核心切入点：四锚点定位 + 区间原地反转
本题本质上是 [206. 反转链表](02_206_Reverse_Linked_List.md) 和 [24. 两两交换链表中的节点](09_24_Swap_Nodes_In_Pairs.md) 的综合体。写不乱的关键在于**先把每一组的 4 个边界锚点定清楚，再做组内反转与首尾缝合**：

引入哑节点 `dummy = ListNode(0, head)`，维护上一组处理完后的尾节点 `group_prev = dummy`。每一轮执行以下 4 步：
1. **探路找组尾 `group_tail`**：从 `group_prev` 出发向前走 `k` 步。如果中途就走到 `None`，说明剩余节点不足 `k` 个，直接 `break` 结束（剩余部分天然保持原序）。
2. **锁定组内首尾与后继**：
   - `group_head = group_prev.next`（反转前的组头，也是反转后的**组尾**）
   - `group_next = group_tail.next`（下一组的开头）
3. **原地反转 `[group_head, group_tail]`**：
   - 巧妙之处：令反转指针初始为 `prev = group_next`，`curr = group_head`，循环条件为 `while curr is not group_next:`。
   - 这样第一步就会自动执行 `group_head.next = group_next`，反转结束时**组尾就已经自动接好了下一组开头**！
4. **缝合前驱并推进指针**：
   - `group_prev.next = group_tail`（前驱接上反转后的新组头 `group_tail`）
   - `group_prev = group_head`（`group_head` 已成新组尾，顺理成章作为下一组的前驱）

### 3. 手动推演示例
以 `head = [1, 2, 3, 4, 5], k = 3` 为例，初始 `dummy -> 1 -> 2 -> 3 -> 4 -> 5 -> None`：
1. **第 1 轮**：`group_prev = dummy`。
   - 从 `dummy` 走 3 步，`group_tail = 3`（凑满 3 个）。
   - 记录 `group_head = 1`，`group_next = 4`。
   - 组内反转（`prev = 4, curr = 1`）：
     - `curr = 1`：`1.next = 4`，`prev = 1, curr = 2`
     - `curr = 2`：`2.next = 1`，`prev = 2, curr = 3`
     - `curr = 3`：`3.next = 2`，`prev = 3, curr = 4`（等于 `group_next`，停止）
   - 此时局部已变为 `3 -> 2 -> 1 -> 4 -> 5`。
   - 缝合前驱：`dummy.next = 3`，更新 `group_prev = 1`。
2. **第 2 轮**：`group_prev = 1`。
   - 尝试走 3 步：`1 -> 4 -> 5 -> None`，第 3 步遇到 `None`（不足 `k = 3` 个），直接 `break`！
3. 返回 `dummy.next`，得到 `[3, 2, 1, 4, 5]` ✅。

### 4. 空间 / 时间优化与写法对比
- **先数总长度法**：也可以先遍历一遍算出总长度 `n`，之后只需循环 `n // k` 次，每轮直接翻转 `k` 次（无需探路判断），但遍历总次数同样是约 $2n$ 步（每节点探路 1 次 + 反转 1 次 vs 统计长度 1 次 + 反转 1 次）。
- **探路法优势**：逻辑自包含在单层主循环里，不需要额外维护剩余长度计数器，面试现场手写更不易出错。

## 代码实现（Python）
```python
from __future__ import annotations
from typing import Optional

# class ListNode:
#     def __init__(self, val: int = 0, next: Optional[ListNode] = None):
#         self.val = val
#         self.next = next


class Solution:
    def reverseKGroup(self, head: Optional[ListNode], k: int) -> Optional[ListNode]:
        dummy = ListNode(0, head)
        group_prev = dummy

        while True:
            # 1. 探路：从 group_prev 走 k 步找到本组尾节点
            group_tail = group_prev
            for _ in range(k):
                group_tail = group_tail.next
                if not group_tail:
                    return dummy.next

            # 2. 锁定本组头节点与下一组头节点
            group_head = group_prev.next
            group_next = group_tail.next

            # 3. 组内原地反转（prev 初值设为 group_next，自动接好后继）
            prev, curr = group_next, group_head
            while curr is not group_next:
                nxt = curr.next
                curr.next = prev
                prev = curr
                curr = nxt

            # 4. 缝合前驱并推进 group_prev 到本组新尾节点
            group_prev.next = group_tail
            group_prev = group_head
```

- **时间复杂度**：$O(n)$，每个节点至多被探路指针访问 1 次、被反转指针操作 1 次，总计 $O(n)$。
- **空间复杂度**：$O(1)$，仅使用常数级指针变量，完全满足进阶要求。

## 易错点 & 边界
- **忘记保存 `group_next` 就开始反转**：反转 `group_tail` 时会改写 `group_tail.next`，如果不先提前用 `group_next = group_tail.next` 存下来，不仅循环终止条件会失效，还会直接丢掉后续链表。
- **反转后漏接前驱或漏接后继**：每组翻转涉及两处「跨组缝合」——`group_prev.next` 必须改指新组头 `group_tail`，而旧组头 `group_head.next` 必须接上 `group_next`；把 `prev` 初值设为 `group_next` 可以天然防止漏接后继。
- **`k = 1` 或 `k == n` 的极端情况**：`k = 1` 时 `group_head == group_tail`，循环体执行 1 次把 `group_head.next` 指向 `group_next`（保持不变）并推进指针，不会死循环；`k == n` 时 `group_next` 为 `None`，同样正常翻转整条链表。

## 关联题
- [24. 两两交换链表中的节点](09_24_Swap_Nodes_In_Pairs.md)（本题 `k = 2` 时的特例）
- [206. 反转链表](02_206_Reverse_Linked_List.md)（本题组内原地反转的核心基础操作）
