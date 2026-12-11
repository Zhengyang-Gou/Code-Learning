---
order: 48
id: 347
title: 前 K 个高频元素
stage: 二、线性数据结构
module: 10_Heaps · 堆
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/top-k-frequent-elements/
tags:
  - hot100
---

# 347. 前 K 个高频元素

- **链接**：[力扣 347](https://leetcode.cn/problems/top-k-frequent-elements/)
- **难度**：中等
- **标签**：`堆` `哈希表` `桶排序`

## 原题
给你一个整数数组 `nums` 和一个整数 `k` ，请你返回其中出现频率前 `k` 高的元素。你可以按 **任意顺序** 返回答案。

**示例 1：**
- 输入：`nums = [1,1,1,2,2,3], k = 1`
- 输出：`[1]`

**示例 2：**
- 输入：`nums = [1], k = 1`
- 输出：`[1]`

**提示：**
- `1 <= nums.length <= 10^5`
- `k` 的取值范围是 `[1, 数组中不相同的元素的个数]`
- 题目数据保证答案唯一，换句话说，数组中前 `k` 个高频元素的集合是唯一的

**进阶：** 你所设计算法的时间复杂度 **必须** 优于 $O(n \log n)$ ，其中 `n` 是数组大小。

## 题意提炼
统计无序整数数组中各元素的出现频次，返回频次排名前 `k` 的不同元素（顺序不限），要求时间复杂度严格优于 $O(n \log n)$（小顶堆 $O(n \log k)$ 或桶排序 $O(n)$）。

## 思路
### 1. 暴力做法与瓶颈
先用哈希表统计每个元素的频次（$O(n)$），再将所有 `(元素, 频次)` 对按频次整体降序排序后取前 `k` 个。设不同元素个数为 `m`（最坏 `m = n`），整体排序需要 $O(n \log n)$，不满足进阶要求。

### 2. 核心切入点：哈希计数 + 大小为 `k` 的小顶堆
要求「频次前 `k` 大」，很多人第一反应是用大顶堆，但大顶堆需要把全部 `m` 个元素都压入堆中，建堆/调整仍可能达到 $O(n \log n)$。

正确的堆思路是**维护一个容量上限为 `k` 的小顶堆**：
- 堆中存放二元组 `(cnt, num)`，始终保持「目前为止见过的频次最高的 `k` 个元素」；
- **小顶堆的堆顶 `heap[0]` 就是这 `k` 个元素里频次最低的「晋级门槛」**。
- 遍历哈希表中的每个 `(num, cnt)`：
  1. 若 `len(heap) < k`：直接将 `(cnt, num)` 入堆；
  2. 若 `len(heap) == k` 且 `cnt > heap[0][0]`：说明当前元素比门槛更高频，调用 `heapq.heapreplace` 弹出旧门槛并压入 `(cnt, num)`；
  3. 否则直接忽略（它不可能进入前 `k` 名）。

遍历完所有不同元素后，堆中留下的 `k` 个元素即为答案。因为堆大小始终不超过 `k`，单次调整仅 $O(\log k)$，总时间降为 $O(n \log k)$。

### 3. 手动推演示例
以 `nums = [3, 1, 1, 1, 2, 2, 4, 4, 4, 4], k = 2` 为例：
1. 哈希计数得到：`{3: 1, 1: 3, 2: 2, 4: 4}`；
2. 处理 `(3, 1)`：堆大小 `0 < 2`，直接入堆 → `heap = [(1, 3)]`；
3. 处理 `(1, 3)`：堆大小 `1 < 2`，直接入堆 → `heap = [(1, 3), (3, 1)]`（门槛频次 `1`）；
4. 处理 `(2, 2)`：堆已满，`2 > 1`，替换堆顶 `(1, 3)` → `heap = [(2, 2), (3, 1)]`（门槛频次 `2`）；
5. 处理 `(4, 4)`：堆已满，`4 > 2`，替换堆顶 `(2, 2)` → `heap = [(3, 1), (4, 4)]`（门槛频次 `3`）；
6. 结束，提取堆中元素的第二维，返回 `[1, 4]` ✅

### 4. 时间优化：桶排序做到严格 $O(n)$
进一步观察频次的值域：**任何元素的出现次数都不会超过数组长度 `n`**，即 `1 <= cnt <= n`。
- 开一个长度为 `n + 1` 的二维桶数组 `buckets`，`buckets[cnt]` 收集所有出现次数恰好为 `cnt` 的元素；
- 建桶耗时 $O(n)$，随后从最高频次 `n` 倒序遍历到 `1`，依次把非空桶里的元素加入结果，凑满 `k` 个即提前返回。
- 对比：桶排序将时间从 $O(n \log k)$ 压到严格 $O(n)$；而小顶堆无需申请长度 `n + 1` 的稀疏桶数组，在值域或流式场景下更通用。

## 代码实现（Python）
### 方法一：哈希计数 + 大小为 `k` 的小顶堆
```python
from collections import Counter
import heapq


class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        counts = Counter(nums)
        heap: list[tuple[int, int]] = []

        for num, cnt in counts.items():
            if len(heap) < k:
                heapq.heappush(heap, (cnt, num))
            elif cnt > heap[0][0]:
                heapq.heapreplace(heap, (cnt, num))

        return [num for _, num in heap]
```

- **时间复杂度**：$O(n \log k)$，统计频次耗时 $O(n)$，最多对 `n` 个不同元素执行大小为 `k` 的堆操作。
- **空间复杂度**：$O(n)$，哈希表最坏存储 `n` 个不同元素，小顶堆占用 $O(k)$ 空间。

### 方法二：频次桶排序（严格 $O(n)$）
```python
from collections import Counter


class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        counts = Counter(nums)
        buckets: list[list[int]] = [[] for _ in range(len(nums) + 1)]
        for num, cnt in counts.items():
            buckets[cnt].append(num)

        res: list[int] = []
        for freq in range(len(nums), 0, -1):
            for num in buckets[freq]:
                res.append(num)
                if len(res) == k:
                    return res
        return res
```

- **时间复杂度**：$O(n)$，频次统计、入桶与倒序收集各遍历一次线性规模。
- **空间复杂度**：$O(n)$，用于存储频次哈希表和长度为 `n + 1` 的桶数组。

## 易错点 & 边界
- **堆中元组顺序必须是 `(cnt, num)` 而非 `(num, cnt)`**：Python 的 `heapq` 按元组字典序比较，只有把频次 `cnt` 放在第一维，小顶堆才会按频次淘汰最小元素。
- **桶数组长度必须是 `n + 1`**：当所有元素全相同时，最大频次等于 `n`，若桶数组只开到 `n` 会触发下标越界 `IndexError`。
- **切勿用 `[[]] * (n + 1)` 初始化桶数组**：这会让所有下标共享同一个列表对象的引用，往任意桶里 `append` 都会污染所有桶；必须用列表推导 `[[] for _ in range(n + 1)]`。

## 关联题
- [215. 数组中的第 K 个最大元素](01_215_Kth_Largest_Element_In_An_Array.md)（同属 Top-K 问题，大小 `k` 的小顶堆模板完全一致）
- [23. 合并 K 个升序链表](../08_Linked_Lists/13_23_Merge_K_Sorted_Lists.md)（同样维护容量为 `k` 的小顶堆，将每步最值筛选复杂度降为 $O(\log k)$）
