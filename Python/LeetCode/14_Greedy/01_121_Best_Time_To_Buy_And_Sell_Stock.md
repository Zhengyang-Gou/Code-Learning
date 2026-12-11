---
order: 77
id: 121
title: 买卖股票的最佳时机
stage: 四、最优化与综合收尾
module: 14_Greedy · 贪心算法
difficulty: 简单
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/best-time-to-buy-and-sell-stock/
tags:
  - hot100
---

# 121. 买卖股票的最佳时机

- **链接**：[力扣 121](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock/)
- **难度**：简单
- **标签**：`贪心` `数组` `动态规划`

## 原题
给定一个数组 `prices` ，它的第 `i` 个元素 `prices[i]` 表示一支给定股票第 `i` 天的价格。

你只能选择 **某一天** 买入这只股票，并选择在 **未来的某一个不同的日子** 卖出该股票。设计一个算法来计算你所能获取的最大利润。

返回你可以从这笔交易中获取的最大利润。如果你不能获取任何利润，返回 `0` 。

**示例 1：**
- 输入：`prices = [7,1,5,3,6,4]`
- 输出：`5`（在第 2 天价格为 `1` 时买入，在第 5 天价格为 `6` 时卖出，最大利润 = `6 - 1 = 5`；注意利润不能是 `7 - 1 = 6`，因为卖出价格需要大于买入价格，且不能在买入前卖出股票）

**示例 2：**
- 输入：`prices = [7,6,4,3,1]`
- 输出：`0`（这种情况下，没有交易完成，所以最大利润为 `0`）

**提示：**
- `1 <= prices.length <= 10^5`
- `0 <= prices[i] <= 10^4`

## 题意提炼
在数组 `prices` 中找到一对下标 $0 \le i < j < n$，最大化单次交易利润 $\max(0,\; \text{prices}[j] - \text{prices}[i])$；由于 $n \le 10^5$，目标时间为 $O(n)$、额外空间为 $O(1)$。

## 思路
### 1. 暴力做法与瓶颈
最直接的想法是两层循环枚举所有买入日 `i` 与卖出日 `j`（`j > i`），逐一计算 `prices[j] - prices[i]` 并取最大值。时间复杂度为 $O(n^2)$，当 $n = 10^5$ 时计算量高达 $5 \times 10^9$，必然超时。

瓶颈在于：**对于同一个卖出日 `j`，我们重复扫描了它之前所有可能的买入日**，而实际上只需要知道 `j` 之前的最低价格即可。

### 2. 核心切入点：枚举卖出日 + 维护「历史最低买入价」
固定某一天 `j` 作为卖出日，要想在这一天卖出获得的利润最大，最优策略毫无悬念：
> **必须在 `[0, j - 1]` 中价格最低的那一天买入！**

因此，我们只需从左到右扫描一遍数组，实时维护两个不变量：
1. `min_price`：到当前为止（包含此前所有天）出现过的**最低股价**；
2. `max_profit`：到当前为止能获得的**最大利润**（初始为 `0`）。

对于每一天的价格 `price`：
- 若今天比历史最低价还便宜，更新 `min_price = min(min_price, price)`；
- 否则尝试今天卖出，更新 `max_profit = max(max_profit, price - min_price)`。

因为 `min_price` 只记录当前天及以前的价格，天然保证了「先买后卖」的时序约束；即便今天恰好刷新了最低价，`price - min_price == 0` 也不会破坏已有的更大 `max_profit`。

### 3. 手动推演示例
以 `prices = [7, 1, 5, 3, 6, 4]` 为例，初始 `min_price = +∞, max_profit = 0`：
1. `price = 7`：`min_price = 7`，`max_profit = max(0, 7 - 7) = 0`
2. `price = 1`：`min_price = 1`，`max_profit = max(0, 1 - 1) = 0`
3. `price = 5`：`min_price = 1`，`max_profit = max(0, 5 - 1) = 4`
4. `price = 3`：`min_price = 1`，`max_profit = max(4, 3 - 1) = 4`
5. `price = 6`：`min_price = 1`，`max_profit = max(4, 6 - 1) = 5`
6. `price = 4`：`min_price = 1`，`max_profit = max(5, 4 - 1) = 5`

遍历结束，返回 **`5`** ✅

### 4. 视角拓展：等价于「最大子数组和」与状态机 DP
- **差分视角**：令每日涨跌幅 `diff[k] = prices[k] - prices[k - 1]`，则第 `i` 天买、第 `j` 天卖的利润恰好是连续子数组 `diff[i + 1 .. j]` 的元素和，问题等价于 [53. 最大子数组和](../01_Arrays/01_53_Maximum_Subarray.md)。
- **状态机 DP 视角**：设 `hold` 为当天持有股票的最大现金（`-min_price`），`cash` 为当天不持有股票的最大现金（`max_profit`），转移为 `hold = max(hold, -price)`、`cash = max(cash, hold + price)`。滚动优化后与贪心写法完全同构，但维护 `min_price` 最直观。

## 代码实现（Python）
```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        min_price = prices[0]
        max_profit = 0

        for price in prices[1:]:
            if price < min_price:
                min_price = price
            elif price - min_price > max_profit:
                max_profit = price - min_price

        return max_profit
```

- **时间复杂度**：$O(n)$，仅需一次线性遍历数组。
- **空间复杂度**：$O(1)$，只使用两个标量变量记录历史最低价与最大利润。

## 易错点 & 边界
- **不能直接返回 `max(prices) - min(prices)`**：最小值可能出现在最大值之后（如 `[7, 1]`），违反「先买后卖」的时序限制。
- **`max_profit` 必须初始化为 `0`**：题目规定无法获利时返回 `0`（例如价格单调递减 `[7, 6, 4, 3, 1]`），不能初始化为负无穷。
- **单天数据（`len(prices) == 1`）**：无法在不同日期买入卖出，`prices[1:]` 为空，循环不执行直接返回 `0`，边界自然成立。

## 关联题
- [53. 最大子数组和](../01_Arrays/01_53_Maximum_Subarray.md)（构造涨跌幅差分数组后，本题与最大子数组和严格等价）
- [152. 乘积最大子数组](../15_Dynamic_Programming/08_152_Maximum_Product_Subarray.md)（同样在一遍扫描中维护前缀极值来更新全局最优解）
