---
order: 7
id: 54
title: 螺旋矩阵
stage: 一、数组与基础算法
module: 02_Matrix · 矩阵
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/spiral-matrix/
tags:
  - hot100
---

# 54. 螺旋矩阵

- **链接**：[力扣 54](https://leetcode.cn/problems/spiral-matrix/)
- **难度**：中等
- **标签**：`矩阵` `模拟` `边界收缩`

## 原题
给你一个 `m` 行 `n` 列的矩阵 `matrix` ，请按照 **顺时针螺旋顺序** ，返回矩阵中的所有元素。

**示例 1：**
- 输入：`matrix = [[1,2,3],[4,5,6],[7,8,9]]`
- 输出：`[1,2,3,6,9,8,7,4,5]`

**示例 2：**
- 输入：`matrix = [[1,2,3,4],[5,6,7,8],[9,10,11,12]]`
- 输出：`[1,2,3,4,8,12,11,10,9,5,6,7]`

**提示：**
- `m == matrix.length`
- `n == matrix[0].length`
- `1 <= m, n <= 10`
- `-100 <= matrix[i][j] <= 100`

## 题意提炼
按顺时针由外向内螺旋遍历 $m \times n$ 矩阵（**不一定是方阵**），不重不漏地输出全部 $m \times n$ 个元素，目标时间 $O(mn)$、额外空间 $O(1)$（不计返回数组）。

## 思路
### 1. 常规模拟做法与瓶颈
最直觉的做法是用方向数组 `[(0,1), (1,0), (0,-1), (-1,0)]` 搭配一个 `visited[m][n]` 布尔矩阵，撞到墙或已访问格子就顺时针转弯。这种方法虽然也能在 $O(mn)$ 时间内做完，但额外耗费 $O(mn)$ 空间（或要破坏原矩阵），且转向判断不如边界收缩干脆。

### 2. 核心切入点：四边界收缩法（按层剥洋葱）
维护当前尚未遍历区域的**四条闭区间边界**：
- 上边界 `top = 0`，下边界 `bottom = m - 1`
- 左边界 `left = 0`，右边界 `right = n - 1`

循环条件为 `top <= bottom and left <= right`，每轮顺时针走完最外圈的四条边，**每走完一条边，立刻把对应边界向内收缩 1 格**：
1. **上边（从左到右）**：固定行 `top`，列 `j` 从 `left` 到 `right`，走完后 `top += 1`；
2. **右边（从上到下）**：固定列 `right`，行 `i` 从 `top` 到 `bottom`，走完后 `right -= 1`；
3. **下边（从右到左）**：**先检查 `top <= bottom`**（防止只剩一行时重复走刚才的上边），固定行 `bottom`，列 `j` 从 `right` 倒序到 `left`，走完后 `bottom -= 1`；
4. **左边（从下到上）**：**先检查 `left <= right`**（防止只剩一列时重复走刚才的右边），固定列 `left`，行 `i` 从 `bottom` 倒序到 `top`，走完后 `left += 1`。

> 为什么前两步之后必须加判断？因为第 1 步修改了 `top`、第 2 步修改了 `right`，在**非方阵**（如 `3 × 4` 或 `4 × 3`）最内层只剩单行或单列时，外层 `while` 的条件已经失效，如果不检查就会把最后一行/列反着再走一遍！

### 3. 手动推演示例
以非方阵 `matrix = [[1,2,3,4], [5,6,7,8], [9,10,11,12]]`（`m = 3, n = 4`）为例：
- 初始：`top = 0, bottom = 2, left = 0, right = 3`
- **第 1 圈**：
  1. 上边（行 `0`，列 `0..3`）：加入 `1, 2, 3, 4` → `top = 1`
  2. 右边（列 `3`，行 `1..2`）：加入 `8, 12` → `right = 2`
  3. `top(1) <= bottom(2)` 成立，下边（行 `2`，列 `2..0`）：加入 `11, 10, 9` → `bottom = 1`
  4. `left(0) <= right(2)` 成立，左边（列 `0`，行 `1..1`）：加入 `5` → `left = 1`
- **第 2 圈**（此时 `top = 1, bottom = 1, left = 1, right = 2`，只剩单行 `[6, 7]`）：
  1. 上边（行 `1`，列 `1..2`）：加入 `6, 7` → `top = 2`
  2. 右边（行 `2..1` 为空）：不执行 → `right = 1`
  3. 检查 `top(2) <= bottom(1)` 为 **False** → 跳过下边（成功避免把 `7, 6` 倒着重复加入！）
  4. 检查 `left(1) <= right(1)`，但行 `bottom(1)` 到 `top(2)` 倒序 `range(1, 1, -1)` 为空 → 不添加元素，`left = 2`
- 循环结束，返回 `[1,2,3,4,8,12,11,10,9,5,6,7]` ✅

### 4. 边界写法小优化
如果想让第 3、4 步的拦截更早更直观，也可以在每次边界收缩后直接判断 `if top > bottom: break` 和 `if left > right: break`，每条边结构完全对称，不用再想「第 4 步会不会因为 `top > bottom` 空转」。下面代码采用标准四步守卫写法，逻辑最清晰。

## 代码实现（Python）
```python
class Solution:
    def spiralOrder(self, matrix: list[list[int]]) -> list[int]:
        m, n = len(matrix), len(matrix[0])
        top, bottom, left, right = 0, m - 1, 0, n - 1
        res: list[int] = []

        while top <= bottom and left <= right:
            # 1. 从左到右遍历上边界
            for j in range(left, right + 1):
                res.append(matrix[top][j])
            top += 1

            # 2. 从上到下遍历右边界
            for i in range(top, bottom + 1):
                res.append(matrix[i][right])
            right -= 1

            # 3. 从右到左遍历下边界（确保还有剩余行）
            if top <= bottom:
                for j in range(right, left - 1, -1):
                    res.append(matrix[bottom][j])
                bottom -= 1

            # 4. 从下到上遍历左边界（确保还有剩余列）
            if left <= right:
                for i in range(bottom, top - 1, -1):
                    res.append(matrix[i][left])
                left += 1

        return res
```

- **时间复杂度**：$O(mn)$，矩阵中的每个元素恰好被访问一次。
- **空间复杂度**：$O(1)$（不计返回结果数组 `res`）。

## 易错点 & 边界
- **非方阵的单行 / 单列收尾**：`1 × n`、`m × 1`、`3 × 4`、`4 × 3` 都是高频坑点，第 3 步的 `if top <= bottom` 与第 4 步的 `if left <= right` 缺一不可。
- **Python 倒序 `range` 的闭区间终点**：从 `right` 倒序到 `left`（包含 `left`）必须写成 `range(right, left - 1, -1)`，漏掉 `- 1` 会少取最左边那个元素。
- **循环不变量统一为闭区间**：四条边界全部定义为**包含在内**的合法下标 `[top, bottom]` 和 `[left, right]`，四个 `for` 循环的起止下标就不会混乱。

## 关联题
- [48. 旋转图像](03_48_Rotate_Image.md)（矩阵按层 / 坐标变换模拟）
- [73. 矩阵置零](01_73_Set_Matrix_Zeroes.md)（同属矩阵基础遍历与边界控制）
