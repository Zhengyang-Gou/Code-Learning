---
order: 47
id: 215
title: 数组中的第 K 个最大元素
stage: 二、线性数据结构
module: 10_Heaps · 堆
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/kth-largest-element-in-an-array/
tags:
  - hot100
---

# 215. 数组中的第 K 个最大元素

- **链接**：[力扣 215](https://leetcode.cn/problems/kth-largest-element-in-an-array/)
- **难度**：中等
- **标签**：`堆` `快速选择` `分治`

## 原题
给定整数数组 `nums` 和整数 `k`，请返回数组中第 `k` 个最大的元素。

请注意，你需要找的是数组排序后的第 `k` 个最大的元素，而不是第 `k` 个不同的元素。

你必须设计并实现时间复杂度为 $O(n)$ 的算法解决此问题。

**示例 1：**
- 输入：`[3,2,1,5,6,4], k = 2`
- 输出：`5`

**示例 2：**
- 输入：`[3,2,3,1,2,4,5,5,6], k = 4`
- 输出：`4`

**提示：**
- `1 <= k <= nums.length <= 10^5`
- `-10^4 <= nums[i] <= 10^4`

## 题意提炼
在无序整数数组（允许重复值）中求降序第 `k` 个元素（等价于升序下标 `target = n - k` 处的元素），要求时间复杂度 $O(n)$；同时本题也是堆专题「维护大小为 `k` 的小顶堆求 Top-K」的经典母题。

## 思路
### 1. 暴力做法与瓶颈
直接对整个数组排序后返回 `nums[-k]`，时间复杂度 $O(n \log n)$；但我们只需确定**第 `k` 大那一个位置的值**，没必要让其余元素全部有序。

### 2. 核心切入点：随机化三路快速选择（Quickselect）
借鉴快速排序的划分思想：随机选一个基准值 `pivot`，通过荷兰国旗三路划分将 `[left, right]` 分为三段：`[left, lt - 1]`（`< pivot`）、`[lt, gt]`（`== pivot`）、`[gt + 1, right]`（`> pivot`）。

划分后所有等于 `pivot` 的元素都已落到最终升序位置 `[lt, gt]`，将目标升序下标 `target = n - k` 与之比较：
1. `target < lt`：答案必在左侧，令 `right = lt - 1`；
2. `target > gt`：答案必在右侧，令 `left = gt + 1`；
3. `lt <= target <= gt`：命中目标，直接返回 `pivot`！

每次只进入包含 `target` 的一侧，结合随机选 `pivot`，各轮处理规模按等比级数缩减：$n + \frac{n}{2} + \frac{n}{4} + \cdots < 2n$，期望时间为 $O(n)$。三路划分还能一次性跳过所有等于 `pivot` 的重复元素，避免在全重复数组上退化到 $O(n^2)$。

### 3. 手动推演示例
以 `nums = [3, 2, 1, 5, 6, 4], k = 2`（`n = 6`，目标升序下标 `target = 6 - 2 = 4`）为例：
1. 初始区间 `[0, 5]`，随机选 `pivot = 3`：
   - 三路划分后数组为 `[2, 1, 3, 5, 6, 4]`，`lt = 2, gt = 2`；
   - `target(4) > gt(2)` → 只保留右半区间 `[3, 5]`（即 `[5, 6, 4]`）。
2. 当前区间 `[3, 5]`，随机选 `pivot = 5`：
   - 三路划分后右半变为 `[4, 5, 6]`，`lt = 4, gt = 4`；
   - `lt(4) <= target(4) <= gt(4)` → 命中，直接返回 **`5`** ✅

### 4. 堆解法对比：大小为 `k` 的小顶堆（$O(n \log k)$）
如果数据来自**海量数据流**（无法一次性装入内存，或不能修改原数组），快速选择不再适用，此时应使用**容量为 `k` 的小顶堆**：
- 维护当前见过的最大的 `k` 个数，堆顶就是这 `k` 个数中的最小值（即「第 `k` 大的门槛」）；
- 遍历每个数 `x`：若堆未满直接入堆；若堆已满且 `x > heap[0]`，用 `heapq.heapreplace` 替换堆顶；
- 遍历结束后，`heap[0]` 即为第 `k` 大元素。时间 $O(n \log k)$，额外空间 $O(k)$，当 $k \ll n$ 时非常高效。

## 代码实现（Python）
### 方法一：随机化三路快速选择（满足 $O(n)$ 要求）
```python
import random


class Solution:
    def findKthLargest(self, nums: list[int], k: int) -> int:
        target = len(nums) - k
        left, right = 0, len(nums) - 1

        while left <= right:
            pivot = nums[random.randint(left, right)]
            # 三路划分：[left, lt-1] < pivot，[lt, gt] == pivot，[gt+1, right] > pivot
            lt, i, gt = left, left, right
            while i <= gt:
                if nums[i] < pivot:
                    nums[lt], nums[i] = nums[i], nums[lt]
                    lt += 1
                    i += 1
                elif nums[i] > pivot:
                    nums[i], nums[gt] = nums[gt], nums[i]
                    gt -= 1
                else:
                    i += 1

            if target < lt:
                right = lt - 1
            elif target > gt:
                left = gt + 1
            else:
                return pivot

        return -1
```

- **时间复杂度**：期望 $O(n)$，最坏 $O(n^2)$（随机选轴 + 三路划分在工程与评测数据下几乎不可能触发最坏情况）。
- **空间复杂度**：$O(1)$，采用迭代写法在原数组上原地划分，无递归栈开销。

### 方法二：大小为 `k` 的小顶堆（堆专题通用模板）
```python
import heapq


class Solution:
    def findKthLargest(self, nums: list[int], k: int) -> int:
        heap: list[int] = []
        for x in nums:
            if len(heap) < k:
                heapq.heappush(heap, x)
            elif x > heap[0]:
                heapq.heapreplace(heap, x)
        return heap[0]
```

- **时间复杂度**：$O(n \log k)$，每个元素最多触发一次大小为 `k` 的堆调整。
- **空间复杂度**：$O(k)$，堆中始终只保留 `k` 个元素。

## 易错点 & 边界
- **普通二路快选遇全重复数组会超时**：若测试样例包含大量相同元素（如 `10^5` 个 `1`），常规单边 `<= pivot` 的二路划分会导致区间每次只缩小 1，退化为 $O(n^2)$；必须使用**随机选 `pivot` + 三路划分**（或双指针均分相等元素）。
- **三路划分中 `nums[i] > pivot` 时不要递增 `i`**：从 `gt` 位置换过来的元素尚未检查，若立刻 `i += 1` 会漏判该元素；只有 `< pivot` 或 `== pivot` 时才推进 `i`。
- **第 `k` 大与升序下标的换算**：第 `1` 大对应下标 `n - 1`，第 `k` 大对应升序下标 `n - k`（不是 `k - 1`，也不是 `n - k - 1`）。

## 关联题
- [347. 前 K 个高频元素](02_347_Top_K_Frequent_Elements.md)（同属 Top-K 问题，可直接复用大小为 `k` 的小顶堆或快速选择模板）
- [75. 颜色分类](../17_Tricks/03_75_Sort_Colors.md)（荷兰国旗三路划分的原题，正是本题抗大量重复元素的核心原语）
