---
order: 39
id: 148
title: 排序链表
stage: 二、线性数据结构
module: 08_Linked_Lists · 链表
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/sort-list/
tags:
  - hot100
---

# 148. 排序链表

- **链接**：[力扣 148](https://leetcode.cn/problems/sort-list/)
- **难度**：中等
- **标签**：`链表` `归并排序` `分治` `快慢指针`

## 原题
给你链表的头结点 `head` ，请将其按 **升序** 排列并返回 **排序后的链表** 。

**进阶：**你可以在 $O(n \log n)$ 时间复杂度和常数级空间复杂度下，对链表进行排序吗？

**示例 1：**
- 输入：`head = [4,2,1,3]`
- 输出：`[1,2,3,4]`

**示例 2：**
- 输入：`head = [-1,5,3,4,0]`
- 输出：`[-1,0,3,4,5]`

**示例 3：**
- 输入：`head = []`
- 输出：`[]`

**提示：**
- 链表中节点的数目在范围 `[0, 5 * 10^4]` 内
- `-10^5 <= Node.val <= 10^5`

## 题意提炼
对单向链表按升序排序，数据规模达 $5 \times 10^4$；目标达到**时间 $O(n \log n)$**，进阶要求通过迭代方式消除递归栈，实现**额外空间 $O(1)$**。

## 思路
### 1. 暴力做法与瓶颈
- **链表插入 / 选择排序**：每次扫描未排序区间找最小值或寻找插入位置，时间复杂度 $O(n^2)$，面对 $5 \times 10^4$ 个节点必然超时。
- **转数组排序再写回**：把所有值放进数组调用内置排序（Timsort），再顺序写回节点，时间 $O(n \log n)$ 但需要 $O(n)$ 额外空间，不满足原地 $O(1)$ 空间进阶要求。

### 2. 核心切入点：归并排序天生契合链表（自底向上迭代归并）
在数组上归并排序需要 $O(n)$ 辅助数组来合并有序段；但在**链表上合并两个有序链表只需 $O(1)$ 指针重连**！同时快速排序依赖随机访问且最坏会退化到 $O(n^2)$，因此**归并排序是链表排序的最佳选择**。

- **自顶向下归并**：用快慢指针找中点断开，递归排序左右两半后再合并。时间 $O(n \log n)$，但递归深度带来 $O(\log n)$ 栈空间。
- **自底向上归并（严格 $O(1)$ 空间）**：省去递归拆分，直接按子链表长度 `step = 1, 2, 4, 8, ...` 迭代推进：
  1. 先遍历一遍统计链表总长度 `length`；
  2. 外层循环控制当前有序子链表长度 `step`（每轮翻倍 `step <<= 1`，直到 `step >= length`）；
  3. 内层循环维护已合并部分的尾节点 `prev` 和待处理指针 `curr`，每次从 `curr` 切出两段长度至多为 `step` 的子链表 `left` 与 `right`（切分时把末尾 `next` 置空断链）；
  4. 调用有序链表合并函数 `_merge(left, right)`，返回合并后的 `(merged_head, merged_tail)`，把 `prev.next` 接到 `merged_head`，并将 `prev` 推进到 `merged_tail`。

### 3. 手动推演示例
以 `head = [4, 2, 1, 3]`（`length = 4`）为例：
1. **`step = 1`**（每段长度 1，两两合并）：
   - 第 1 组：切出 `left = [4]`、`right = [2]`，剩余 `curr = [1, 3]`；合并得 `[2, 4]`，接在 `dummy` 后，`prev = 4`。
   - 第 2 组：切出 `left = [1]`、`right = [3]`，剩余 `curr = None`；合并得 `[1, 3]`，接在 `4` 后，`prev = 3`。
   - 本轮结束，链表变为：`2 -> 4 -> 1 -> 3`（每 2 个内部有序）。
2. **`step = 2`**（每段长度 2，两两合并）：
   - 第 1 组：切出 `left = [2, 4]`、`right = [1, 3]`，剩余 `curr = None`；合并得 `[1, 2, 3, 4]`，接在 `dummy` 后，`prev = 4`。
   - 本轮结束，链表变为：`1 -> 2 -> 3 -> 4`。
3. **`step = 4 >= length`**：循环结束，返回 `dummy.next` 即 `[1, 2, 3, 4]` ✅。

### 4. 空间 / 时间优化与两种归并写法对比
- **自顶向下递归归并**：代码更短（约 25 行），时间 $O(n \log n)$、空间 $O(\log n)$，若面试官未强制 $O(1)$ 空间，是快速写对的首选（注意找中点时须令 `slow = head, fast = head.next`，避免 2 节点链表无限递归）。
- **自底向上迭代归并（下文实现）**：拆成 `_split` 与 `_merge` 两个职责单一的辅助函数后逻辑同样清晰，且彻底消除递归栈开销，时间 $O(n \log n)$、空间严格 $O(1)$，一次满足全部进阶要求。

## 代码实现（Python）
```python
from __future__ import annotations
from typing import Optional

# class ListNode:
#     def __init__(self, val: int = 0, next: Optional[ListNode] = None):
#         self.val = val
#         self.next = next


class Solution:
    def sortList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if not head or not head.next:
            return head

        # 1. 统计链表总长度
        length = 0
        curr = head
        while curr:
            length += 1
            curr = curr.next

        # 2. 自底向上按步长 step = 1, 2, 4, ... 两两归并
        dummy = ListNode(0, head)
        step = 1
        while step < length:
            prev = dummy
            curr = dummy.next
            while curr:
                left = curr
                right = self._split(left, step)
                curr = self._split(right, step)
                merged_head, merged_tail = self._merge(left, right)
                prev.next = merged_head
                prev = merged_tail
            step <<= 1

        return dummy.next

    def _split(self, head: Optional[ListNode], step: int) -> Optional[ListNode]:
        """从 head 起截取前 step 个节点并断开末尾，返回剩余链表的头节点。"""
        curr = head
        for _ in range(step - 1):
            if not curr:
                break
            curr = curr.next
        if not curr:
            return None
        nxt = curr.next
        curr.next = None
        return nxt

    def _merge(
        self, l1: Optional[ListNode], l2: Optional[ListNode]
    ) -> tuple[Optional[ListNode], Optional[ListNode]]:
        """合并两个升序链表，返回 (新头节点, 新尾节点)。"""
        dummy = ListNode(0)
        tail = dummy
        while l1 and l2:
            if l1.val <= l2.val:
                tail.next = l1
                l1 = l1.next
            else:
                tail.next = l2
                l2 = l2.next
            tail = tail.next
        tail.next = l1 if l1 else l2
        while tail.next:
            tail = tail.next
        return dummy.next, tail
```

- **时间复杂度**：$O(n \log n)$，外层循环执行 $\lceil \log_2 n \rceil$ 轮，每轮内层切分与归并共线性遍历全部 $n$ 个节点。
- **空间复杂度**：$O(1)$，全过程原地重连指针，无递归栈开销。

## 易错点 & 边界
- **切分时忘记把子链表尾部置空 `curr.next = None`**：如果不显式断链，`_merge` 会一路遍历到整条原始链表末尾，导致节点重复连接甚至死循环成环。
- **`_merge` 返回尾节点时漏掉未走完的剩余段**：当 `tail.next = l1 if l1 else l2` 挂上剩余子链表后，`tail` 仍停留在接缝前，**必须用 `while tail.next: tail = tail.next` 走到真正的末尾**，否则下一组结果会覆盖掉本组后半段！
- **空链表与单节点链表（`[]` / `[1]`）**：开头直接 `if not head or not head.next: return head` 拦截；若使用自顶向下递归版本，还必须确保 2 节点链表能正确拆成 `1 + 1`（`fast = head.next`）而非 `2 + 0` 导致栈溢出。

## 关联题
- [21. 合并两个有序链表](06_21_Merge_Two_Sorted_Lists.md)（本题 `_merge` 归并步骤的基础原型）
- [23. 合并 K 个升序链表](13_23_Merge_K_Sorted_Lists.md)（从两路归并进一步扩展为多路归并）
