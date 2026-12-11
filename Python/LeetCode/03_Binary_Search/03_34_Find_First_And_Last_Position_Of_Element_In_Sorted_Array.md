---
order: 12
id: 34
title: 在排序数组中查找元素的第一个和最后一个位置
stage: 一、数组与基础算法
module: 03_Binary_Search · 二分查找
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/find-first-and-last-position-of-element-in-sorted-array/
tags:
  - hot100
---

# 34. 在排序数组中查找元素的第一个和最后一个位置

- **链接**：[力扣 34](https://leetcode.cn/problems/find-first-and-last-position-of-element-in-sorted-array/)
- **难度**：中等
- **标签**：`二分查找` `上下界查找`

## 原题
给你一个按照非递减顺序排列的整数数组 `nums`，和一个目标值 `target`。请你找出给定目标值在数组中的开始位置和结束位置。

如果数组中不存在目标值 `target`，返回 `[-1, -1]`。

你必须设计并实现时间复杂度为 $O(\log n)$ 的算法解决此问题。

**示例 1：**
- 输入：`nums = [5,7,7,8,8,10], target = 8`
- 输出：`[3,4]`

**示例 2：**
- 输入：`nums = [5,7,7,8,8,10], target = 6`
- 输出：`[-1,-1]`

**示例 3：**
- 输入：`nums = [], target = 0`
- 输出：`[-1,-1]`

**提示：**
- `0 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`
- `nums` 是一个非递减数组
- `-10^9 <= target <= 10^9`

## 题意提炼
在**可能包含重复元素且可能为空**的非递减整数数组中，定位 `target` 出现的首尾下标（不存在则返回 `[-1, -1]`），要求严格 $O(\log n)$ 时间。

## 思路
### 1. 暴力 / 陷阱做法与瓶颈
- **线性扫描**：从头扫到尾记录首尾下标，时间 $O(n)$，不满足 $O(\log n)$ 要求。
- **二分命中后向左右扩散（常见陷阱）**：先用普通二分找到任意一个 `nums[mid] == target`，再分别用 `while` 向左、向右线性扩散。如果整个数组几乎全是 `target`（如 `[8, 8, ..., 8]`），扩散阶段会退化到 **$O(n)$**！

### 2. 核心切入点：统一归约为 `lower_bound`（求第一个 `>= x` 的下标）
这道题是检验二分边界功底的经典题。与其分别背「找左边界」和「找右边界」两套容易写错死循环的模板，不如**把所有整数边界查找都统一成同一个函数 `lower_bound(x)`**：
> `lower_bound(nums, x)` 返回有序数组中**第一个 `>= x` 的元素下标**（若全部 `< x`，返回 `len(nums)`）。

在**整数数组**中，四种常见二分问题都可以直接由 `lower_bound` 一行表达：
- 第一个 `>= x`：`lower_bound(x)`
- 第一个 `> x`：等价于第一个 `>= x + 1` → `lower_bound(x + 1)`
- 最后一个 `<= x`：等价于「第一个 `> x` 的前一个位置」→ `lower_bound(x + 1) - 1`
- 最后一个 `< x`：等价于「第一个 `>= x` 的前一个位置」→ `lower_bound(x) - 1`

回到本题：
1. **左边界**：`start = lower_bound(target)`。
   - 若 `start == len(nums)` 或 `nums[start] != target`，说明 `target` 根本不在数组中，直接返回 `[-1, -1]`；
2. **右边界**：既然 `target` 一定存在，那么 `target` 最后一次出现的位置恰好是「第一个 `>= target + 1` 的位置减 1」，即 `end = lower_bound(target + 1) - 1`！

### 3. 手动推演示例
以 `nums = [5, 7, 7, 8, 8, 10], target = 8` 为例：
1. 求 `start = lower_bound(8)`：
   - `[0, 5]`：`mid = 2` (`7 < 8`) → `left = 3`
   - `[3, 5]`：`mid = 4` (`8 >= 8`) → `right = 3`
   - `[3, 3]`：`mid = 3` (`8 >= 8`) → `right = 2`
   - 退出返回 `start = 3`，检查 `nums[3] == 8` 成立 ✓
2. 求 `lower_bound(9)`：
   - `[0, 5]`：`mid = 2` (`7 < 9`) → `left = 3`
   - `[3, 5]`：`mid = 4` (`8 < 9`) → `left = 5`
   - `[5, 5]`：`mid = 5` (`10 >= 9`) → `right = 4`
   - 退出返回 `5`，因此 `end = 5 - 1 = 4` ✓
3. 返回 `[3, 4]` ✅

### 4. 细节优化
- 如果在强类型语言（如 C++/Java）中担心 `target == INT_MAX` 时 `target + 1` 溢出，可以给 `lower_bound` 传比较条件（或单独写一个 `nums[mid] <= target` 的 `upper_bound`）。Python 整数无溢出问题，`lower_bound(target + 1) - 1` 安全又优雅。
- 查找右边界时也可以把左起点缩小为 `start`，但即使从 `0` 开始同为 $O(\log n)$，代码更复用简洁。

## 代码实现（Python）
```python
class Solution:
    def searchRange(self, nums: list[int], target: int) -> list[int]:
        def lower_bound(x: int) -> int:
            left, right = 0, len(nums) - 1
            while left <= right:
                mid = left + (right - left) // 2
                if nums[mid] < x:
                    left = mid + 1
                else:
                    right = mid - 1
            return left

        start = lower_bound(target)
        if start == len(nums) or nums[start] != target:
            return [-1, -1]

        end = lower_bound(target + 1) - 1
        return [start, end]
```

- **时间复杂度**：$O(\log n)$，执行两次二分查找。
- **空间复杂度**：$O(1)$，仅使用常数级指针变量。

## 易错点 & 边界
- **空数组 `nums = []`**：`start = lower_bound(target) = 0 == len(nums)`，必须先判 `start == len(nums)` 再访问 `nums[start]`，否则会触发 `IndexError`。
- **目标值不存在但落在值域内部**（如 `[5, 7, 8]` 找 `6`）：`start` 会指向 `7`（下标 `1`），此时 `start < len(nums)` 但 `nums[start] != target`，靠 `nums[start] != target` 正确拦截并返回 `[-1, -1]`。
- **`target` 只出现一次**：`lower_bound(target + 1)` 恰好等于 `start + 1`，于是 `end == start`，自然返回 `[start, start]`。

## 关联题
- [35. 搜索插入位置](01_35_Search_Insert_Position.md)（就是本题的 `lower_bound` 函数本身）
- [33. 搜索旋转排序数组](04_33_Search_In_Rotated_Sorted_Array.md)（在局部有序结构上拓展二分判断条件）
