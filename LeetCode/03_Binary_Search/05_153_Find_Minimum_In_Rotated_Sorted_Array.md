---
order: 14
id: 153
title: 寻找旋转排序数组中的最小值
stage: 一、数组与基础算法
module: 03_Binary_Search · 二分查找
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/find-minimum-in-rotated-sorted-array/
tags:
  - hot100
---

# 153. 寻找旋转排序数组中的最小值

- **链接**：[力扣 153](https://leetcode.cn/problems/find-minimum-in-rotated-sorted-array/)
- **难度**：中等
- **标签**：`二分查找` `旋转数组`

## 原题
已知一个长度为 `n` 的数组，预先按照升序排列，经由 `1` 到 `n` 次 **旋转** 后，得到输入数组。例如，原数组 `nums = [0,1,2,4,5,6,7]` 在变化后可能得到：
- 若旋转 `4` 次，则可以得到 `[4,5,6,7,0,1,2]`
- 若旋转 `7` 次，则可以得到 `[0,1,2,4,5,6,7]`

注意，数组 `[a[0], a[1], a[2], ..., a[n-1]]` **旋转一次** 的结果为数组 `[a[n-1], a[0], a[1], a[2], ..., a[n-2]]` 。

给你一个元素值 **互不相同** 的数组 `nums` ，它原来是一个升序排列的数组，并按上述情形进行了多次旋转。请你找出并返回数组中的 **最小元素** 。

你必须设计一个时间复杂度为 $O(\log n)$ 的算法解决此问题。

**示例 1：**
- 输入：`nums = [3,4,5,1,2]`
- 输出：`1`

**示例 2：**
- 输入：`nums = [4,5,6,7,0,1,2]`
- 输出：`0`

**示例 3：**
- 输入：`nums = [11,13,15,17]`
- 输出：`11`

**提示：**
- `n == nums.length`
- `1 <= n <= 5000`
- `-5000 <= nums[i] <= 5000`
- `nums` 中的所有整数 **互不相同**
- `nums` 原来是一个升序排序的数组，并进行了 `1` 至 `n` 次旋转

## 题意提炼
在**无重复元素、经旋转（可能旋转 `n` 次等价于未旋转）的升序数组**中找出最小元素，要求时间复杂度 $O(\log n)$。

## 思路
### 1. 暴力做法与瓶颈
直接调用 `min(nums)` 遍历找最小值需要 $O(n)$ 时间，不满足 $O(\log n)$ 要求。

### 2. 核心切入点：以右端点 `nums[right]` 为参照物做二段性划分
旋转后的数组可以看成两段严格递增的折线（当旋转 `n` 次时退化为单段升序），**最小值位于右段的起点**。

观察当前搜索区间 `[left, right]` 的**右端点 `nums[right]`**，整个区间内的元素天然具有清晰的二段性：
- **左半段（最小值严格左侧）**：所有元素都 **严格大于** `nums[right]`；
- **右半段（最小值及其右侧）**：所有元素都 **小于等于** `nums[right]`。

因此我们用 `while left < right`（目标是将候选区间不断收缩到只剩 1 个元素）：
- 取 `mid = left + (right - left) // 2`（由于 `left < right`，向下取整保证 `mid < right`，且因元素互不相同，`nums[mid] != nums[right]`）：
  - 若 `nums[mid] > nums[right]`：`mid` 一定位于左半较大段，最小值必在 `mid` 的严格右侧 → **`left = mid + 1`**；
  - 若 `nums[mid] < nums[right]`：`mid` 一定位于右半较小段（或整个区间已经单调递增），最小值在 `mid` 左侧**或就是 `mid` 本身** → **`right = mid`**（注意不能减 1，否则会丢掉 `mid` 就是最小值的情况！）。
- 循环结束时 `left == right`，区间只剩唯一元素 `nums[left]`，即为全局最小值。

> **为什么一定要和 `nums[right]` 比，而不能直接和 `nums[left]` 比？**
> 假设当前区间已经完全有序（例如 `[1, 2, 3]` 或未旋转的 `[11, 13, 15, 17]`）：
> - 和 `nums[left]` 比：`nums[mid] > nums[left]` 在「完全有序（该往左找）」和「`mid` 在左半大段（该往右找）」两种情况下都成立，**无法区分方向**！
> - 和 `nums[right]` 比：当区间完全有序时 `nums[mid] < nums[right]` 成立，自然执行 `right = mid` 向左收缩到最小值 `nums[0]`，**一套逻辑通吃旋转与未旋转**！

### 3. 手动推演示例
以 `nums = [4, 5, 6, 7, 0, 1, 2]` 为例：
1. `left = 0, right = 6` → `mid = 3`：`nums[3](7) > nums[6](2)` → `left = 4`
2. `left = 4, right = 6` → `mid = 5`：`nums[5](1) < nums[6](2)` → `right = 5`
3. `left = 4, right = 5` → `mid = 4`：`nums[4](0) < nums[5](1)` → `right = 4`
4. `left == right == 4`，退出循环，返回 `nums[4] = 0` ✅

再看未旋转数组 `nums = [11, 13, 15, 17]`：
1. `left = 0, right = 3` → `mid = 1`：`13 < 17` → `right = 1`
2. `left = 0, right = 1` → `mid = 0`：`11 < 13` → `right = 0`
3. `left == right == 0`，返回 `nums[0] = 11` ✅

### 4. 为什么不会死循环？
当 `left < right` 时，向下取整 `mid = left + (right - left) // 2` 严格满足 `left <= mid < right`：
- 分支 1：`left = mid + 1`，`left` 至少增加 1，区间严格缩小；
- 分支 2：`right = mid`，因 `mid < right`，`right` 至少减少 1，区间同样严格缩小。
因此必然在 $O(\log n)$ 步内收敛到 `left == right`。

## 代码实现（Python）
```python
class Solution:
    def findMin(self, nums: list[int]) -> int:
        left, right = 0, len(nums) - 1

        while left < right:
            mid = left + (right - left) // 2
            if nums[mid] > nums[right]:
                left = mid + 1
            else:
                right = mid

        return nums[left]
```

- **时间复杂度**：$O(\log n)$，每次循环将候选区间减半。
- **空间复杂度**：$O(1)$，仅使用常数级指针变量。

## 易错点 & 边界
- **千万别把 `right = mid` 写成 `right = mid - 1`**：当 `nums[mid] < nums[right]` 时，`nums[mid]` 本身就可能是最小值（例如 `[3, 1, 2]` 中 `mid = 1`），减 1 会直接跳过答案。
- **循环条件是 `left < right` 而不是 `left <= right`**：若写成 `left <= right`，当 `left == right` 时会走进 `else: right = mid`，触发死循环。
- **拓展思考**：若题目允许出现重复元素（力扣 154 题），当 `nums[mid] == nums[right]` 时无法判断最小值在哪一侧，只需额外加分支 `right -= 1` 温和收缩右边界（最坏退化为 $O(n)$）。

## 关联题
- [33. 搜索旋转排序数组](04_33_Search_In_Rotated_Sorted_Array.md)（在旋转数组中查找给定目标值）
- [35. 搜索插入位置](01_35_Search_Insert_Position.md)（理解二段性划分与红蓝染色的基础）
