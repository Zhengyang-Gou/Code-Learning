---
order: 40
id: 23
title: 合并 K 个升序链表
stage: 二、线性数据结构
module: 08_Linked_Lists · 链表
difficulty: 困难
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/merge-k-sorted-lists/
tags:
  - hot100
---

# 23. 合并 K 个升序链表

- **链接**：[力扣 23](https://leetcode.cn/problems/merge-k-sorted-lists/)
- **难度**：困难
- **标签**：`链表` `优先队列` `分治`

## 原题
给你一个链表数组，每个链表都已经按升序排列。

请你将所有链表合并到一个升序链表中，返回合并后的链表。

**示例 1：**
- 输入：`lists = [[1,4,5],[1,3,4],[2,6]]`
- 输出：`[1,1,2,3,4,4,5,6]`
- 解释：链表数组如下：`[1->4->5, 1->3->4, 2->6]`，将它们合并到一个有序链表中得到 `1->1->2->3->4->4->5->6`。

**示例 2：**
- 输入：`lists = []`
- 输出：`[]`

**示例 3：**
- 输入：`lists = [[]]`
- 输出：`[]`

**提示：**
- `k == lists.length`
- `0 <= k <= 10^4`
- `0 <= lists[i].length <= 500`
- `-10^4 <= lists[i][j] <= 10^4`
- `lists[i]` 按 **升序** 排列
- `lists[i].length` 的总和不超过 `10^4`

## 题意提炼
将 `k` 条各自升序的链表合并为一条全局升序链表（设所有链表总节点数为 $N$）；目标通过多路归并结构将时间复杂度优化至 $O(N \log k)$。

## 思路
### 1. 暴力做法与瓶颈
- **顺序逐一合并**：维护一条结果链表，依次与 `lists[0], lists[1], ..., lists[k-1]` 做两路合并。第 1 条链表的节点会被反复扫描 $k - 1$ 次，最坏时间复杂度高达 $O(k N)$，当 `k` 很大时严重超时。
- **全量收集排序**：把所有 $N$ 个节点值放进数组排序再重建链表，时间 $O(N \log N)$、空间 $O(N)$，既浪费了每条链表「内部已有序」的先验信息，也无法用于外部流式多路归并。

### 2. 核心切入点：最小堆（优先队列）动态维护 `k` 路当前最小表头
由于每条链表内部都已升序排列，因此在合并的任意时刻：
> **下一个应当接入结果链表的全局最小节点，必然位于当前 `k` 条非空链表的表头之中！**

如果每轮线性扫描这 `k` 个表头找最小值，每选 1 个节点耗时 $O(k)$，总耗时仍是 $O(k N)$。借助**大小不超过 `k` 的最小堆（优先队列）**维护这 `k` 个候选表头，就能把单次取最小值的代价压到 $O(\log k)$：
1. 初始化：遍历 `lists`，将所有非空链表的头节点压入最小堆；
2. 循环弹出堆顶最小节点 `node`，将其接到结果链表末尾 `tail.next = node` 并推进 `tail = node`；
3. 若 `node.next` 非空，把该链表的新表头 `node.next` 压回最小堆，维持堆中始终包含所有尚未耗尽链表的当前表头；
4. 当堆为空时，所有 $N$ 个节点已按升序合并完毕，返回 `dummy.next`。

> **Python 关键技巧**：`ListNode` 类本身未定义 `<` 比较运算。若直接把 `(node.val, node)` 入堆，当两条链表当前值相同时，Python 会尝试比较第二个元素 `node` 从而抛出 `TypeError`！因此在元组中间加入链表编号 `i` 作为决胜键：`(node.val, i, node)`。因为任意时刻每条链表**至多只有 1 个节点**在堆中，`i` 在堆内严格唯一，永远不会走到比较 `node` 的一步。

### 3. 手动推演示例
以 `lists = [[1, 4, 5], [1, 3, 4], [2, 6]]` 为例（链表编号 `0, 1, 2`）：
1. 初始入堆：`[(1, 0, node_1a), (1, 1, node_1b), (2, 2, node_2)]`，结果：`[]`。
2. 弹出 `(1, 0, node_1a)` → 接入结果 `[1]`；其 `next` 为 `4`，入堆 `(4, 0, node_4a)`。
   - 当前堆：`[(1, 1, node_1b), (2, 2, node_2), (4, 0, node_4a)]`。
3. 弹出 `(1, 1, node_1b)` → 接入结果 `[1, 1]`；其 `next` 为 `3`，入堆 `(3, 1, node_3)`。
   - 当前堆：`[(2, 2, node_2), (3, 1, node_3), (4, 0, node_4a)]`。
4. 弹出 `(2, 2, node_2)` → 接入结果 `[1, 1, 2]`；其 `next` 为 `6`，入堆 `(6, 2, node_6)`。
5. 依次弹出 `3`（推入 `4`）、`4`（推入 `5`）、`4`、`5`、`6`，直至堆空，得到 `[1, 1, 2, 3, 4, 4, 5, 6]` ✅。

### 4. 空间 / 时间优化：对比分治两两归并法
除了最小堆外，还可以采用**分治两两合并**（类似锦标赛淘汰）：
- 第 1 轮把 `(0, 1), (2, 3), ...` 两两合并，链表数减半为 $k/2$；共 $\lceil \log_2 k \rceil$ 轮，每轮所有节点合计被扫描一次（$O(N)$），总时间同样为 $O(N \log k)$。
- **对比**：最小堆法代码简短直观，且天然支持「动态流式多路归并」（外部排序核心算法），空间 $O(k)$；若采用**自底向上迭代分治**，则可将额外空间进一步压缩至 $O(1)$。

## 代码实现（Python）
```python
from __future__ import annotations
import heapq
from typing import Optional

# class ListNode:
#     def __init__(self, val: int = 0, next: Optional[ListNode] = None):
#         self.val = val
#         self.next = next


class Solution:
    def mergeKLists(self, lists: list[Optional[ListNode]]) -> Optional[ListNode]:
        heap: list[tuple[int, int, ListNode]] = []

        # 1. 将每条非空链表的头节点入堆，用链表下标 i 打破 val 相等时的比较平局
        for i, node in enumerate(lists):
            if node:
                heapq.heappush(heap, (node.val, i, node))

        dummy = ListNode(0)
        tail = dummy

        # 2. 每次弹出全局最小节点，并补充该链表的下一个节点
        while heap:
            _, i, node = heapq.heappop(heap)
            tail.next = node
            tail = tail.next
            if node.next:
                heapq.heappush(heap, (node.next.val, i, node.next))

        return dummy.next
```

- **时间复杂度**：$O(N \log k)$，其中 $N$ 为所有链表的节点总数，$k$ 为链表条数；堆大小始终不超过 $k$，每个节点恰好入堆、出堆各一次。
- **空间复杂度**：$O(k)$，优先队列中同时存储的节点数至多为非空链表的数量 $k$。

## 易错点 & 边界
- **Python `heapq` 直接存 `(node.val, node)` 触发 `TypeError`**：一旦两条链表出现相同节点值，`heapq` 会继续比较元组的第二项 `ListNode`，因为 `ListNode` 未实现 `__lt__` 会直接报错；务必加入唯一标识 `i`（或递增序号）组成三元组 `(node.val, i, node)`。
- **输入含空列表或空链表（`lists = []`、`lists = [[], []]`）**：初始化遍历时必须判断 `if node:`，过滤掉 `None` 元素，否则访问 `node.val` 会直接报 `AttributeError`。
- **误以为空间复杂度是 $O(N)$**：每次只将每条链表的**当前表头**放入堆中，而非一股脑把所有节点都塞进堆里——若把所有 $N$ 个节点全入堆，不仅空间退化为 $O(N)$，时间也会退化为 $O(N \log N)$。

## 关联题
- [21. 合并两个有序链表](06_21_Merge_Two_Sorted_Lists.md)（本题 `k = 2` 的基础版本，也是分治解法的合并子过程）
- [148. 排序链表](12_148_Sort_List.md)（同属链表归并分治体系，体现两路归并与多路归并的联系）
