---
order: 13
id: 33
title: 搜索旋转排序数组
stage: 一、数组与基础算法
module: 03_Binary_Search · 二分查找
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/search-in-rotated-sorted-array/
tags:
  - hot100
---

# 33. 搜索旋转排序数组

- **链接**：[力扣 33](https://leetcode.cn/problems/search-in-rotated-sorted-array/)
- **难度**：中等
- **标签**：`二分查找` `旋转数组`

## 原题
整数数组 `nums` 按升序排列，数组中的值 **互不相同** 。

在传递给函数之前，`nums` 在预先未知的某个下标 `k`（`0 <= k < nums.length`）上进行了 **旋转**，使数组变为 `[nums[k], nums[k+1], ..., nums[n-1], nums[0], nums[1], ..., nums[k-1]]`（下标 **从 0 开始** 计数）。例如， `[0,1,2,4,5,6,7]` 在下标 `3` 处经旋转后可能变为 `[4,5,6,7,0,1,2]` 。

给你 **旋转后** 的数组 `nums` 和一个整数 `target` ，如果 `nums` 中存在这个目标值 `target` ，则返回它的下标，否则返回 `-1` 。

你必须设计一个时间复杂度为 $O(\log n)$ 的算法解决此问题。

**示例 1：**
- 输入：`nums = [4,5,6,7,0,1,2], target = 0`
- 输出：`4`

**示例 2：**
- 输入：`nums = [4,5,6,7,0,1,2], target = 3`
- 输出：`-1`

**示例 3：**
- 输入：`nums = [1], target = 0`
- 输出：`-1`

**提示：**
- `1 <= nums.length <= 5000`
- `-10^4 <= nums[i] <= 10^4`
- `nums` 中的所有值 **独一无二**
- 题目数据保证 `nums` 在预先未知的某个下标上进行了旋转
- `-10^4 <= target <= 10^4`

## 题意提炼
在一个**无重复元素、被旋转一次的升序数组**中查找 `target` 的下标（不存在返回 `-1`），要求时间复杂度 $O(\log n)$。

## 思路
### 1. 暴力做法与瓶颈
直接线性扫描可以 $O(n)$ 解决，但题目要求 $O(\log n)$。而数组整体不再单调递增，直接比较 `nums[mid]` 与 `target` 无法判断该往左走还是往右走。

### 2. 核心切入点：任取中点一分为二，**至少有一半严格有序**
旋转数组由「两段各自升序的区间」拼接而成（且左段所有元素严格大于右段所有元素）。

因此，对当前闭区间 `[left, right]` 取中点 `mid` 后，旋转断点最多只能落在左半边或右半边其中一侧，这就带来一个决定性性质：
> **`[left, mid]` 和 `[mid, right]` 中，必然至少有一段是完全有序的！**

我们只需「**先找有序半边，再判 `target` 是否落在有序半边内**」：
1. 若 `nums[mid] == target`：直接返回 `mid`；
2. **判断左半 `[left, mid]` 是否有序**：检查 `nums[left] <= nums[mid]`
   - 若成立，说明左半 `[left, mid]` 严格递增：
     - 如果 `nums[left] <= target < nums[mid]`：`target` 一定在左半，令 `right = mid - 1`；
     - 否则：`target` 不可能在左半，只能去右半，令 `left = mid + 1`；
3. **否则，右半 `[mid, right]` 必然严格有序**：
   - 如果 `nums[mid] < target <= nums[right]`：`target` 一定在右半，令 `left = mid + 1`；
   - 否则：`target` 只能去左半，令 `right = mid - 1`。

每一步都精准地根据**有序区间的值域**排除掉一半元素，总步数严格为 $O(\log n)$。

### 3. 手动推演示例
以 `nums = [4, 5, 6, 7, 0, 1, 2], target = 0` 为例：
1. `left = 0, right = 6` → `mid = 3` (`nums[3] = 7`)：
   - `nums[0](4) <= nums[3](7)`，左半 `[4, 5, 6, 7]` 有序；
   - `0` 不在 `[4, 7)` 范围内 → 去右半，`left = 4`
2. `left = 4, right = 6` → `mid = 5` (`nums[5] = 1`)：
   - `nums[4](0) <= nums[5](1)`，左半 `[0, 1]` 有序；
   - `0` 在 `[0, 1)` 范围内 → 去左半，`right = 4`
3. `left = 4, right = 4` → `mid = 4` (`nums[4] = 0 == target`)：
   - 命中，返回 `4` ✅

### 4. 对比另一种思路：先找最小值（153 题）再做一次常规二分
也可以先用 [153. 寻找旋转排序数组中的最小值](05_153_Find_Minimum_In_Rotated_Sorted_Array.md) 找到旋转断点 `pivot`，再判断 `target` 落在 `[0, pivot - 1]` 还是 `[pivot, n - 1]` 并做标准二分。两种方法同为 $O(\log n)$，但**一次二分法代码更短、逻辑自洽，是面试标准解法**。

## 代码实现（Python）
```python
class Solution:
    def search(self, nums: list[int], target: int) -> int:
        left, right = 0, len(nums) - 1

        while left <= right:
            mid = left + (right - left) // 2
            if nums[mid] == target:
                return mid

            # 左半区间 [left, mid] 有序（注意必须是 <=，兼容 left == mid 的情况）
            if nums[left] <= nums[mid]:
                if nums[left] <= target < nums[mid]:
                    right = mid - 1
                else:
                    left = mid + 1
            # 否则右半区间 [mid, right] 有序
            else:
                if nums[mid] < target <= nums[right]:
                    left = mid + 1
                else:
                    right = mid - 1

        return -1
```

- **时间复杂度**：$O(\log n)$，每次循环排除一半区间。
- **空间复杂度**：$O(1)$，仅使用常数级指针变量。

## 易错点 & 边界
- **`nums[left] <= nums[mid]` 绝对不能漏掉等号**：当区间只剩 2 个元素（如 `[3, 1]` 找 `1`）时，`left = 0, right = 1`，算出的 `mid = 0 == left`。此时 `nums[left] == nums[mid] == 3`，如果漏了 `=` 会误判成右半 `[mid, right]`（即 `[3, 1]`）有序，导致区间收缩出错！
- **区间端点包含关系**：判断 `target` 是否在左半时左端要带等号 `nums[left] <= target < nums[mid]`，判断右半时右端要带等号 `nums[mid] < target <= nums[right]`，否则当 `target` 恰好等于端点时会错误排除正确的一半。
- **数组未旋转（`k = 0`）**：此时 `nums[left] <= nums[mid]` 恒成立，自然退化为普通升序数组的二分查找。

## 关联题
- [153. 寻找旋转排序数组中的最小值](05_153_Find_Minimum_In_Rotated_Sorted_Array.md)（旋转数组的另一经典二分，求断点位置）
- [34. 在排序数组中查找元素的第一个和最后一个位置](03_34_Find_First_And_Last_Position_Of_Element_In_Sorted_Array.md)（常规升序数组的上下界二分）
