---
order: 30
id: 234
title: 回文链表
stage: 二、线性数据结构
module: 08_Linked_Lists · 链表
difficulty: 简单
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/palindrome-linked-list/
tags:
  - hot100
---

# 234. 回文链表

- **链接**：[力扣 234](https://leetcode.cn/problems/palindrome-linked-list/)
- **难度**：简单
- **标签**：`链表` `双指针` `快慢指针` `反转链表`

## 原题
给你一个单链表的头节点 `head` ，请你判断该链表是否为回文链表。如果是，返回 `true` ；否则，返回 `false` 。

**示例 1：**
- 输入：`head = [1,2,2,1]`
- 输出：`true`

**示例 2：**
- 输入：`head = [1,2]`
- 输出：`false`

**提示：**
- 链表中节点数目在范围 `[1, 10^5]` 内
- `0 <= Node.val <= 9`
- **进阶**：你能否用 $O(n)$ 时间复杂度和 $O(1)$ 空间复杂度解决此题？

## 题意提炼
判断一条单链表的节点值序列是否前后对称，进阶要求**时间 $O(n)$ 且额外空间 $O(1)$**。

## 思路
### 1. 暴力 / 常规做法与瓶颈
- **转数组 + 双指针**：遍历链表把所有 `val` 存入数组 `vals`，再判断 `vals == vals[::-1]` 或首尾双指针向中间比对。时间 $O(n)$，但额外空间 $O(n)$，不满足进阶的 $O(1)$ 空间要求。
- **递归栈反向比对**：利用系统递归栈逆序回溯链表，同时用外部指针正序推进比对，本质仍消耗 $O(n)$ 栈空间。

### 2. 核心切入点：快慢指针找中点 + 原地反转后半段
单链表不能从尾向前遍历，导致无法像数组一样直接做首尾双指针。但只要我们**把后半段链表原地反转**，就可以从「链表头」和「原链表尾」同时向中间单向遍历比对！完整流程分为四步：
1. **快慢指针定位前半段尾节点**：初始化 `slow = fast = head`，每轮 `slow` 走 1 步、`fast` 走 2 步，循环条件为 `fast.next and fast.next.next`。结束时：
   - 偶数长度（如 `1->2->2->1`）：`slow` 停在第 1 个 `2`（前半段尾）；
   - 奇数长度（如 `1->2->3->2->1`）：`slow` 停在正中央 `3`（前半段多包含 1 个中心节点）。
2. **原地反转后半段**：从 `slow.next` 开始调用 [206. 反转链表](02_206_Reverse_Linked_List.md) 的迭代逻辑，得到反转后的后半段头节点 `second_head`。
3. **双指针逐一比对**：`p1 = head`、`p2 = second_head`，只要 `p2 is not None` 就比较 `p1.val == p2.val`（后半段长度恒 $\le$ 前半段，奇数长度的中心节点天然被忽略）。
4. **恢复链表结构**：再次反转 `second_head` 并重新接回 `slow.next`，保证函数不破坏输入链表。

### 3. 手动推演示例
以奇数长度 `head = [1, 2, 3, 2, 1]` 为例：
1. 找中点：初始 `slow = 1, fast = 1` → 第 1 步 `slow = 2, fast = 3` → 第 2 步 `slow = 3, fast = 1(尾)`；`fast.next` 为空停止，`first_half_end = 3`。
2. 反转后半段 `2 -> 1`：得到 `second_head = 1 -> 2 -> None`。
3. 同步比对：
   - 第 1 步：`p1 = 1, p2 = 1` 相等 → 均后移；
   - 第 2 步：`p1 = 2, p2 = 2` 相等 → 均后移；
   - 第 3 步：`p2 = None`，循环结束，`is_pal = True`。
4. 恢复后半段：`first_half_end.next = reverse(second_head)`，原链表恢复为 `1 -> 2 -> 3 -> 2 -> 1`，返回 `True` ✅

### 4. 空间优化与工程考量
相比数组拷贝法，本算法将空间复杂度从 $O(n)$ 降至严格 $O(1)$，是链表三大基础技巧（**快慢指针 + 反转链表 + 双指针比对**）的经典综合应用。面试中主动补上**恢复原链表**的第 4 步通常是重要加分项（避免只读查询接口产生副作用）；需注意在多线程并发访问同一链表时，原地修改策略本身并不线程安全。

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
    def isPalindrome(self, head: Optional[ListNode]) -> bool:
        if head is None or head.next is None:
            return True

        # 1. 快慢指针找到前半段尾节点（下中位点）
        slow, fast = head, head
        while fast.next is not None and fast.next.next is not None:
            slow = slow.next
            fast = fast.next.next

        # 2. 反转后半段链表
        second_half_start = self._reverse(slow.next)

        # 3. 双指针比对前半段与反转后的后半段
        p1, p2 = head, second_half_start
        result = True
        while p2 is not None:
            if p1.val != p2.val:
                result = False
                break
            p1 = p1.next
            p2 = p2.next

        # 4. 恢复后半段原状，保持输入结构不被破坏
        slow.next = self._reverse(second_half_start)
        return result

    def _reverse(self, head: Optional[ListNode]) -> Optional[ListNode]:
        prev: Optional[ListNode] = None
        curr = head
        while curr is not None:
            nxt = curr.next
            curr.next = prev
            prev = curr
            curr = nxt
        return prev
```

- **时间复杂度**：$O(n)$，找中点、反转、比对与恢复均为线性扫描，总遍历次数约为 $2n$。
- **空间复杂度**：$O(1)$，仅使用常数个指针变量原地操作。

## 易错点 & 边界
- **快慢指针循环条件决定奇偶对齐**：若写成 `while fast and fast.next`，偶数长度时 `slow` 会停在后半段第一个节点而不是前半段尾节点，后续恢复链表时很难接回前驱。使用 `while fast.next and fast.next.next` 可以让 `slow` 稳定落在前半段末尾，奇偶长度统一用 `while p2 is not None` 比对即可。
- **不要在比对发现不等时直接 `return False`**：若提前返回会跳过第 4 步恢复链表，导致输入链表处于断裂或局部反转的脏状态；应先记录 `result = False` 并 `break`，恢复后再返回。
- **单节点与两节点边界**：单节点直接返回 `True`；两节点（如 `[1, 2]`）时 `slow` 停在头节点，`slow.next` 为第 2 个节点，反转后仍为自身，比对 `1 != 2` 后恢复并返回 `False`。

## 关联题
- [206. 反转链表](02_206_Reverse_Linked_List.md)（本题原地反转后半段的核心子过程）
- [148. 排序链表](12_148_Sort_List.md)（同样使用快慢指针定位下中位点，将链表一分为二）
