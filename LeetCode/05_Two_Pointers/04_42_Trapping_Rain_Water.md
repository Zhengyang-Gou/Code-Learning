---
order: 22
id: 42
title: 接雨水
stage: 一、数组与基础算法
module: 05_Two_Pointers · 双指针
difficulty: 困难
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/trapping-rain-water/
tags:
  - hot100
---

# 42. 接雨水

- **链接**：[力扣 42](https://leetcode.cn/problems/trapping-rain-water/)
- **难度**：困难
- **标签**：`双指针` `动态规划` `单调栈`

## 原题
给定 `n` 个非负整数表示每个宽度为 `1` 的柱子的高度图，计算按此排列的柱子，下雨之后能接多少雨水。

**示例 1：**
- 输入：`height = [0,1,0,2,1,0,1,3,2,1,2,1]`
- 输出：`6`（由数组 `[0,1,0,2,1,0,1,3,2,1,2,1]` 表示的高度图可以接 `6` 个单位的雨水）

**示例 2：**
- 输入：`height = [4,2,0,3,2,5]`
- 输出：`9`

**提示：**
- `n == height.length`
- `1 <= n <= 2 * 10^4`
- `0 <= height[i] <= 10^5`

## 题意提炼
给定柱子高度数组 `height`（每根柱子宽度为 `1`），计算下雨后所有柱子之间能蓄积的总雨水量，目标时间复杂度 $O(n)$、空间复杂度 $O(1)$。

## 思路
### 1. 暴力做法与瓶颈
按**列**拆解问题：下标 `i` 正上方能存多少水，由它**左侧最高柱子** `left_max[i]` 与**右侧最高柱子** `right_max[i]` 中较矮的那一根决定（木桶效应）：
$$\text{water}[i] = \max\big(0,\ \min(\text{left\_max}[i], \text{right\_max}[i]) - \text{height}[i]\big)$$

- **暴力扫描**：对每个位置 `i` 分别向左右找最大值，时间 $O(n^2)$，在 $n = 2 \times 10^4$ 时非常吃紧；
- **前后缀分解（DP）**：用两个数组预处理前缀最大值和后缀最大值，时间降到 $O(n)$，但需要 $O(n)$ 额外空间。

### 2. 核心切入点：对撞双指针把前后缀数组压缩到 $O(1)$ 空间
仔细观察木桶公式：结算某一列时，我们并不需要同时精确知道它左右两侧的最大值，**只要能确定哪一侧更矮就够了！**

维护左右对撞指针 `left = 0, right = n - 1`，以及两个滚动最值变量：
- `left_max` = `max(height[0..left])`（`left` 左侧的**真实**最大值）；
- `right_max` = `max(height[right..n-1])`（`right` 右侧的**真实**最大值）。

因为区间 `[right, n - 1]` 只是 `left` 右侧 `[left, n - 1]` 的一部分，所以 `left` 右侧的真实最大值一定**不小于** `right_max`：
> - 当 **`left_max < right_max`** 时，必然有 $\text{left\_max} < \text{right\_max} \le \text{true\_right\_max}(\text{left})$，因此 `left` 处的水面瓶颈**百分之百确定就是 `left_max`**！此时直接结算 `left_max - height[left]`，并令 `left += 1`；
> - 对称地，当 **`left_max >= right_max`** 时，`right` 处的水面瓶颈百分之百确定就是 `right_max`，直接结算 `right_max - height[right]`，并令 `right -= 1`。

两个标量就替代了整整两个长度为 `n` 的前后缀数组，一次遍历完成全部累加！

### 3. 手动推演示例
以 `height = [4, 2, 0, 3, 2, 5]` 为例，初始 `left = 0, right = 5, left_max = 0, right_max = 0, ans = 0`：
1. `left = 0 (4), right = 5 (5)`：`left_max = 4, right_max = 5`，`4 < 5` → 结算 `left = 0`：`4 - 4 = 0`，`ans = 0`，`left -> 1`
2. `left = 1 (2), right = 5 (5)`：`left_max = 4, right_max = 5`，`4 < 5` → 结算 `left = 1`：`4 - 2 = 2`，`ans = 2`，`left -> 2`
3. `left = 2 (0), right = 5 (5)`：`left_max = 4, right_max = 5`，`4 < 5` → 结算 `left = 2`：`4 - 0 = 4`，`ans = 6`，`left -> 3`
4. `left = 3 (3), right = 5 (5)`：`left_max = 4, right_max = 5`，`4 < 5` → 结算 `left = 3`：`4 - 3 = 1`，`ans = 7`，`left -> 4`
5. `left = 4 (2), right = 5 (5)`：`left_max = 4, right_max = 5`，`4 < 5` → 结算 `left = 4`：`4 - 2 = 2`，`ans = 9`，`left -> 5`
6. `left == right (5)`，循环结束，返回 **`9`** ✅

### 4. 三大经典解法横向对比
| 解法 | 计算视角 | 时间复杂度 | 空间复杂度 | 特点 |
| --- | --- | --- | --- | --- |
| 前后缀分解（DP） | 按列计算 | $O(n)$ | $O(n)$ | 最直白，直接套木桶公式 |
| **对撞双指针** | **按列计算** | **$O(n)$** | **$O(1)$** | **空间最优，一次遍历，面试首选** |
| 单调递减栈 | 按行分层计算 | $O(n)$ | $O(n)$ | 遇高柱弹栈算横向水层，与 [84. 柱状图中最大的矩形](../09_Stacks/05_84_Largest_Rectangle_In_Histogram.md) 思路互通 |

## 代码实现（Python）
```python
class Solution:
    def trap(self, height: list[int]) -> int:
        left, right = 0, len(height) - 1
        left_max = right_max = 0
        ans = 0

        while left < right:
            left_max = max(left_max, height[left])
            right_max = max(right_max, height[right])

            # 较矮一侧的已知最值就是该位置的真实水面瓶颈
            if left_max < right_max:
                ans += left_max - height[left]
                left += 1
            else:
                ans += right_max - height[right]
                right -= 1

        return ans
```

- **时间复杂度**：$O(n)$，左右指针合计向中间移动 $n - 1$ 步，每个柱子至多处理一次。
- **空间复杂度**：$O(1)$，仅使用常数个指针与最值变量。

## 易错点 & 边界
- **为什么 `while left < right` 停在 `left == right` 时不漏算最后一个位置？**：每次推进的都是最值较矮的一侧，因此最终两指针相遇之处必然是数组中的全局最高柱子之一，其上方不可能积水（水量恒为 `0`）。
- **务必先更新 `left_max` / `right_max` 再做减法**：先取最大值能保证 `left_max >= height[left]` 与 `right_max >= height[right]` 恒成立，差值天然 $\ge 0$，避免出现负数扣减答案。
- **短数组或单调柱子**（如 `[3]`、`[1, 2, 3]`、`[5, 3, 1]`）：无法形成凹槽，循环内每次差值均为 `0`（长度为 `1` 时直接跳过循环），自然返回 `0`。

## 关联题
- [11. 盛最多水的容器](02_11_Container_With_Most_Water.md)（同为柱状图对撞双指针，由较矮一侧决定指针移动方向）
- [84. 柱状图中最大的矩形](../09_Stacks/05_84_Largest_Rectangle_In_Histogram.md)（本题单调栈解法的姊妹题，均借助单调栈寻找左右边界）
