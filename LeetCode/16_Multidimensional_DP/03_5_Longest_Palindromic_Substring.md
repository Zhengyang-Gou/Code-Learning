---
order: 93
id: 5
title: 最长回文子串
stage: 四、最优化与综合收尾
module: 16_Multidimensional_DP · 多维动态规划
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/longest-palindromic-substring/
tags:
  - hot100
---

# 5. 最长回文子串

- **链接**：[力扣 5](https://leetcode.cn/problems/longest-palindromic-substring/)
- **难度**：中等
- **标签**：`多维动态规划` `区间 DP` `中心扩展` `字符串`

## 原题
给你一个字符串 `s`，找到 `s` 中最长的回文子串。

**示例 1：**
- 输入：`s = "babad"`
- 输出：`"bab"`（`"aba"` 同样是符合题意的答案）

**示例 2：**
- 输入：`s = "cbbd"`
- 输出：`"bb"`

**提示：**
- `1 <= s.length <= 1000`
- `s` 仅由数字和英文字母组成

## 题意提炼
在长度不超过 1000 的字符串 `s` 中，找出长度最长的**连续回文子串**（若有多个返回任意一个）。核心约束是利用回文串的对称嵌套性质，把朴素的 $O(n^3)$ 降至 $O(n^2)$（二维区间 DP 或中心扩展）。

## 思路
### 1. 暴力做法与瓶颈
枚举所有子串区间 `[i, j]`（共 $O(n^2)$ 个），对每个子串用双指针 $O(n)$ 检查是否回文，总时间复杂度 $O(n^3)$。当 `n = 1000` 时约需 $10^9$ 次操作，大量内部子串的回文性被反复检验，极易超时。

### 2. 核心切入点：区间 DP 的「剥洋葱」状态转移
一个长度 $\ge 2$ 的子串 `s[i..j]` 是回文串，当且仅当**两端字符相等，且去掉首尾后的内部子串 `s[i+1..j-1]` 也是回文串**（若内部长度 $\le 1$ 即 `j - i <= 2`，只需两端相等即可）。

定义布尔状态 `dp[i][j]` 表示子串 `s[i..j]`（闭区间）是否为回文串：
- **状态转移方程**：
  $$dp[i][j] = (s[i] == s[j]) \land \bigl(j - i \le 2 \;\lor\; dp[i + 1][j - 1]\bigr)$$
- **遍历顺序（关键）**：因为 `dp[i][j]` 依赖**左下角** `dp[i + 1][j - 1]`，所以外层 `i` 必须**从下往上（`n - 1` 递减到 `0`）**，内层 `j` 从 `i` 递增到 `n - 1`（或按子串长度 `L` 从短到长枚举）。
- 每次发现 `dp[i][j]` 为真且 `j - i + 1 > max_len` 时，更新答案起止下标 `start = i, max_len = j - i + 1`。

### 3. 手动推演示例
以 `s = "babad"`（`n = 5`）为例，按 `i` 从 `4` 递减到 `0` 填表（仅展示真值与最优更新）：
1. `i = 4 ('d')`：`dp[4][4] = True`，最优 `"d"` (`start=4, max_len=1`)
2. `i = 3 ('a')`：`dp[3][3] = True`；`j = 4 ('d')` 不等
3. `i = 2 ('b')`：`dp[2][2] = True`；`j = 3 ('a'), 4 ('d')` 不等
4. `i = 1 ('a')`：`dp[1][1] = True`；`j = 3 ('a')` 时 `s[1] == s[3]` 且 `3 - 1 <= 2` → `dp[1][3] = True`，更新最优 `"aba"` (`start=1, max_len=3`)
5. `i = 0 ('b')`：`dp[0][0] = True`；`j = 2 ('b')` 时 `dp[0][2] = True`（长度为 3，未严格大于 `max_len`）；`j = 4 ('d')` 不等
6. 结束返回 `s[1:4] = "aba"` ✅

### 4. 空间 / 时间优化：中心扩展法与 Manacher
- **中心扩展法（推荐实战解，$O(n^2)$ 时间，$O(1)$ 空间）**：DP 转移其实就是在沿着同一条「对称中心线」不断向外扩张。长度为 `n` 的字符串共有 `2n - 1` 个回文中心（`n` 个单字符中心对应奇数长回文，`n - 1` 个相邻缝隙中心对应偶数长回文）。枚举每个中心向左右双指针扩展，省去整个 $O(n^2)$ 表格且常数远小于区间 DP。
- **Manacher 算法**：利用已知回文的对称镜像跳过重复比较，可将时间进一步压至 $O(n)$，但编码繁琐，常规面试掌握「区间 DP + 中心扩展」即可。

## 代码实现（Python）
### 解法一：二维区间 DP
```python
class Solution:
    def longestPalindrome(self, s: str) -> str:
        n = len(s)
        dp = [[False] * n for _ in range(n)]
        start, max_len = 0, 1

        # i 逆序、j 正序，确保计算 dp[i][j] 时左下角 dp[i + 1][j - 1] 已就绪
        for i in range(n - 1, -1, -1):
            for j in range(i, n):
                if s[i] == s[j] and (j - i <= 2 or dp[i + 1][j - 1]):
                    dp[i][j] = True
                    if j - i + 1 > max_len:
                        start = i
                        max_len = j - i + 1

        return s[start : start + max_len]
```

- **时间复杂度**：$O(n^2)$，填充二维矩阵的上三角区域。
- **空间复杂度**：$O(n^2)$，用于保存所有子串的回文状态表。

### 解法二：中心扩展法（空间最优）
```python
class Solution:
    def longestPalindrome(self, s: str) -> str:
        n = len(s)
        start, max_len = 0, 1

        def expand(left: int, right: int) -> tuple[int, int]:
            while left >= 0 and right < n and s[left] == s[right]:
                left -= 1
                right += 1
            # 退出时 left 和 right 均多迈出了一步，合法区间为 [left + 1, right - 1]
            return left + 1, right - left - 1

        for i in range(n):
            for l, length in (expand(i, i), expand(i, i + 1)):
                if length > max_len:
                    start, max_len = l, length

        return s[start : start + max_len]
```

- **时间复杂度**：$O(n^2)$，枚举 $2n - 1$ 个中心，每个中心最多向外扩展 $O(n)$ 步。
- **空间复杂度**：$O(1)$，只使用常数个指针与长度变量。

## 易错点 & 边界
- **区间 DP 的遍历顺序写反**：如果写成 `for i in range(n): for j in range(i, n):`，在算 `dp[i][j]` 时 `dp[i + 1][j - 1]` 还是初始的 `False`，会导致所有长度 $\ge 4$ 的回文串全被漏判。
- **遗漏偶数长度回文中心**：中心扩展时必须同时尝试 `(i, i)`（如 `"aba"`）和 `(i, i + 1)`（如 `"abba"`），否则所有偶数长度回文都会漏掉。
- **单字符或全不同字符串**：初始 `start = 0, max_len = 1`，保证如 `s = "a"` 或 `s = "abc"` 时正确返回单个字符而非空串。

## 关联题
- [131. 分割回文串](../13_Backtracking/07_131_Palindrome_Partitioning.md)（直接复用本题的二维区间 DP 预处理所有子串回文表，加速回溯剪枝）
- [32. 最长有效括号](../15_Dynamic_Programming/10_32_Longest_Valid_Parentheses.md)（同属字符串上的最长合法连续子串 DP 问题）
