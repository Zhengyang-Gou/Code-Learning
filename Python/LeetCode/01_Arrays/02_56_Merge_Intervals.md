---
order: 2
id: 56
title: 合并区间
stage: 一、数组与基础算法
module: 01_Arrays · 普通数组
difficulty: 中等
round1: true
round2: false
round3: false
url: https://leetcode.cn/problems/merge-intervals/
tags:
  - hot100
---

# 56. 合并区间

- **链接**：[力扣 56](https://leetcode.cn/problems/merge-intervals/)
- **难度**：中等
- **标签**：`普通数组` `排序` `区间`

## 原题
以数组 `intervals` 表示若干个区间的集合，其中单个区间为 `intervals[i] = [start_i, end_i]` 。请你合并所有重叠的区间，并返回一个不重叠的区间数组，该数组需恰好覆盖输入中的所有区间。

**示例 1：**
- 输入：`intervals = [[1,3],[2,6],[8,10],[15,18]]`
- 输出：`[[1,6],[8,10],[15,18]]`（区间 `[1,3]` 和 `[2,6]` 重叠，合并为 `[1,6]`）

**示例 2：**
- 输入：`intervals = [[1,4],[4,5]]`
- 输出：`[[1,5]]`（区间 `[1,4]` 和 `[4,5]` 端点相连，也视为重叠）

**提示：**
- `1 <= intervals.length <= 10^4`
- `intervals[i].length == 2`
- `0 <= start_i <= end_i <= 10^4`

## 题意提炼
给定一组闭区间（**输入无序**，且端点相接也算重叠），合并所有相交区间，返回互不重叠的区间集合；数据量 $10^4$，目标时间复杂度 $O(n \log n)$。

## 思路
### 1. 暴力做法与瓶颈
如果直接两两比较所有区间是否重叠、合并后再重新扫描，最坏情况下每次合并后都要重新检查其他区间，时间复杂度会退化到 $O(n^2)$，且链式合并（如 `[1,3]`、`[5,7]`、`[2,6]`）非常容易漏合并或写乱。瓶颈在于：**输入区间无序，可以合并的区间在数组里可能相距很远**。

### 2. 核心切入点：按左端点升序排序 + 线性贪心合并
先将所有区间按**左端点 `start` 从小到大排序**。排序后得到一个非常强的性质：**能够合并的区间在序列中必然是连续的**。

维护结果列表 `merged`，其中每个区间两两不重叠且按右端点递增。遍历排序后的每个新区间 `[left, right]`，只需与 `merged` 的**最后一个区间** `[prev_left, prev_right]` 比较即可：
- **不重叠**：如果 `merged` 为空，或 `left > prev_right`，说明新区间与前面所有区间都不相交（因为后面区间左端点更大，前面的区间右端点更小），直接把 `[left, right]` 加入 `merged`。
- **重叠**：如果 `left <= prev_right`，说明两者有交集（含端点相接），直接把 `merged[-1][1]` 更新为 `max(prev_right, right)`。

> 为什么只需比较 `merged[-1]`？因为已经按左端点升序排列，新区间 `left >= merged[-1][0]`，而 `merged` 中更早的区间右端点都严格小于 `merged[-1][0]`，所以新区间不可能跨越 `merged[-1]` 去和更早的区间相交。

### 3. 手动推演示例
以 `intervals = [[1,4], [2,3], [8,10], [3,6]]` 为例：
1. 按左端点排序：`[[1,4], [2,3], [3,6], [8,10]]`
2. 处理 `[1,4]`：`merged = [[1,4]]`
3. 处理 `[2,3]`：`2 <= 4` 重叠，右端点取 `max(4, 3) = 4` → `merged = [[1,4]]`（**被完全包含的情况**）
4. 处理 `[3,6]`：`3 <= 4` 重叠，右端点取 `max(4, 6) = 6` → `merged = [[1,6]]`
5. 处理 `[8,10]`：`8 > 6` 不重叠，直接追加 → `merged = [[1,6], [8,10]]`

### 4. 细节优化
排序键写 `key=lambda x: x[0]` 即可，无需排第二关键字（即使左端点相同，后续都会比较 `max(prev_right, right)`，顺序不影响合并结果）。

## 代码实现（Python）
```python
class Solution:
    def merge(self, intervals: list[list[int]]) -> list[list[int]]:
        intervals.sort(key=lambda x: x[0])
        merged: list[list[int]] = []

        for left, right in intervals:
            if not merged or left > merged[-1][1]:
                merged.append([left, right])
            else:
                merged[-1][1] = max(merged[-1][1], right)

        return merged
```

- **时间复杂度**：$O(n \log n)$，瓶颈在排序，后续线性扫描为 $O(n)$。
- **空间复杂度**：$O(\log n)$（不计返回值，Python Timsort 最坏为 $O(n)$）。

## 易错点 & 边界
- **嵌套包含区间**（如 `[1,4]` 与 `[2,3]`）：更新右端点时必须用 `max(merged[-1][1], right)`，不能直接赋值为 `right`。
- **端点相接**（如 `[1,4]` 与 `[4,5]`）：题目规定算重叠，所以不重叠判断是严格大于 `left > merged[-1][1]`。
- **避免引用别名**：追加时用 `[left, right]` 创建新列表，避免直接 `merged.append(interval)` 修改到调用方传入的原列表元素。

## 关联题
- [763. 划分字母区间](../14_Greedy/04_763_Partition_Labels.md)（本质上是先求每个字母的首尾区间，再做区间合并）
