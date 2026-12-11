---
order: 89
id: 416
title: 分割等和子集
stage: 四、最优化与综合收尾
module: 15_Dynamic_Programming · 动态规划（一维）
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/partition-equal-subset-sum/
tags:
  - hot100
---

# 416. 分割等和子集

- **链接**：[力扣 416](https://leetcode.cn/problems/partition-equal-subset-sum/)
- **难度**：中等
- **标签**：`动态规划` `0-1背包`

## 原题
给你一个 **只包含正整数** 的 **非空** 数组 `nums` 。请你判断是否可以将这个数组分割成两个子集，使得两个子集的元素和相等。

**示例 1：**
- 输入：`nums = [1,5,11,5]`
- 输出：`true`（数组可以分割成 `[1, 5, 5]` 和 `[11]`）

**示例 2：**
- 输入：`nums = [1,2,3,5]`
- 输出：`false`（数组不能分割成两个元素和相等的子集）

**提示：**
- `1 <= nums.length <= 200`
- `1 <= nums[i] <= 100`

## 题意提炼
判断正整数数组能否选出一个子集，使其元素和恰好等于总和的一半 `target = sum(nums) // 2`；本质是经典的 **0-1 背包恰好装满（可行性）问题**，目标时间 $O(n \cdot \text{target})$、空间 $O(\text{target})$。

## 思路
### 1. 暴力做法与瓶颈
对每个元素枚举「放进子集 A」或「放进子集 B」，共有 $2^n$ 种选法，直接 DFS 搜索时间复杂度高达 $O(2^n)$。虽然题目限制 $n \le 200$，但元素总和最大只有 $200 \times 100 = 20000$，意味着不同选法会撞到大量相同的「当前和」，非常适合用动态规划合并相同状态。

### 2. 核心切入点：问题转化 + 0-1 背包一维滚动数组
先做两步 $O(n)$ 的前置剪枝：
1. 若总和 `total` 为奇数，不可能分成两个相等的整数和，直接返回 `False`；
2. 令 `target = total // 2`，若 `max(nums) > target`，最大元素独占一组就已经超过 `target`，直接返回 `False`。

随后转化为标准 **0-1 背包问题**（背包容量为 `target`，每个数 `x` 既是重量也是价值，且**最多只能选一次**）：
- **二维状态定义**：`dp[i][j]` 表示从前 `i` 个数中任选若干个，能否恰好凑出和 `j`。对于当前数字 `x`：
  $$dp[i][j] = dp[i-1][j] \lor dp[i-1][j - x] \quad (j \ge x)$$
- **一维空间压缩（核心：内层必须倒序！）**：
  只保留一维布尔数组 `dp[0..target]`（初始 `dp[0] = True`）。遍历每个数字 `x` 时，容量 `j` 必须**从大到小倒序枚举（`target` 到 `x`）**：
  $$dp[j] = dp[j] \lor dp[j - x]$$
  - **为什么要倒序？** 因为计算 `dp[j]` 需要的是**上一轮（未放过当前 `x`）**的 `dp[j - x]`。如果从小到大正序更新，`dp[j - x]` 可能刚在本轮被 `x` 刷成 `True`，紧接着又用来更新 `dp[j]`，相当于把同一个元素 `x` 重复装了多次（退化成完全背包）。倒序更新则严格保证 `dp[j - x]` 尚未被本轮改写。

### 3. 手动推演示例
以 `nums = [1, 5, 11, 5]` 为例，`total = 22`，`target = 11`。用集合记录每轮结束后 `dp` 中为 `True` 的下标：
1. 初始：`{0}`
2. 处理 `x = 1`（`j` 从 `1` 倒序到 `1`）：`dp[1] |= dp[0]` → `{0, 1}`
3. 处理 `x = 5`（`j` 从 `6` 倒序到 `5`）：`dp[6] |= dp[1]`, `dp[5] |= dp[0]` → `{0, 1, 5, 6}`
4. 处理 `x = 11`（`j` 从 `11` 倒序到 `11`）：`dp[11] |= dp[0]` → **`dp[11] = True`**，直接早停返回 `True` ✅。

### 4. 空间 / 时间进一步优化
- **动态上界 + 早停剪枝**：维护当前已处理元素的累加和 `cur_sum`，内层循环只需从 `min(target, cur_sum)` 倒序到 `x`（不可能凑出超过前 `i` 项总和的数）；一旦 `dp[target]` 变为 `True` 立即返回。
- **Python 位运算（Bitset）极速解法**：用一个大整数 `bits = 1` 压缩整个布尔数组（第 `k` 位为 `1` 表示能凑出和 `k`）。每加入一个数 `x`，只需一步 `bits |= bits << x`（相当于所有可达和同时加上 `x`），最后检查 `(bits >> target) & 1` 即可。虽然渐近复杂度同阶，但底层 C 位运算常数极小，实测速度比普通 DP 快一个数量级。

## 代码实现（Python）
```python
class Solution:
    def canPartition(self, nums: list[int]) -> bool:
        total = sum(nums)
        if total % 2 == 1:
            return False

        target = total // 2
        if max(nums) > target:
            return False

        dp = [False] * (target + 1)
        dp[0] = True
        cur_sum = 0

        for x in nums:
            cur_sum = min(target, cur_sum + x)
            # 0-1 背包一维压缩：容量必须从大到小倒序遍历
            for j in range(cur_sum, x - 1, -1):
                if dp[j - x]:
                    dp[j] = True
            if dp[target]:
                return True

        return dp[target]
```

- **时间复杂度**：$O(n \cdot \text{target})$，其中 $n = \text{len}(nums)$，$\text{target} = \frac{1}{2}\sum nums \le 10^4$。
- **空间复杂度**：$O(\text{target})$，一维滚动布尔数组长度为 `target + 1`。

## 易错点 & 边界
- **把内层倒序写成正序**：这是 0-1 背包最经典失误；正序会导致同一元素被重复使用多次（例如 `nums = [1, 2, 5]`、`target = 4` 时会把 `2` 用两次从而误判为 `True`）。
- **漏掉总和为奇数的判断**：如果不先判断 `total % 2 == 1`，`target = total // 2` 向下取整后会错误地去凑 `(total - 1) / 2`（例如 `[1, 2, 4]` 总和为 `7`、向下取整为 `3`，`1 + 2 = 3` 会导致误返回 `True`）。
- **单元素数组与初始值 `dp[0] = True`**：单元素数组如 `[2]` 时 `max(nums) > target` 会直接拦截返回 `False`；而 `dp[0] = True` 是所有状态转移的种子，绝对不能漏设。

## 关联题
- [322. 零钱兑换](05_322_Coin_Change.md)（完全背包内层正序遍历 vs 本题 0-1 背包内层倒序遍历，非常适合对照记忆）
- [78. 子集](../13_Backtracking/02_78_Subsets.md)（需要输出所有子集用回溯，只需判断子集和是否存在则转化为背包 DP）
