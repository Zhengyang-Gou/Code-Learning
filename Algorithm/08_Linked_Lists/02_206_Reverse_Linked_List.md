---
order: 29
id: 206
title: 反转链表
stage: 二、线性数据结构
module: 08_Linked_Lists · 链表
difficulty: 简单
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/reverse-linked-list/
tags:
  - hot100
---

# 206. 反转链表

- **链接**：[力扣 206](https://leetcode.cn/problems/reverse-linked-list/)
- **难度**：简单
- **标签**：`链表` `双指针` `递归`

## 原题
给你单链表的头节点 `head` ，请你反转链表，并返回反转后的链表。

**示例 1：**
- 输入：`head = [1,2,3,4,5]`
- 输出：`[5,4,3,2,1]`

**示例 2：**
- 输入：`head = [1,2]`
- 输出：`[2,1]`

**示例 3：**
- 输入：`head = []`
- 输出：`[]`

**提示：**
- 链表中节点的数目范围是 `[0, 5000]`
- `-5000 <= Node.val <= 5000`
- **进阶**：链表可以选用迭代或递归方式完成反转。你能否用两种方法解决这道题？

## 题意提炼
原地反转一条单链表的全部 `next` 指针方向，并返回新的头节点（原尾节点），目标时间复杂度 $O(n)$、空间复杂度 $O(1)$。

## 思路
### 1. 暴力做法与瓶颈
把所有节点（或值）先存入数组，再倒序重新串成链表或回填值。虽然时间是 $O(n)$，但需要 $O(n)$ 额外空间，且在面试中通常要求**原地修改节点指针**。

### 2. 核心切入点：三指针迭代维护「已反转前缀」不变量
单链表只能单向访问，如果直接改掉 `curr.next`，就会丢失后继链表的入口。因此我们在每一步引入临时指针 `nxt` 提前保存后继，并维持如下循环不变量：
> **`prev` 始终指向已反转部分的头节点，`curr` 始终指向待反转部分的第一个节点。**

初始时 `prev = None`、`curr = head`，每轮循环执行标准的「**存后继 → 断旧连新 → 整体右移**」四步曲：
1. `nxt = curr.next`：暂存下一个待处理节点，防止断链；
2. `curr.next = prev`：将当前节点反指回已反转链表的头部；
3. `prev = curr`：已反转链表的头节点前移；
4. `curr = nxt`：待处理节点后移。

当 `curr` 到达 `None` 时，所有节点均已翻转完毕，`prev` 恰好是新链表的头节点。

### 3. 手动推演示例
以 `head = [1, 2, 3]` 为例：
1. 初始：`prev = None`，`curr = 1 -> 2 -> 3 -> None`
2. 第 1 轮：`nxt = 2`，`1.next = None` → 已反转 `1 -> None`；更新 `prev = 1, curr = 2`
3. 第 2 轮：`nxt = 3`，`2.next = 1` → 已反转 `2 -> 1 -> None`；更新 `prev = 2, curr = 3`
4. 第 3 轮：`nxt = None`，`3.next = 2` → 已反转 `3 -> 2 -> 1 -> None`；更新 `prev = 3, curr = None`
5. `curr is None`，循环结束，返回 `prev = 3`（即 `3 -> 2 -> 1`）✅

### 4. 对比另一种解法：递归法
把问题拆解为「假设 `head.next` 之后的子链表已经完全反转，返回了新头节点 `new_head`」：
- 此时原后继 `head.next` 变成了已反转子链表的**尾节点**；
- 只需令 `head.next.next = head` 把 `head` 接到尾部，再将 `head.next = None` 断开旧指向即可；
- 递归基为 `head is None or head.next is None`，直接返回 `head`。

递归写法精巧，但函数调用栈占用 $O(n)$ 空间（链表过长可能触发 Python 默认递归深度上限 `1000`）；**工程与面试首选 $O(1)$ 空间的迭代法**。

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
    def reverseList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        prev: Optional[ListNode] = None
        curr = head

        while curr is not None:
            nxt = curr.next   # 1. 保存后继节点
            curr.next = prev  # 2. 反转当前指针
            prev = curr       # 3. prev 前进
            curr = nxt        # 4. curr 前进

        return prev
```

- **时间复杂度**：$O(n)$，每个节点仅访问并改写一次指针。
- **空间复杂度**：$O(1)$，仅使用常数个指针变量（若采用递归法则为 $O(n)$ 栈空间）。

## 易错点 & 边界
- **空链表与单节点链表**：当 `head` 为 `None` 时不进入循环直接返回 `prev = None`；当只有一个节点时循环执行一次后 `head.next = None` 并返回该节点，无需额外特判。
- **指针更新顺序不能错乱**：必须先保存 `nxt = curr.next` 再改 `curr.next = prev`，否则后继链表直接丢失；Python 中虽然可用多重赋值 `curr.next, prev, curr = prev, curr, curr.next`，但显式写出 `nxt` 可读性更高且不易出错。
- **递归写法切记断开 `head.next = None`**：若只写 `head.next.next = head` 而漏掉 `head.next = None`，原头节点和第二个节点之间会形成长度为 2 的环，导致判题遍历死循环。

## 关联题
- [234. 回文链表](03_234_Palindrome_Linked_List.md)（结合快慢指针找中点与本题的反转链表，实现 $O(1)$ 空间判断回文）
- [25. K 个一组翻转链表](10_25_Reverse_Nodes_In_K_Group.md)（将整体反转升级为分段区间反转，并维护前后段拼接）
