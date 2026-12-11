---
order: 35
id: 19
title: 删除链表的倒数第 N 个结点
stage: 二、线性数据结构
module: 08_Linked_Lists · 链表
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/remove-nth-node-from-end-of-list/
tags:
  - hot100
---

# 19. 删除链表的倒数第 N 个结点

- **链接**：[力扣 19](https://leetcode.cn/problems/remove-nth-node-from-end-of-list/)
- **难度**：中等
- **标签**：`链表` `双指针` `哑节点`

## 原题
给你一个链表，删除链表的倒数第 `n` 个结点，并且返回链表的头结点。

**进阶：**你能尝试使用一趟扫描实现吗？

**示例 1：**
- 输入：`head = [1,2,3,4,5], n = 2`
- 输出：`[1,2,3,5]`

**示例 2：**
- 输入：`head = [1], n = 1`
- 输出：`[]`

**示例 3：**
- 输入：`head = [1,2], n = 1`
- 输出：`[1]`

**提示：**
- 链表中结点的数目为 `sz`
- `1 <= sz <= 30`
- `0 <= Node.val <= 100`
- `1 <= n <= sz`

## 题意提炼
在单向链表中原地删除**倒数第 `n` 个节点**并返回新头节点；单链表无法从尾向前遍历，目标是用**一趟扫描、时间 $O(L)$、额外空间 $O(1)$**完成定位与删除。

## 思路
### 1. 暴力做法与瓶颈
- **两趟扫描计数法**：第一趟遍历求链表总长度 `L`，第二趟从头走 `L - n` 步找到待删节点的前驱再删除。时间 $O(L)$、空间 $O(1)$，但需要遍历两趟，未满足进阶要求。
- **栈 / 数组缓存法**：遍历时把所有节点压入栈，再弹出 `n` 次找到前驱节点。虽然只需一趟扫描，但额外空间退化为 $O(L)$。

### 2. 核心切入点：固定间距快慢指针（滑动标尺）+ 哑节点
想删除单链表中的某个节点，关键在于精准停在它的**前驱节点**。如果被删的是头节点（`n == L`），头节点没有前驱，特判极易出错，因此先引入哑节点 `dummy = ListNode(0, head)`，把「删头节点」和「删中间/尾节点」完全统一起来。

为了让 `slow` 在**一趟遍历**结束时恰好停在倒数第 `n` 个节点的前驱位置（即倒数第 `n + 1` 个节点），可以让 `fast` 和 `slow` 保持**恒定步距 `n`**：
1. `fast` 与 `slow` 均从 `dummy` 出发；
2. 先让 `fast` 单独向前走 `n` 步，此时 `fast` 领先 `slow` 恰好 `n` 个位置；
3. 接着 `fast` 与 `slow` 同步每次前进一步，直到 `fast` 抵达尾节点（`fast.next is None`）；
4. 此时 `fast` 处于倒数第 `1` 个节点，落后它 `n` 步的 `slow` 必然恰好处于倒数第 `n + 1` 个节点——也就是待删节点的前驱！执行 `slow.next = slow.next.next` 即可完成删除。

> **循环不变量**：同步移动阶段，任意时刻 `fast` 始终领先 `slow` 恰好 `n` 步；终点 `fast` 到达最后一个节点时，`slow.next` 即为倒数第 `n` 个节点。

### 3. 手动推演示例
以 `head = [1, 2, 3, 4, 5], n = 2` 为例，加上哑节点后为 `dummy -> 1 -> 2 -> 3 -> 4 -> 5`：
1. 初始化：`slow = dummy`，`fast = dummy`。
2. `fast` 先走 `n = 2` 步：`dummy -> 1 -> 2`，此时 `fast = 2`，`slow = dummy`（间距为 `2`）。
3. 同步前进（条件 `fast.next is not None`）：
   - 第 1 步：`fast = 3`，`slow = 1`
   - 第 2 步：`fast = 4`，`slow = 2`
   - 第 3 步：`fast = 5`，`slow = 3`
4. 此时 `fast.next` 为 `None`，循环停止，`slow` 停在节点 `3`（待删节点 `4` 的前驱）。
5. 执行 `slow.next = slow.next.next`，链表变为 `dummy -> 1 -> 2 -> 3 -> 5`，返回 `dummy.next` 即 `[1, 2, 3, 5]` ✅。

### 4. 空间 / 时间优化与写法对比
- 另一种常见写法是让 `fast` 先走 `n + 1` 步（从 `dummy` 走到 `n + 1` 步后，循环条件改为 `while fast:`）。两种写法完全等价，但**走 `n` 步 + `while fast.next:`** 更不容易越界，且 `fast` 始终指向有效节点，语义更直观。
- 与两趟扫描相比，快慢指针虽然总指针移动次数同为约 $2L - n$ 次，但对缓存局部性更友好（双指针局部滑动，仅一趟顺序访问），在流式/超长链表中优势明显。

## 代码实现（Python）
```python
from __future__ import annotations
from typing import Optional

# class ListNode:
#     def __init__(self, val: int = 0, next: Optional[ListNode] = None):
#         self.val = val
#         self.next = next


class Solution:
    def removeNthFromEnd(self, head: Optional[ListNode], n: int) -> Optional[ListNode]:
        dummy = ListNode(0, head)
        fast = slow = dummy

        # 1. fast 先向前走 n 步，拉开固定间距 n
        for _ in range(n):
            fast = fast.next

        # 2. 同步前进，直到 fast 抵达最后一个节点
        while fast.next:
            fast = fast.next
            slow = slow.next

        # 3. 此时 slow 恰好指向倒数第 n 个节点的前驱
        slow.next = slow.next.next
        return dummy.next
```

- **时间复杂度**：$O(L)$，其中 $L$ 为链表长度，`fast` 指针只需从头到尾遍历链表一趟。
- **空间复杂度**：$O(1)$，仅使用了哑节点与两个常驻指针。

## 易错点 & 边界
- **删除头节点（`n == sz`）**：例如 `head = [1], n = 1` 或 `head = [1, 2], n = 2`。若不使用 `dummy`，`fast` 先走 `n` 步就会落到 `None`，必须额外特判返回 `head.next`；加上 `dummy` 后 `slow` 会自然停在 `dummy`，统一逻辑零特判。
- **返回值必须是 `dummy.next` 而非 `head`**：当原头节点恰好被删除时，`head` 指向的已是废弃节点，返回 `head` 会出错。
- **间距错位（差 1 错误）**：记住「**删节点要找前驱**」——如果从 `dummy` 出发，`fast` 走 `n` 步配 `while fast.next:`，或者走 `n + 1` 步配 `while fast:`，切勿混用导致错删倒数第 `n - 1` 或 `n + 1` 个节点。

## 关联题
- [160. 相交链表](01_160_Intersection_Of_Two_Linked_Lists.md)（同样利用双指针消除链表长度差）
- [24. 两两交换链表中的节点](09_24_Swap_Nodes_In_Pairs.md)（同样依赖哑节点简化头节点变更操作）
