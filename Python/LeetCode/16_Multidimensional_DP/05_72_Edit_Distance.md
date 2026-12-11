---
order: 95
id: 72
title: 编辑距离
stage: 四、最优化与综合收尾
module: 16_Multidimensional_DP · 多维动态规划
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/edit-distance/
tags:
  - hot100
---

# 72. 编辑距离

- **链接**：[力扣 72](https://leetcode.cn/problems/edit-distance/)
- **难度**：中等
- **标签**：`多维动态规划` `双序列 DP` `滚动数组`

## 原题
给你两个单词 `word1` 和 `word2`，请返回将 `word1` 转换成 `word2` 所使用的最少操作数。

你可以对一个单词进行如下三种操作：
- 插入一个字符
- 删除一个字符
- 替换一个字符

**示例 1：**
- 输入：`word1 = "horse", word2 = "ros"`
- 输出：`3`
  - `horse -> rorse`（将 `'h'` 替换为 `'r'`）
  - `rorse -> rose`（删除 `'r'`）
  - `rose -> ros`（删除 `'e'`）

**示例 2：**
- 输入：`word1 = "intention", word2 = "execution"`
- 输出：`5`
  - `intention -> inention`（删除 `'t'`）
  - `inention -> enention`（将 `'i'` 替换为 `'e'`）
  - `enention -> exention`（将 `'n'` 替换为 `'x'`）
  - `exention -> exection`（将 `'n'` 替换为 `'c'`）
  - `exection -> execution`（插入 `'u'`）

**提示：**
- `0 <= word1.length, word2.length <= 500`
- `word1` 和 `word2` 由小写英文字母组成

## 题意提炼
求通过最少次数的单字符**插入、删除、替换**，把字符串 `word1`（长 $m$）变为 `word2`（长 $n$）的 Levenshtein 编辑距离。利用双序列前缀 DP 可在 $O(mn)$ 时间、$O(\min(m, n))$ 空间内解决。

## 思路
### 1. 暴力做法与瓶颈
对 `word1` 的每个位置递归尝试「跳过 / 插入 / 删除 / 替换」四种分支，形成深度为 $O(m + n)$ 的三叉搜索树，最坏时间复杂度达 $O(3^{m+n})$。由于不同操作序列会到达相同的剩余前缀对 `(i, j)`，存在大量重叠子问题。

### 2. 核心切入点：三种操作与二维表格三个前驱的一一对应
定义 `dp[i][j]` 为把 `word1[:i]`（前 `i` 个字符）转换成 `word2[:j]`（前 `j` 个字符）所需的最少操作数。考察两个前缀的末尾字符 `word1[i - 1]` 和 `word2[j - 1]`：
1. **末尾字符相等（`word1[i - 1] == word2[j - 1]`）**：
   末尾已经对齐，无需任何操作，直接继承左上角：
   $$dp[i][j] = dp[i - 1][j - 1]$$
2. **末尾字符不等（`word1[i - 1] != word2[j - 1]`）**：
   必须对末尾执行 1 次操作，取三种合法转移的最小值再加 1：
   $$dp[i][j] = 1 + \min\bigl(dp[i - 1][j],\; dp[i][j - 1],\; dp[i - 1][j - 1]\bigr)$$
   - `dp[i - 1][j] + 1`（上方）：**删除** `word1[i - 1]`，把剩下的 `word1[:i-1]` 变成 `word2[:j]`；
   - `dp[i][j - 1] + 1`（左方）：在 `word1[:i]` 末尾**插入** `word2[j - 1]`，只需先把 `word1[:i]` 变成 `word2[:j-1]`；
   - `dp[i - 1][j - 1] + 1`（左上）：把 `word1[i - 1]` **替换**为 `word2[j - 1]`，只需先把 `word1[:i-1]` 变成 `word2[:j-1]`。

- **边界条件**：
  - `dp[0][j] = j`：空串变成 `word2[:j]` 需要插入 `j` 次；
  - `dp[i][0] = i`：`word1[:i]` 变成空串需要删除 `i` 次。

### 3. 手动推演示例
以 `word1 = "horse", word2 = "ros"` 为例，逐行推演一维滚动数组 `dp`（列对应 `""`, `r`, `o`, `s`）：
1. 初始第 0 行：`dp = [0, 1, 2, 3]`
2. `i = 1 ('h')`：`dp[0] = 1`；无字符匹配，经转移得 `[1, 1, 2, 3]`
3. `i = 2 ('o')`：`dp[0] = 2`；`j = 2` 处 `'o' == 'o'` 继承左上角 `dp[1][1] = 1` → `[2, 2, 1, 2]`
4. `i = 3 ('r')`：`dp[0] = 3`；`j = 1` 处 `'r' == 'r'` 继承左上角 `dp[2][0] = 2` → `[3, 2, 2, 2]`
5. `i = 4 ('s')`：`dp[0] = 4`；`j = 3` 处 `'s' == 's'` 继承左上角 `dp[3][2] = 2` → `[4, 3, 3, 2]`
6. `i = 5 ('e')`：`dp[0] = 5`；末尾 `j = 3` 处 `1 + min(2, 4, 3) = 3` → `[5, 4, 4, 3]`
7. 返回 `dp[3] = 3` ✅

### 4. 空间 / 时间优化
- **一维滚动数组 + 对称性交换**：编辑距离具有严格对称性（把 `word1` 变 `word2` 的「删除」等价于把 `word2` 变 `word1` 的「插入」），因此可以先交换让较短的字符串做列维度。
- 与 [1143. 最长公共子序列](04_1143_Longest_Common_Subsequence.md) 相同，只需每行开始时记录 `prev = dp[0]`（即上一行的 `dp[i - 1][0]`），再将 `dp[0]` 更新为 `i`，内层循环中用 `temp` 暂存旧 `dp[j]` 并在迭代末尾赋给 `prev`，即可把空间压至 $O(\min(m, n))$。

## 代码实现（Python）
```python
class Solution:
    def minDistance(self, word1: str, word2: str) -> int:
        # 编辑距离具有对称性，让较短字符串做列维度以压缩空间
        if len(word1) < len(word2):
            word1, word2 = word2, word1

        n = len(word2)
        dp = list(range(n + 1))

        for i, c1 in enumerate(word1, 1):
            prev = dp[0]  # 保存上一行左上方 dp[i - 1][0]
            dp[0] = i     # 更新当前行第 0 列 dp[i][0] = i
            for j, c2 in enumerate(word2, 1):
                temp = dp[j]  # 暂存更新前的 dp[i - 1][j]
                if c1 == c2:
                    dp[j] = prev
                else:
                    dp[j] = 1 + min(dp[j], dp[j - 1], prev)
                prev = temp

        return dp[n]
```

- **时间复杂度**：$O(mn)$，遍历两个字符串的所有前缀状态对。
- **空间复杂度**：$O(\min(m, n))$，仅维护一维滚动数组。

## 易错点 & 边界
- **忘记在每行开始更新 `dp[0]` 和 `prev`**：不同于 LCS 第 0 列恒为 `0`，编辑距离中 `dp[i][0] = i` 会随行号递增；必须**先**保存 `prev = dp[0]`（即 `i - 1`），**再**更新 `dp[0] = i`，顺序写反会导致第 1 列左上角错用 `i` 而非 `i - 1`。
- **空字符串边界**：题目允许 `word1.length == 0` 或 `word2.length == 0`（如 `""` 到 `"abc"` 返回 `3`，`""` 到 `""` 返回 `0`）。上述代码在交换后若 `n == 0`，外层循环仍会逐次将 `dp[0]` 更新至 `len(word1)`，天然兼容空串。
- **字符相等时无需再和另外两项取 `min`**：因为相邻状态差值至多为 1（$|dp[i-1][j] - dp[i-1][j-1]| \le 1$），所以 `dp[i-1][j-1]` 一定不大于 `min(dp[i-1][j], dp[i][j-1]) + 1`，字符相等时直接取 `prev` 即可。

## 关联题
- [1143. 最长公共子序列](04_1143_Longest_Common_Subsequence.md)（同款双序列前缀 DP 与 `prev` 滚动压缩模板）
- [64. 最小路径和](02_64_Minimum_Path_Sum.md)（同为二维表格上的最小代价转移，区别在于编辑距离多了左上角对角线转移）
