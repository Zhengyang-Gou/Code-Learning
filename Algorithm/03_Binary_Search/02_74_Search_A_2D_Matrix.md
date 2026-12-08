---
order: 11
id: 74
title: 搜索二维矩阵
stage: 一、数组与基础算法
module: 03_Binary_Search · 二分查找
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/search-a-2d-matrix/
tags:
  - hot100
---

# 74. 搜索二维矩阵

- **链接**：[力扣 74](https://leetcode.cn/problems/search-a-2d-matrix/)
- **难度**：中等
- **标签**：`二分查找` `矩阵` `坐标映射`

## 原题
给你一个满足下述两条属性的 `m x n` 整数矩阵：
- 每行中的整数从左到右按非严格递增顺序排列。
- 每行的第一个整数大于前一行的最后一个整数。

给你一个整数 `target` ，如果 `target` 在矩阵中，返回 `true` ；否则，返回 `false` 。

**示例 1：**
- 输入：`matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 3`
- 输出：`true`

**示例 2：**
- 输入：`matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 13`
- 输出：`false`

**提示：**
- `m == matrix.length`
- `n == matrix[0].length`
- `1 <= m, n <= 100`
- `-10^4 <= matrix[i][j], target <= 10^4`

## 题意提炼
在一个**按行首尾拼接后整体单调递增**的 $m \times n$ 矩阵中判断 `target` 是否存在，目标时间复杂度 $O(\log(mn))$、空间复杂度 $O(1)$。

## 思路
### 1. 暴力 / 次优做法与瓶颈
- **全矩阵扫描**：时间 $O(mn)$，忽略了有序性。
- **右上角 Z 字形排除**（240 题做法）：时间 $O(m + n)$，虽然能过，但没有利用本题更强的「下一行开头严格大于上一行结尾」这一全局有序条件。
- **两次二分**：先对第一列二分定位行号（找最后一个 `matrix[r][0] <= target` 的行），再在该行内做一次二分。时间也是 $O(\log m + \log n) = O(\log(mn))$，但需要写两套二分及行边界判断，代码略显繁琐。

### 2. 核心切入点：虚拟展开为一维有序数组（一次二分）
把矩阵的每一行首尾相接，会得到一个长度为 `m * n` 的**全局升序一维数组**。我们不需要真的开辟 $O(mn)$ 空间去展开它，只需在逻辑上对区间 `[0, m * n - 1]` 做标准二分，并用**整除与取模**完成一维下标到二维坐标的实时映射：

对于任意一维下标 `mid ∈ [0, m * n - 1]`（每行有 `n` 列）：
- 行号：`row = mid // n`（每满 `n` 个元素换一行）
- 列号：`col = mid % n`（行内偏移量）

于是只需一次最基础的闭区间二分查找即可，逻辑最简洁、时间严格 $O(\log(mn))$、空间 $O(1)$。

### 3. 手动推演示例
以 `matrix = [[1,3,5,7], [10,11,16,20], [23,30,34,60]]`（`m = 3, n = 4`，总长度 `12`），`target = 16` 为例：
1. `left = 0, right = 11` → `mid = 5` → `(5 // 4, 5 % 4) = (1, 1)`，`matrix[1][1] = 11 < 16` → `left = 6`
2. `left = 6, right = 11` → `mid = 8` → `(8 // 4, 8 % 4) = (2, 0)`，`matrix[2][0] = 23 > 16` → `right = 7`
3. `left = 6, right = 7` → `mid = 6` → `(6 // 4, 6 % 4) = (1, 2)`，`matrix[1][2] = 16 == 16` → 返回 `True` ✅

### 4. 与 240 题的核心对比
| 题目 | 矩阵性质 | 最优算法 | 时间复杂度 |
| --- | --- | --- | :---: |
| **74. 搜索二维矩阵** | 行递增 + **下行首 > 上行尾**（整体有序） | 虚拟一维全局二分 | $O(\log(mn))$ |
| **[240. 搜索二维矩阵 II](../02_Matrix/04_240_Search_A_2D_Matrix_II.md)** | 仅行递增、列递增（**整体不一定有序**） | 右上角 Z 字形排除 | $O(m + n)$ |

## 代码实现（Python）
```python
class Solution:
    def searchMatrix(self, matrix: list[list[int]], target: int) -> bool:
        m, n = len(matrix), len(matrix[0])
        left, right = 0, m * n - 1

        while left <= right:
            mid = left + (right - left) // 2
            val = matrix[mid // n][mid % n]
            if val == target:
                return True
            elif val < target:
                left = mid + 1
            else:
                right = mid - 1

        return False
```

- **时间复杂度**：$O(\log(mn))$，对长度为 $mn$ 的虚拟有序序列做一次二分查找。
- **空间复杂度**：$O(1)$，不额外展开矩阵，仅做坐标换算。

## 易错点 & 边界
- **坐标映射必须除以列数 `n`（不是行数 `m`）**：非方阵中写成 `mid // m`、`mid % m` 是最高频的笔误；记住「每行有 `n` 个元素」，所以 `row, col = divmod(mid, n)`。
- **右边界初始化**：总元素个数是 `m * n`，闭区间右端点是 `m * n - 1`。
- **单元素 / 单行 / 单列矩阵**：`m = 1` 或 `n = 1` 时 `mid // n` 和 `mid % n` 依然完全合法（如 `1 × 1` 时 `left = right = 0`，`divmod(0, 1) = (0, 0)`）。

## 关联题
- [240. 搜索二维矩阵 II](../02_Matrix/04_240_Search_A_2D_Matrix_II.md)（条件更弱的姊妹题，务必对比清楚适用场景）
- [35. 搜索插入位置](01_35_Search_Insert_Position.md)（一维标准二分模板）
