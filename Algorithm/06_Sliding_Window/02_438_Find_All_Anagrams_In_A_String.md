---
order: 24
id: 438
title: 找到字符串中所有字母异位词
stage: 一、数组与基础算法
module: 06_Sliding_Window · 滑动窗口
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/find-all-anagrams-in-a-string/
tags:
  - hot100
---

# 438. 找到字符串中所有字母异位词

- **链接**：[力扣 438](https://leetcode.cn/problems/find-all-anagrams-in-a-string/)
- **难度**：中等
- **标签**：`滑动窗口` `哈希表` `字符串`

## 原题
给定两个字符串 `s` 和 `p`，找到 `s` 中所有 `p` 的 **异位词** 的子串，返回这些子串的起始索引。不考虑答案输出的顺序。

（注：**异位词** 指由相同字母重排列形成的字符串，包括相同的字符串。）

**示例 1：**
- 输入：`s = "cbaebabacd", p = "abc"`
- 输出：`[0, 6]`
  - 起始索引等于 `0` 的子串是 `"cba"`，它是 `"abc"` 的异位词；
  - 起始索引等于 `6` 的子串是 `"bac"`，它是 `"abc"` 的异位词。

**示例 2：**
- 输入：`s = "abab", p = "ab"`
- 输出：`[0, 1, 2]`
  - 起始索引等于 `0`、`1`、`2` 的子串分别是 `"ab"`、`"ba"`、`"ab"`，均为 `"ab"` 的异位词。

**提示：**
- `1 <= s.length, p.length <= 3 * 10^4`
- `s` 和 `p` 仅包含小写字母

## 题意提炼
在仅含小写字母的字符串 `s` 中，找出所有长度为 `m = len(p)` 且**各字母频次与 `p` 完全相同**的子串起始下标；目标是 $O(n + |\Sigma|)$ 时间与 $O(|\Sigma|)$ 空间（$|\Sigma| = 26$）。

## 思路
### 1. 暴力做法与瓶颈
枚举 `s` 中所有长度为 `m` 的子串，逐个排序（$O(m \log m)$）或重新统计词频（$O(m)$）后与 `p` 比较，总时间为 $O((n - m + 1) \cdot m)$。当 `n = 3 * 10^4, m = 1.5 * 10^4` 时达到 $2 \times 10^8$ 级别，效率低下。瓶颈在于相邻两个定长窗口之间有 `m - 1` 个重叠字符被重复计数。

### 2. 核心切入点：定长滑动窗口 + 差值计数 `differ`
窗口长度恒等于 `m = len(p)`，每次右滑一格只发生两件 $O(1)$ 的事：**左端移出 1 个字符，右端移入 1 个字符**。

为了连「每次比较 26 位词频数组」的开销也省掉，我们用单数组 `diff[26]` 和标量 `differ` 做增量维护：
- `diff[c]` 定义为「当前窗口中字符 `c` 的频次 **减去** `p` 中字符 `c` 的频次」；
- `differ` 记录 `diff` 数组中**非零元素的个数**（即频次尚未对齐的字母种类数）。
- 当且仅当 `differ == 0` 时，当前窗口与 `p` 频次完全一致，为合法异位词！

每次窗口右移（移出 `s[i]`、移入 `s[i + m]`）时，按统一规则更新 `differ`：
- 修改 `diff[idx]` **之前**：若 `diff[idx] == 0`，说明该字母原本匹配，变动后会变不匹配 → `differ += 1`；
- 执行 `diff[idx] -= 1`（移出）或 `diff[idx] += 1`（移入）；
- 修改 `diff[idx]` **之后**：若 `diff[idx] == 0`，说明该字母刚好归零变成匹配 → `differ -= 1`。

### 3. 手动推演示例
以 `s = "cbaebabacd", p = "abc"`（`n = 10, m = 3`）为例：
1. 初始化首个窗口 `"cba"`（索引 `0`）：`diff` 全为 `0`，`differ = 0` → 记录 **`0`**；
2. 右滑至 `"bae"`（出 `'c'` 进 `'e'`）：`diff['c'] = -1, diff['e'] = +1`，`differ = 2`；
3. 右滑至 `"aeb"`（出 `'b'` 进 `'b'`）：`diff['b']` 先减后加仍为 `0`，`differ = 2`；
4. 右滑至 `"eba"`（出 `'a'` 进 `'a'`）：`differ = 2`；
5. 继续滑至索引 `5` 的 `"aba"`：`diff = {'a': +1, 'c': -1}`，`differ = 2`；
6. 右滑至索引 `6` 的 `"bac"`（出 `'a'` 进 `'c'`）：`diff['a']` 从 `+1` 变 `0`（`differ` 减 1），`diff['c']` 从 `-1` 变 `0`（`differ` 减 1）→ `differ = 0`，记录 **`6`** ✅。

### 4. 对比：双数组直接比较 vs `differ` 增量优化
- **双数组直接比较**：维护 `s_cnt[26]` 与 `p_cnt[26]`，每次滑动后直接判断 `s_cnt == p_cnt`。时间复杂度 $O(n \cdot |\Sigma|)$，在 $|\Sigma| = 26$ 时写法极短，面试快速实现时也很常用。
- **`differ` 增量优化（下方代码）**：单步判定严格 $O(1)$，总时间 $O(n + |\Sigma|)$，即便字符集扩展到 ASCII 或 Unicode 也依然保持线性复杂度。

## 代码实现（Python）
```python
class Solution:
    def findAnagrams(self, s: str, p: str) -> list[int]:
        n, m = len(s), len(p)
        if n < m:
            return []

        diff = [0] * 26
        for i in range(m):
            diff[ord(s[i]) - ord("a")] += 1
            diff[ord(p[i]) - ord("a")] -= 1

        differ = sum(1 for count in diff if count != 0)
        ans: list[int] = []
        if differ == 0:
            ans.append(0)

        for i in range(n - m):
            # 左端字符 s[i] 移出窗口
            out_idx = ord(s[i]) - ord("a")
            if diff[out_idx] == 0:
                differ += 1
            diff[out_idx] -= 1
            if diff[out_idx] == 0:
                differ -= 1

            # 右端字符 s[i + m] 移入窗口
            in_idx = ord(s[i + m]) - ord("a")
            if diff[in_idx] == 0:
                differ += 1
            diff[in_idx] += 1
            if diff[in_idx] == 0:
                differ -= 1

            if differ == 0:
                ans.append(i + 1)

        return ans
```

- **时间复杂度**：$O(n + |\Sigma|)$，初始化耗费 $O(m + |\Sigma|)$，后续每次滑动严格 $O(1)$。
- **空间复杂度**：$O(|\Sigma|)$，仅需长度为 26 的整型数组 `diff`（不计返回列表）。

## 易错点 & 边界
- **必须特判 `len(s) < len(p)`**：题目没有保证 `s` 长度不小于 `p`，若不提前返回 `[]`，初始化循环访问 `s[i]` 会直接触发 `IndexError`。
- **别漏掉初始窗口下标 `0`**：主循环中 `i = 0` 对应的是移出 `s[0]`、移入 `s[m]` 之后的窗口 `[1, m]`，因此进入循环前必须先检查初始窗口 `[0, m - 1]` 是否满足 `differ == 0`。
- **移出与移入相同字符的正确性**：分别按「变动前判 `== 0` 增 1 → 修改 `diff` → 变动后判 `== 0` 减 1」两段执行，即使 `s[i] == s[i + m]` 也会先加后减准确抵消，不会破坏 `differ` 不变量。

## 关联题
- [49. 字母异位词分组](../04_Hash_Tables/02_49_Group_Anagrams.md)（字母异位词的频次哈希表示法）
- [76. 最小覆盖子串](../07_Substrings/03_76_Minimum_Window_Substring.md)（从定长异位词匹配进阶为不定长覆盖子串匹配）
