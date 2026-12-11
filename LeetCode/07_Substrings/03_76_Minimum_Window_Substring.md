---
order: 27
id: 76
title: 最小覆盖子串
stage: 一、数组与基础算法
module: 07_Substrings · 子串
difficulty: 困难
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/minimum-window-substring/
tags:
  - hot100
---

# 76. 最小覆盖子串

- **链接**：[力扣 76](https://leetcode.cn/problems/minimum-window-substring/)
- **难度**：困难
- **标签**：`滑动窗口` `哈希表` `字符串`

## 原题
给你一个字符串 `s` 、一个字符串 `t` 。返回 `s` 中涵盖 `t` 所有字符的最小子串。如果 `s` 中不存在涵盖 `t` 所有字符的子串，则返回空字符串 `""` 。

**注意：**
- 对于 `t` 中重复字符，我们寻找的子串中该字符数量必须不少于 `t` 中该字符数量。
- 如果 `s` 中存在这样的子串，我们保证它是唯一的答案。

**示例 1：**
- 输入：`s = "ADOBECODEBANC", t = "ABC"`
- 输出：`"BANC"`（最小覆盖子串 `"BANC"` 包含来自字符串 `t` 的 `'A'`、`'B'` 和 `'C'`）

**示例 2：**
- 输入：`s = "a", t = "a"`
- 输出：`"a"`（整个字符串 `s` 是最小覆盖子串）

**示例 3：**
- 输入：`s = "a", t = "aa"`
- 输出：`""`（`t` 中两个字符 `'a'` 均应包含在 `s` 的子串中，因此没有符合条件的子串，返回空字符串）

**提示：**
- `m == s.length`，`n == t.length`
- `1 <= m, n <= 10^5`
- `s` 和 `t` 由英文字母组成
- **进阶**：你能设计一个在 $O(m + n)$ 时间内解决此问题的算法吗？

## 题意提炼
在字符串 `s` 中找出包含 `t` 中**全部字符及其所需频次**的**最短连续子串**（不存在返回 `""`）；要求时间复杂度 $O(m + n)$，空间复杂度 $O(|\Sigma|)$（$|\Sigma| \le 52$）。

## 思路
### 1. 暴力做法与瓶颈
枚举 `s` 的所有子串 `[i, j]`（$O(m^2)$），再统计每个子串的词频并与 `t` 逐项比较，总时间高达 $O(m^2 \cdot |\Sigma|)$，面对 `m = 10^5` 完全超时。实际上，如果 `[left, right]` 已经覆盖了 `t`，继续向右扩大只会更长；此时应当尽可能右移 `left` 收缩窗口，这天然满足滑动窗口的单调性。

### 2. 核心切入点：不定长滑动窗口 + `valid` 种类达标计数
用两个哈希表 + 一个标量实现 $O(1)$ 判定当前窗口是否完全覆盖 `t`：
- `need = Counter(t)`：记录 `t` 中每种字符所需的目标频次，共有 `required = len(need)` 种不同字符；
- `window`：记录当前窗口 `[left, right]` 中各目标字符的实际频次；
- `valid`：记录当前窗口中**已达到目标频次**（`window[ch] >= need[ch]`）的**字符种类数**。

窗口采用「**右扩找可行解 → 左缩求最优解**」的标准两步循环：
1. **右指针扩展**：读入 `ch = s[right]`。若 `ch in need`，令 `window[ch] += 1`；**恰好在 `window[ch] == need[ch]` 时** `valid += 1`；
2. **左指针收缩**：只要 `valid == required`（窗口已覆盖 `t`），就不断循环：
   - 若当前长度 `right - left + 1` 更短，仅记录 `best_start = left` 与 `best_len`；
   - 准备移出 `out = s[left]` 并令 `left += 1`；若 `out in need`，**先在 `window[out] == need[out]` 时** `valid -= 1`，再执行 `window[out] -= 1`。

### 3. 手动推演示例
以 `s = "ADOBECODEBANC", t = "ABC"`（`need = {'A': 1, 'B': 1, 'C': 1}, required = 3`）为例：
1. `right` 扩至 `5`（`"ADOBEC"`）：`valid = 3`，记录 `"ADOBEC"`（长度 `6`）；移出 `s[0]='A'` 后 `valid = 2`，`left = 1`；
2. `right` 扩至 `10`（`"DOBECODEBA"`）：补回 `'A'`，`valid = 3`；
3. 开始收缩 `left`：移出 `'D','O','B','E'`（注意此时窗口内有两个 `'B'`，移出第一个 `'B'` 后 `window['B']` 仍为 `1`，`valid` 保持 `3`），到 `left = 5`（`"CODEBA"`，长度 `6`）；再移出 `'C'` 后 `valid = 2`，`left = 6`；
4. `right` 扩至 `12`（`"ODEBANC"`）：补回 `'C'`，`valid = 3`；
5. 收缩 `left`：依次移出 `'O','D','E'`，在 `left = 9` 时窗口为 `"BANC"`（长度 `4`），刷新最优解 `best_start = 9, best_len = 4`；再移出 `'B'` 后 `valid = 2`，循环结束，返回 `"BANC"` ✅。

### 4. 性能与常数优化
- **循环内只记录下标，最后统一切片**：千万不要在 `while` 循环里反复写 `ans = s[left : right + 1]`，否则每次切片耗时 $O(m)$，会把总复杂度退化到 $O(m^2)$。
- **过滤无关字符（可选）**：代码中已通过 `if ch in need` 避免无关字符污染 `window`。当 `s` 很长而 `t` 涉及的字符极稀疏时，还可先构造 `filtered = [(i, ch) for i, ch in enumerate(s) if ch in need]` 在压缩数组上滑窗，进一步降低常数。

## 代码实现（Python）
```python
from collections import Counter, defaultdict


class Solution:
    def minWindow(self, s: str, t: str) -> str:
        if len(s) < len(t):
            return ""

        need = Counter(t)
        window: dict[str, int] = defaultdict(int)
        required = len(need)
        valid = 0

        left = 0
        best_start = 0
        best_len = len(s) + 1

        for right, ch in enumerate(s):
            if ch in need:
                window[ch] += 1
                if window[ch] == need[ch]:
                    valid += 1

            # 窗口已完全覆盖 t，尝试收缩左边界寻找更短合法子串
            while valid == required:
                cur_len = right - left + 1
                if cur_len < best_len:
                    best_len = cur_len
                    best_start = left

                out = s[left]
                left += 1
                if out in need:
                    if window[out] == need[out]:
                        valid -= 1
                    window[out] -= 1

        return "" if best_len > len(s) else s[best_start : best_start + best_len]
```

- **时间复杂度**：$O(m + n)$，统计 `t` 需 $O(n)$，`left` 和 `right` 各最多遍历 `s` 一次，单步哈希操作均为 $O(1)$。
- **空间复杂度**：$O(|\Sigma|)$，哈希表 `need` 与 `window` 最多存储字符集大小个键（英文字母区分大小写最多 52 个）。

## 易错点 & 边界
- **`valid` 统计的是「字符种类数」而非「字符总数」**：必须与 `len(need)` 比较而不是 `len(t)`，且仅在 `window[ch] == need[ch]`（恰好达标）时 `valid += 1`。若改成 `>=`，窗口内多余的重复字符会把 `valid` 重复累加，导致误判覆盖完成。
- **左缩时「先判相等再减 1」与右扩严格对称**：右扩是「先 `+1` 再判 `==`」，左缩必须是「先判 `==` 再 `-1`」，才能精准捕捉频次刚好跌破阈值的瞬间。
- **不要在循环中做字符串切片**：仅更新 `best_start` 和 `best_len`，最后切片一次返回；若 `best_len` 从未被更新（仍为 `len(s) + 1`），说明无解，返回 `""`。

## 关联题
- [3. 无重复字符的最长子串](../06_Sliding_Window/01_3_Longest_Substring_Without_Repeating_Characters.md)（不定长滑窗求「最长」，与本题求「最短」形成对称对比）
- [438. 找到字符串中所有字母异位词](../06_Sliding_Window/02_438_Find_All_Anagrams_In_A_String.md)（同为字符频次匹配模板，本题是其不定长覆盖版本）
