---
order: 86
id: 139
title: 单词拆分
stage: 四、最优化与综合收尾
module: 15_Dynamic_Programming · 动态规划（一维）
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/word-break/
tags:
  - hot100
---

# 139. 单词拆分

- **链接**：[力扣 139](https://leetcode.cn/problems/word-break/)
- **难度**：中等
- **标签**：`动态规划` `哈希集合` `完全背包`

## 原题
给你一个字符串 `s` 和一个字符串列表 `wordDict` 作为字典。如果可以利用字典中出现的一个或多个单词拼接出 `s` 则返回 `true`。

**注意**：不要求字典中出现的单词全部都使用，并且字典中的单词可以重复使用。

**示例 1：**
- 输入：`s = "leetcode", wordDict = ["leet", "code"]`
- 输出：`true`（返回 `true` 因为 `"leetcode"` 可以由 `"leet"` 和 `"code"` 拼接成）

**示例 2：**
- 输入：`s = "applepenapple", wordDict = ["apple", "pen"]`
- 输出：`true`（返回 `true` 因为 `"applepenapple"` 可以由 `"apple" "pen" "apple"` 拼接成，注意你可以重复使用字典中的单词）

**示例 3：**
- 输入：`s = "catsandog", wordDict = ["cats", "dog", "sand", "and", "cat"]`
- 输出：`false`

**提示：**
- `1 <= s.length <= 300`
- `1 <= wordDict.length <= 1000`
- `1 <= wordDict[i].length <= 20`
- `s` 和 `wordDict[i]` 仅由小写英文字母组成
- `wordDict` 中的所有字符串 **互不相同**

## 题意提炼
给定目标串 `s` 与单词集合 `wordDict`（单词可重复使用），判断 `s` 能否被完整拆分成字典中的若干单词拼接而成；本质是**讲究顺序的完全背包可行性问题**，目标时间 $O(n \cdot L^2 + M)$（$L$ 为最长单词长度，$M$ 为字典总字符数），空间 $O(n + M)$。

## 思路
### 1. 暴力做法与瓶颈
直接用 DFS 从下标 `0` 开始枚举每一个合法前缀切分点，再递归判断剩余后缀。不同切分路径会反复抵达同一个后缀起点（如 `s = "aaaa...ab", wordDict = ["a", "aa", "aaa"]`），最坏情况下产生大量重叠子问题，时间复杂度退化为指数级 $O(2^n)$。

### 2. 核心切入点：前缀状态定义 + 词长剪枝
为了消除重叠子问题，将问题按**前缀长度**分解：
- **状态定义**：`dp[i]` 表示字符串 `s` 的前 `i` 个字符 `s[0:i]` 能否被 `wordDict` 中的单词拼接而成（`0 <= i <= n`）。
- **初始边界**：`dp[0] = True`，表示空串默认可由 `0` 个单词合法拼出。
- **状态转移**：对于长度 `i`（从 `1` 到 `n`），枚举最后一个单词的起始下标 `j`（`0 <= j < i`）。只要前 `j` 个字符合法，且末尾子串 `s[j:i]` 在字典中，即可转移：
  $$dp[i] = \bigvee_{0 \le j < i} \big(dp[j] \land (s[j:i] \in \text{wordSet})\big)$$
- **两个关键加速**：
  1. 先把 `wordDict` 转为哈希集合 `word_set`，使单词查找从 $O(k)$ 降到均摊 $O(L)$；
  2. 记录字典最长单词长度 `max_len`（题目保证 $L \le 20$），切分点 `j` 只需满足 `max(0, i - max_len) <= j < i`，超过 `max_len` 的后缀绝不可能匹配字典，且一旦找到一个可行 `j` 立即 `break`。

> **背包视角**：字符串拼接讲究先后顺序（`"leet"+"code"` $\ne$ `"code"+"leet"`），属于**排列型完全背包**，因此必须外层遍历前缀长度（容量 `i`）、内层枚举末尾单词（物品）。

### 3. 手动推演示例
以 `s = "leetcode"`，`wordDict = ["leet", "code"]`（`max_len = 4`）为例：
1. 初始化：`dp[0] = True`，其余 `dp[1..8] = False`；
2. `i = 1..3`：检查 `"l"`, `"le"`, `"lee"` 及其后缀，均不在 `word_set`，`dp[1..3] = False`；
3. `i = 4`：`j = 0` 时 `dp[0] = True` 且 `s[0:4] = "leet"` 在字典中 → **`dp[4] = True`**，立即 `break`；
4. `i = 5..7`：`j` 从 `i - 4` 扫到 `i - 1`，仅 `dp[4]` 为 `True`，但 `"c"`, `"co"`, `"cod"` 均不在字典中 → `dp[5..7] = False`；
5. `i = 8`：`j = 4` 时 `dp[4] = True` 且 `s[4:8] = "code"` 在字典中 → **`dp[8] = True`**，结束返回 `True` ✅。

### 4. 其他思路对比
- **记忆化搜索（自顶向下）**：用 `@lru_cache` 缓存 `dfs(start)` 表示 `s[start:]` 能否拆分，只访问从 `0` 可达的切分位置，稀疏字典场景下实际运行常常更快；
- **Trie（前缀树）优化**：将 `wordDict` 建为字典树，从每个 `dp[j] == True` 的位置顺着 Trie 往右走同步标记 `dp[i] = True`，可省去 Python 字符串切片 `s[j:i]` 的拷贝开销。

## 代码实现（Python）
```python
class Solution:
    def wordBreak(self, s: str, wordDict: list[str]) -> bool:
        word_set = set(wordDict)
        max_len = max(len(w) for w in wordDict)
        n = len(s)

        dp = [False] * (n + 1)
        dp[0] = True

        for i in range(1, n + 1):
            # 末尾单词长度不可能超过 max_len，从后往前或限定下界均可剪枝
            start = max(0, i - max_len)
            for j in range(start, i):
                if dp[j] and s[j:i] in word_set:
                    dp[i] = True
                    break

        return dp[n]
```

- **时间复杂度**：$O(n \cdot L^2 + M)$，其中 $n$ 为 `s` 的长度，$L = \min(n, \max_{w} |w|) \le 20$，$M$ 为字典总字符数。构建集合耗时 $O(M)$；每个位置 `i` 最多检查 $L$ 个切分点，每次切片与哈希耗时 $O(L)$。
- **空间复杂度**：$O(n + M)$，`dp` 数组占用 $O(n)$，哈希集合存储所有单词占用 $O(M)$。

## 易错点 & 边界
- **`dp` 长度必须为 `n + 1` 且 `dp[0] = True`**：`dp[i]` 对应的是前 `i` 个字符 `s[:i]`（而非下标 `i` 结尾），若误开长度为 `n` 会导致切片错位且无法表示空前缀起点。
- **忘记将 `wordDict` 转为 `set`**：直接在原列表上执行 `s[j:i] in wordDict` 会把内层查找退化为 $O(k)$ 线性扫描，整体复杂度明显恶化。
- **判断顺序与早停**：条件 `if dp[j] and s[j:i] in word_set` 应把 $O(1)$ 的 `dp[j]` 写在前面利用短路求值避免无谓切片，且命中后立即 `break` 跳出内层循环。

## 关联题
- [322. 零钱兑换](05_322_Coin_Change.md)（同属完全背包模型，区别在于零钱兑换求最少硬币数且不讲究元素顺序）
- [131. 分割回文串](../13_Backtracking/07_131_Palindrome_Partitioning.md)（同样按前缀对字符串做切分，但要求枚举所有合法拆分方案）
- [208. 实现 Trie (前缀树)](../12_Graphs/04_208_Implement_Trie_Prefix_Tree.md)（可用前缀树替代哈希切片，进一步降低字符串匹配常数开销）
