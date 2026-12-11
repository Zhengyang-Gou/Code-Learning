---
order: 32
id: 142
title: 环形链表 II
stage: 二、线性数据结构
module: 08_Linked_Lists · 链表
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/linked-list-cycle-ii/
tags:
  - hot100
---

# 142. 环形链表 II

- **链接**：[力扣 142](https://leetcode.cn/problems/linked-list-cycle-ii/)
- **难度**：中等
- **标签**：`链表` `双指针` `快慢指针` `数学推导`

## 原题
给定一个链表的头节点 `head` ，返回链表开始入环的第一个节点。如果链表无环，则返回 `null` 。

如果链表中有某个节点，可以通过连续跟踪 `next` 指针再次到达，则链表中存在环。为了表示给定链表中的环，评测系统内部使用整数 `pos` 来表示链表尾连接到链表中的位置（**索引从 0 开始**）。如果 `pos` 是 `-1` ，则在该链表中没有环。**注意：`pos` 不作为参数进行传递**，仅仅是为了标识链表的实际情况。

**不允许修改** 链表。

**示例 1：**
- 输入：`head = [3,2,0,-4], pos = 1`
- 输出：返回索引为 `1` 的链表节点（链表中有一个环，其尾部连接到第二个节点）

**示例 2：**
- 输入：`head = [1,2], pos = 0`
- 输出：返回索引为 `0` 的链表节点（链表中有一个环，其尾部连接到第一个节点）

**示例 3：**
- 输入：`head = [1], pos = -1`
- 输出：`null`（链表中没有环）

**提示：**
- 链表中节点的数目范围在范围 `[0, 10^4]` 内
- `-10^5 <= Node.val <= 10^5`
- `pos` 的值为 `-1` 或者链表中的一个有效索引
- **进阶**：你是否可以使用 $O(1)$ 空间解决此题？

## 题意提炼
在不修改原链表的前提下，检测链表是否有环，若有环则返回**入环的第一个节点**（否则返回 `None`），目标时间 $O(n)$、额外空间 $O(1)$。

## 思路
### 1. 暴力 / 常规做法与瓶颈
维护一个哈希集合 `visited` 顺序遍历链表，第一个重复出现的节点就是入环点；若走到 `None` 则无环。思路直观、时间 $O(n)$，但需要 $O(n)$ 额外空间，不满足 $O(1)$ 空间进阶要求。

### 2. 核心切入点：Floyd 快慢指针 + 相遇距离恒等式推导
先沿用 [141. 环形链表](04_141_Linked_List_Cycle.md) 的快慢指针（均从 `head` 出发，`slow` 每次 1 步，`fast` 每次 2 步），找到它们在环内的首次相遇点。设：
- 链表头 `head` 到入环点的距离为 $a$；
- 入环点沿环走到相遇点的距离为 $b$；
- 相遇点继续沿环走回入环点的剩余弧长为 $c$，因此环的总周长 $L = b + c$。

当 `slow` 与 `fast` 首次相遇时：
- `slow` 在环内走的距离一定小于 $L$（因为入环时两者间距 $< L$，每步缩短 1），总路程为 $a + b$；
- `fast` 已经在环内多绕了 $k$ 圈（$k \ge 1$），总路程为 $a + b + kL$；
- 又因为 `fast` 的速度始终是 `slow` 的 2 倍，所以：

$$2(a + b) = a + b + kL \implies a + b = kL = k(b + c)$$

移项整理，把 $k$ 拆成 $(k - 1) + 1$：

$$a = (k - 1)L + c$$

这个等式揭示了惊人的几何规律：
> **从 `head` 出发走 $a$ 步到入环点，恰好等于从相遇点出发先走 $c$ 步到入环点、再绕环多转 $k - 1$ 圈回到入环点！**

因此只需执行**第二阶段同步推进**：放一个新指针 `ptr` 在 `head`，让 `ptr` 和停在相遇点的 `slow` 每次各走 **1 步**，它们必然在走了 $a$ 步之后**恰好在入环点首次相遇**！

### 3. 手动推演示例
以 `head = [3, 2, 0, -4]`、`pos = 1`（入环点为 `2`，此时 $a = 1, L = 3$）为例：
1. **第一阶段（找相遇点）**：
   - 初始：`slow = 3, fast = 3`
   - 第 1 步：`slow = 2, fast = 0`
   - 第 2 步：`slow = 0, fast = 2`
   - 第 3 步：`slow = -4, fast = -4` → 相遇！（此时 $b = 2, c = 1, k = 1$，满足 $a(1) = 0 \times 3 + c(1)$）
2. **第二阶段（定位入环点）**：
   - 初始化 `ptr = head = 3`，`slow = -4`
   - 第 1 步：`ptr = 2`，`slow = 2` → `ptr is slow` 成立，返回节点 `2` ✅

### 4. 空间优化与长尾小环情形验证
即便链表非环部分极长而环极短（$a \gg L$，此时 `fast` 在相遇前已绕环多圈即 $k > 1$），推导式 $a = (k - 1)L + c$ 依然无条件成立：第二阶段中 `slow` 会在环里转满 $k - 1$ 圈并补上 $c$ 步，正好在 `ptr` 抵达环口的那一瞬间与 `ptr` 会师。整个算法仅需 3 个指针，空间复杂度严格 $O(1)$。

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
    def detectCycle(self, head: Optional[ListNode]) -> Optional[ListNode]:
        slow = fast = head

        # 第一阶段：快慢指针判环并找相遇点
        while fast is not None and fast.next is not None:
            slow = slow.next
            fast = fast.next.next
            if slow is fast:
                # 第二阶段：ptr 从 head 出发，与 slow 同速前进，相遇处即入环点
                ptr = head
                while ptr is not slow:
                    ptr = ptr.next
                    slow = slow.next
                return ptr

        return None
```

- **时间复杂度**：$O(n)$。第一阶段 `slow` 走过步数 $< a + L \le n$，第二阶段 `ptr` 走过 $a < n$ 步，总步数线性受控于节点数 $n$。
- **空间复杂度**：$O(1)$，仅使用 `slow`、`fast`、`ptr` 三个指针。

## 易错点 & 边界
- **起点必须严格一致（`slow = fast = head`）**：有些人在 141 题里习惯把 `fast` 初始化为 `head.next`，但在本题绝不能这样做！一旦起点错位 1 步，速度关系 $2S_{\text{slow}} = S_{\text{fast}}$ 不再成立，第二阶段就会差 1 步而死循环。
- **头节点本身就是入环点（$a = 0$，如示例 2）**：第一阶段两指针会在 `head` 相遇，进入第二阶段后 `ptr = head` 立刻满足 `ptr is slow`，不进入内层循环直接返回 `head`，逻辑完全自洽。
- **无环、空链表或单节点无自环**：外层 `while` 条件自动拦截并在结束后返回 `None`，不会出现空指针解引用。

## 关联题
- [141. 环形链表](04_141_Linked_List_Cycle.md)（本题的前置问题，仅需完成第一阶段判环）
- [287. 寻找重复数](../17_Tricks/05_287_Find_The_Duplicate_Number.md)（将长度为 $n+1$、值域 $[1, n]$ 的数组转化为有环链表后，重复数字严格对应环的入口节点）
