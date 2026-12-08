---
order: 10
id: 35
title: 搜索插入位置
stage: 一、数组与基础算法
module: 03_Binary_Search · 二分查找
difficulty: 简单
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/search-insert-position/
tags:
  - hot100
---

# 35. 搜索插入位置

- **链接**：[力扣 35](https://leetcode.cn/problems/search-insert-position/)
- **难度**：简单
- **标签**：`二分查找` `下界查找`

## 原题
给定一个排序数组和一个目标值，在数组中找到目标值，并返回其索引。如果目标值不存在于数组中，返回它将会被按顺序插入的位置。

请必须使用时间复杂度为 $O(\log n)$ 的算法。

**示例 1：**
- 输入：`nums = [1,3,5,6], target = 5`
- 输出：`2`

**示例 2：**
- 输入：`nums = [1,3,5,6], target = 2`
- 输出：`1`

**示例 3：**
- 输入：`nums = [1,3,5,6], target = 7`
- 输出：`4`

**提示：**
- `1 <= nums.length <= 10^4`
- `-10^4 <= nums[i] <= 10^4`
- `nums` 为 **无重复元素** 的 **升序** 排列数组
- `-10^4 <= target <= 10^4`

## 题意提炼
在升序且无重复元素的数组中，找到**第一个大于等于 `target` 的元素下标**（若所有元素都小于 `target`，则返回数组长度 `n`）；严格要求时间复杂度 $O(\log n)$。

## 思路
### 1. 暴力做法与瓶颈
从左到右线性扫描，遇到第一个 `nums[i] >= target` 就返回 `i`，否则返回 `n`。时间复杂度为 $O(n)$，没有利用数组有序的性质，也不满足题目 $O(\log n)$ 的复杂度要求。

### 2. 核心切入点：闭区间下界二分（`lower_bound`）
不管是「命中 `target` 返回其下标」还是「未命中返回插入位置」，两者可以统一成同一个问题：**求第一个满足 `nums[i] >= target` 的位置**（即 C++ 中的 `lower_bound` / Python 中的 `bisect_left`）。

使用最容易保持循环不变量的**闭区间 `[left, right]`** 模板（初始 `left = 0, right = n - 1`）：
- **循环不变量**：
  - `left` 左侧的所有元素（`[0, left - 1]`）严格 `< target`；
  - `right` 右侧的所有元素（`[right + 1, n - 1]`）全部 `>= target`。
- 每次取中点 `mid = left + (right - left) // 2`：
  - 若 `nums[mid] < target`：说明 `[left, mid]` 全部 `< target`，可以安全丢弃，令 `left = mid + 1`；
  - 若 `nums[mid] >= target`：说明 `[mid, right]` 全部 `>= target`，`mid` 可能是答案，继续向左找更靠前的合法位置，令 `right = mid - 1`。
- 当循环 `left <= right` 结束时，必有 `left == right + 1`：此时 `left` 左边全 `< target`，`left` 及其右边全 `>= target`，所以 **`left` 精确等于第一个 `>= target` 的下标**（若所有元素都 `< target`，`left` 会自然停在 `n`）。

### 3. 手动推演示例
以 `nums = [1, 3, 5, 6], target = 2` 为例：
1. `left = 0, right = 3` → `mid = 1`，`nums[1] = 3 >= 2` → `right = 0`
2. `left = 0, right = 0` → `mid = 0`，`nums[0] = 1 < 2` → `left = 1`
3. `left = 1 > right = 0`，退出循环，返回 `left = 1` ✅

再看 `target = 7`（大于所有元素）：
1. `left = 0, right = 3` → `mid = 1`，`3 < 7` → `left = 2`
2. `left = 2, right = 3` → `mid = 2`，`5 < 7` → `left = 3`
3. `left = 3, right = 3` → `mid = 3`，`6 < 7` → `left = 4`
4. `left = 4 > right = 3`，退出循环，返回 `left = 4` ✅

### 4. 与标准库的对应
本题核心逻辑与 Python 标准库 `bisect.bisect_left(nums, target)` 完全等价；面试中需手写二分以展示对区间不变量的掌握。

## 代码实现（Python）
```python
class Solution:
    def searchInsert(self, nums: list[int], target: int) -> int:
        left, right = 0, len(nums) - 1

        while left <= right:
            mid = left + (right - left) // 2
            if nums[mid] < target:
                left = mid + 1
            else:
                right = mid - 1

        return left
```

- **时间复杂度**：$O(\log n)$，每次循环将搜索区间缩小一半。
- **空间复杂度**：$O(1)$，仅使用常数级指针变量。

## 易错点 & 边界
- **目标值在两端之外**：当 `target < nums[0]` 时，`right` 一路缩到 `-1`，最终返回 `left = 0`；当 `target > nums[-1]` 时，`left` 一路增到 `n`，最终返回 `left = n`，无需任何特判。
- **循环条件与区间写法要配套**：闭区间 `[left, right]` 对应 `while left <= right` 和 `left = mid + 1` / `right = mid - 1`；若混用 `left < right` 与 `right = mid - 1` 容易漏检最后一个元素。
- **为什么不提前 `if nums[mid] == target: return mid`？** 本题无重复元素，提前返回也可以；但保留统一的 `lower_bound` 写法能无缝复用到有重复元素的 [34. 在排序数组中查找元素的第一个和最后一个位置](03_34_Find_First_And_Last_Position_Of_Element_In_Sorted_Array.md)。

## 关联题
- [34. 在排序数组中查找元素的第一个和最后一个位置](03_34_Find_First_And_Last_Position_Of_Element_In_Sorted_Array.md)（直接复用本题的 `lower_bound` 模板）
- [74. 搜索二维矩阵](02_74_Search_A_2D_Matrix.md)（把二维有序矩阵映射成一维标准二分）
