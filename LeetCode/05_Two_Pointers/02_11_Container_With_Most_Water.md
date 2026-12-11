---
order: 20
id: 11
title: 盛最多水的容器
stage: 一、数组与基础算法
module: 05_Two_Pointers · 双指针
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/container-with-most-water/
tags:
  - hot100
---

# 11. 盛最多水的容器

- **链接**：[力扣 11](https://leetcode.cn/problems/container-with-most-water/)
- **难度**：中等
- **标签**：`双指针` `贪心`

## 原题
给定一个长度为 `n` 的整数数组 `height` 。有 `n` 条垂线，第 `i` 条线的两个端点是 `(i, 0)` 和 `(i, height[i])` 。

找出其中的两条线，使得它们与 `x` 轴共同构成的容器可以容纳最多的水。

返回容器可以储存的最大水量。

**说明**：你不能倾斜容器。

**示例 1：**
- 输入：`height = [1,8,6,2,5,4,8,3,7]`
- 输出：`49`（选择下标 `1` 和下标 `8` 的垂线，面积为 `(8 - 1) * min(8, 7) = 49`）

**示例 2：**
- 输入：`height = [1,1]`
- 输出：`1`

**提示：**
- `n == height.length`
- `2 <= n <= 10^5`
- `0 <= height[i] <= 10^4`

## 题意提炼
在数组 `height` 中任选两根垂线 `i < j`，求矩形面积 $S(i, j) = (j - i) \times \min(\text{height}[i], \text{height}[j])$ 的最大值。由于 $n \le 10^5$，目标时间复杂度为 $O(n)$、空间复杂度为 $O(1)$。

## 思路
### 1. 暴力做法与瓶颈
两重循环枚举所有柱子组合 `(i, j)` 并计算面积，时间复杂度为 $O(n^2)$。当 $n = 10^5$ 时需要约 $5 \times 10^9$ 次运算，必然超时。

### 2. 核心切入点：对撞双指针 + 短板淘汰（贪心剪枝）
初始令左右指针站在最外侧 `left = 0, right = n - 1`，此时容器宽度 `right - left` 达到最大。

假设当前 `height[left] <= height[right]`（左板是较矮的**短板**），当前面积为：
$$S(\text{left}, \text{right}) = (\text{right} - \text{left}) \times \text{height}[\text{left}]$$

现在思考：**如果固定左板 `left`，把右板向左移动到任意更靠内的位置 `k`（`left < k < right`），能得到更大的面积吗？**
- 宽度一定严格变小：$k - \text{left} < \text{right} - \text{left}$；
- 高度受限于木桶短板，不可能超过 `height[left]`：$\min(\text{height}[\text{left}], \text{height}[k]) \le \text{height}[\text{left}]$；
- 两项相乘必然更小：$S(\text{left}, k) < S(\text{left}, \text{right})$！

这就给出了决定性的**状态淘汰定理**：
> **无论右板怎么往里移，以当前短板 `left` 为一端的所有剩余状态都不可能比当前面积更大，因此可以直接彻底淘汰 `left`，令 `left += 1`！**

对称地，若 `height[left] > height[right]`，则右板是短板，直接淘汰 `right`，令 `right -= 1`。直观理解：**向内收缩必然损失宽度，唯一可能让面积变大的机会，就是换掉限制高度的短板**。

### 3. 手动推演示例
以 `height = [1, 8, 6, 2, 5, 4, 8, 3, 7]` 为例：
1. `left = 0 (1), right = 8 (7)`：面积 `8 * min(1, 7) = 8`，`ans = 8` → 左板短，`left -> 1`
2. `left = 1 (8), right = 8 (7)`：面积 `7 * min(8, 7) = 49`，`ans = 49` → 右板短，`right -> 7`
3. `left = 1 (8), right = 7 (3)`：面积 `6 * min(8, 3) = 18`，`ans = 49` → 右板短，`right -> 6`
4. `left = 1 (8), right = 6 (8)`：面积 `5 * min(8, 8) = 40`，`ans = 49` → 等高，移动右侧 `right -> 5`
5. 后续 `right` 依次经过 `4, 5, 2, 6`（均小于 `8`），宽度持续减小且高度不超过 `6`，面积始终 `< 49`

最终返回 **`49`** ✅

### 4. 边界思考与常数级剪枝
- **左右板高度相等时移动哪边？**：当 `height[left] == height[right]` 时，无论固定哪一边并收缩另一边，新容器的高度上限都不会超过当前高度，且宽度严格变小，因此**两侧的组合都已达到各自最优**，任移一侧（甚至两侧同时收缩）都完全正确。
- **跳过更矮柱子的小优化**：淘汰短板 `h` 后，若新移入的柱子高度 $\le h$，由于宽度更小且高度未提升，面积一定不如刚才，可直接跳过以减少乘法次数（渐进复杂度仍为 $O(n)$）。

## 代码实现（Python）
```python
class Solution:
    def maxArea(self, height: list[int]) -> int:
        left, right = 0, len(height) - 1
        ans = 0

        while left < right:
            h = min(height[left], height[right])
            area = (right - left) * h
            if area > ans:
                ans = area

            # 淘汰短板：向内移动长板不可能使面积变大
            if height[left] < height[right]:
                left += 1
            else:
                right -= 1

        return ans
```

- **时间复杂度**：$O(n)$，左右指针合计向中间移动 $n - 1$ 步，每根柱子至多被访问一次。
- **空间复杂度**：$O(1)$，仅使用常数个指针与面积变量。

## 易错点 & 边界
- **高度相等时不用分支回溯**：有人担心 `height[left] == height[right]` 时只移一边会错过最优解，实际上此时两根柱子都可以安全淘汰，不会漏解。
- **与「接雨水」混淆题意**：本题是选**两根垂线**构成一个矩形水箱，不考虑中间柱子占据的体积；而接雨水是求所有柱子之间凹槽的总蓄水量。
- **包含高度为 `0` 的柱子或仅两根柱子**：例如 `height = [0, 5]` 面积为 `0`，初始 `ans = 0` 且循环条件 `left < right` 可正确返回。

## 关联题
- [42. 接雨水](04_42_Trapping_Rain_Water.md)（同为柱状图对撞双指针，同样依据短板效应决定优先收缩哪一侧）
- [84. 柱状图中最大的矩形](../09_Stacks/05_84_Largest_Rectangle_In_Histogram.md)（同样在柱状图中求最大矩形面积，但高度受区间内所有柱子最小值限制，需使用单调栈）
