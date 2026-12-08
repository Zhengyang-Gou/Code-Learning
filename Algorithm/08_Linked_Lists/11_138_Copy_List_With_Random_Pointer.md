---
order: 38
id: 138
title: 随机链表的复制
stage: 二、线性数据结构
module: 08_Linked_Lists · 链表
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/copy-list-with-random-pointer/
tags:
  - hot100
---

# 138. 随机链表的复制

- **链接**：[力扣 138](https://leetcode.cn/problems/copy-list-with-random-pointer/)
- **难度**：中等
- **标签**：`链表` `哈希表` `原地拆分`

## 原题
给你一个长度为 `n` 的链表，每个节点包含一个额外增加的随机指针 `random` ，该指针可以指向链表中的任何节点或空节点。

构造这个链表的 **深拷贝**。深拷贝应该正好由 `n` 个 **全新** 节点组成，其中每个新节点的值都设为其对应的原节点的值。新节点的 `next` 指针和 `random` 指针也都应指向复制链表中的新节点，并使原链表和复制链表中的这些指针能够表示相同的链表状态。**复制链表中的指针都不应指向原链表中的节点** 。

例如，如果原链表中有 `X` 和 `Y` 两个节点，其中 `X.random --> Y` 。那么在复制链表中对应的两个节点 `x` 和 `y` ，同样有 `x.random --> y` 。

返回复制链表的头节点。

用一个由 `n` 个节点组成的链表来表示输入/输出中的链表。每个节点用一个 `[val, random_index]` 表示：
- `val`：一个表示 `Node.val` 的整数。
- `random_index`：随机指针指向的节点索引（范围从 `0` 到 `n-1`）；如果不指向任何节点，则为 `null` 。

你的代码 **只** 接受原链表的头节点 `head` 作为传入参数。

**示例 1：**
- 输入：`head = [[7,null],[13,0],[11,4],[10,2],[1,0]]`
- 输出：`[[7,null],[13,0],[11,4],[10,2],[1,0]]`

**示例 2：**
- 输入：`head = [[1,1],[2,1]]`
- 输出：`[[1,1],[2,1]]`

**示例 3：**
- 输入：`head = [[3,null],[3,0],[3,null]]`
- 输出：`[[3,null],[3,0],[3,null]]`

**提示：**
- `0 <= n <= 1000`
- `-10^4 <= Node.val <= 10^4`
- `Node.random` 为 `null` 或指向链表中的节点。

## 题意提炼
对带有任意跳跃指针 `random` 的单链表执行**深拷贝**，要求新链表中所有 `next` 与 `random` 都精准指向新创建的对应节点，且**不得破坏原链表结构**；目标时间 $O(n)$，空间可进一步优化至 $O(1)$。

## 思路
### 1. 暴力做法与瓶颈
复制普通单链表只需一路顺着 `next` 边走边建新节点；但这里 `random` 可能指向**尚未创建**的后续节点、自身或前面的节点。如果每遇到一个 `random` 就从头遍历原链表数出它的位置下标，再到新链表数出对应节点，单次查找 $O(n)$，整体退化为 $O(n^2)$。

### 2. 核心切入点：用「位置相邻」替代「哈希映射」（三步原地交错拆分）
为什么深拷贝需要辅助信息？因为我们需要回答一个问题：**给定任意原节点 `p`，它对应的克隆节点 `p'` 在哪里？**

- **直觉方案（哈希表）**：建立 `old_to_new[p] = p'`，两趟遍历即可做到时间 $O(n)$、空间 $O(n)$。
- **进阶方案（原地交错，额外空间 $O(1)$）**：不用外部字典，直接把每个克隆节点 `p'` 插在原节点 `p` 的正后方！于是链表形态变成 `A -> A' -> B -> B' -> C -> C'`，此时**任意原节点 `curr` 的克隆节点就固定在 `curr.next`**！

整个过程分三步，条理清晰：
1. **交错插入克隆节点**：遍历原链表，在每个 `curr` 后面新建并插入 `copy = Node(curr.val, curr.next)`。
2. **拷贝 `random` 指针**：再次遍历原节点（每次跳两步 `curr = curr.next.next`）。如果 `curr.random` 非空，因为 `curr.random` 后面紧跟着它的克隆节点，直接令 `curr.next.random = curr.random.next`！
3. **拆分两条链表并还原原链表**：把奇数位重新串回原链表，偶数位串成新链表，返回新链表头节点 `head.next`。

### 3. 手动推演示例
以 3 个节点 `A(7, random->None) -> B(13, random->A) -> C(11, random->B)` 为例：
1. **第 1 步（交错克隆）**：
   - `A -> A' -> B -> B' -> C -> C' -> None`
2. **第 2 步（设置 `random`）**：
   - `curr = A`：`A.random` 为 `None` → `A'.random` 保持 `None`
   - `curr = B`：`B.random` 是 `A` → `B'.random = A.next = A'`
   - `curr = C`：`C.random` 是 `B` → `C'.random = B.next = B'`
3. **第 3 步（拆分还原）**：
   - 记录 `new_head = A'`
   - `curr = A`：`A.next = B`，`A'.next = B'`
   - `curr = B`：`B.next = C`，`B'.next = C'`
   - `curr = C`：`C.next = None`，`C'.next = None`
4. 原链表完整还原为 `A -> B -> C`，新链表为 `A' -> B' -> C'` 且所有 `random` 均指向新节点 ✅。

### 4. 空间 / 时间优化与两种解法对比
| 方法 | 时间复杂度 | 额外空间复杂度 | 特点 |
| :--- | :---: | :---: | :--- |
| 哈希表两趟映射 | $O(n)$ | $O(n)$ | 不修改原链表（多线程/只读场景安全），代码极易写对 |
| 原地交错拆分（下文实现） | $O(n)$ | $O(1)$ | 不依赖哈希表，省去 $O(n)$ 空间，面试常见进阶追问 |

> 若面试官限制「不可临时修改原链表」，则改用哈希表法：`old_to_new = {None: None}`，第一遍建节点，第二遍统一连 `next` 和 `random`。

## 代码实现（Python）
```python
from __future__ import annotations
from typing import Optional

# class Node:
#     def __init__(
#         self,
#         x: int,
#         next: Optional[Node] = None,
#         random: Optional[Node] = None,
#     ):
#         self.val = int(x)
#         self.next = next
#         self.random = random


class Solution:
    def copyRandomList(self, head: Optional[Node]) -> Optional[Node]:
        if not head:
            return None

        # 1. 在每个原节点后面插入对应的克隆节点：A -> A' -> B -> B'
        curr = head
        while curr:
            copy = Node(curr.val, curr.next)
            curr.next = copy
            curr = copy.next

        # 2. 利用「原节点的下一跳即克隆节点」填充 random 指针
        curr = head
        while curr:
            if curr.random:
                curr.next.random = curr.random.next
            curr = curr.next.next

        # 3. 将交错链表拆分为原链表与深拷贝链表（必须还原原链表）
        new_head = head.next
        curr = head
        while curr:
            copy = curr.next
            curr.next = copy.next
            copy.next = copy.next.next if copy.next else None
            curr = curr.next

        return new_head
```

- **时间复杂度**：$O(n)$，三趟线性遍历，每个节点被访问常数次。
- **空间复杂度**：$O(1)$，除去返回值本身占用的新链表节点外，仅使用常数级指针变量。

## 易错点 & 边界
- **忘记还原原链表导致判题报错**：力扣评测机会在返回后校验原链表是否被改动，拆分阶段必须把原节点的 `next` 全部还原（`curr.next = copy.next`），不能只抽出新链表不管原链表。
- **把第 2 步和第 3 步合并导致 `random` 找错节点**：如果边改 `random` 边拆链表，前面已经拆开的原节点 `p.next` 不再指向 `p'`，后续节点一旦有 `random` 指回前面的 `p`，`p.next` 就变成了错误的原节点！因此**必须先完整设置完所有 `random`，再统一拆分**。
- **空链表与 `random` 为空 / 指向自身**：开头需特判 `if not head: return None`；第 2 步访问 `curr.random.next` 前必须判空 `if curr.random:`；当 `curr.random is curr`（自环）时，`curr.random.next` 恰好就是 `curr.next`（克隆节点自身），无需额外处理。

## 关联题
- [146. LRU 缓存](14_146_LRU_Cache.md)（同样体现「哈希表映射链表节点」与「直接维护节点引用」的结合）
- [206. 反转链表](02_206_Reverse_Linked_List.md)（原地操作单链表指针不丢链的基础训练）
