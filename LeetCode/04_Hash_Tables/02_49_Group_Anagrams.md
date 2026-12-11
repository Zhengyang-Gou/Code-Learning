---
order: 17
id: 49
title: 字母异位词分组
stage: 一、数组与基础算法
module: 04_Hash_Tables · 哈希
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/group-anagrams/
tags:
  - hot100
---

# 49. 字母异位词分组

- **链接**：[力扣 49](https://leetcode.cn/problems/group-anagrams/)
- **难度**：中等
- **标签**：`哈希` `字符串` `排序` `频次计数`

## 原题
给你一个字符串数组，请你将 **字母异位词** 组合在一起。可以按任意顺序返回结果列表。

**字母异位词** 是由重新排列源单词的所有字母得到的一个新单词。

**示例 1：**
- 输入：`strs = ["eat", "tea", "tan", "ate", "nat", "bat"]`
- 输出：`[["bat"],["nat","tan"],["ate","eat","tea"]]`

**示例 2：**
- 输入：`strs = [""]`
- 输出：`[[""]]`

**示例 3：**
- 输入：`strs = ["a"]`
- 输出：`[["a"]]`

**提示：**
- `1 <= strs.length <= 10^4`
- `0 <= strs[i].length <= 100`
- `strs[i]` 仅包含小写字母

## 题意提炼
将 $n$ 个仅含小写字母的字符串按「各字母出现次数完全相同」进行等价类分组；数据规模 $n \le 10^4$、单串长度 $k \le 100$，目标时间复杂度 $O(nk \log k)$ 或最优 $O(nk)$。

## 思路
### 1. 暴力做法与瓶颈
如果每拿到一个字符串，都去和现有各个分组的代表串逐一比较是否互为异位词，最坏情况下所有串各成一组，需要做 $O(n^2)$ 次字符串比较，总时间 $O(n^2 k)$，面对 $n = 10^4$ 会直接超时。

### 2. 核心切入点：为每组异位词构造唯一的「规范哈希键（Canonical Key）」
「互为字母异位词」是一个严格的等价关系。只要我们把每个字符串映射成**等价类唯一的规范签名**，再丢进哈希表 `groups[key].append(s)` 即可在单次遍历内完成全部聚合！

构造规范键有两种经典方式：
1. **排序键（最简洁，通用任意字符集）**：
   - 互为异位词的字符串按字典序排序后**完全相同**（例如 `"eat"`, `"tea"`, `"ate"` 排序后都是 `"aet"`）。
   - 用 `"".join(sorted(s))`（或 `tuple(sorted(s))`）作为哈希键，时间复杂度 $O(n \cdot k \log k)$。
2. **26 位频次计数键（理论最优，针对小写字母）**：
   - 题目保证仅含 26 个小写字母，统计每个串中 `'a'..'z'` 的出现次数，存入长度为 26 的数组 `cnt`，再转成不可变的 **`tuple(cnt)`** 作为哈希键！
   - 无需排序，时间复杂度降为严格线性 **$O(n \cdot (k + 26)) = O(nk)$**。

### 3. 手动推演示例
以 `strs = ["eat", "tea", "tan", "ate", "nat", "bat"]`（排序键）为例：
- `"eat"` → key `"aet"` → `{"aet": ["eat"]}`
- `"tea"` → key `"aet"` → `{"aet": ["eat", "tea"]}`
- `"tan"` → key `"ant"` → `{"aet": ["eat", "tea"], "ant": ["tan"]}`
- `"ate"` → key `"aet"` → `{"aet": ["eat", "tea", "ate"], "ant": ["tan"]}`
- `"nat"` → key `"ant"` → `{"aet": ["eat", "tea", "ate"], "ant": ["tan", "nat"]}`
- `"bat"` → key `"abt"` → `{"aet": ["eat", "tea", "ate"], "ant": ["tan", "nat"], "abt": ["bat"]}`

最终返回 `list(groups.values())` → `[["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]` ✅

### 4. 两种方案如何选？
- **日常刷题 / `k` 较小（如 $k \le 100$）**：排序键代码仅 5 行，且 Python 的 `sorted()` 是 C 实现，实际运行往往比纯 Python 写 26 次计数循环更快；
- **面试官追问「如果单个字符串很长（如 $k = 10^5$）怎么优化？」**：立刻切换到 **26 位频次计数键**，把 $O(nk \log k)$ 降到 $O(nk)$！

## 代码实现（Python）
### 写法一：排序作键（简洁首选）
```python
from collections import defaultdict


class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
        groups: dict[str, list[str]] = defaultdict(list)
        for s in strs:
            key = "".join(sorted(s))
            groups[key].append(s)
        return list(groups.values())
```

- **时间复杂度**：$O(nk \log k)$，其中 $n$ 为字符串个数，$k$ 为字符串最大长度。
- **空间复杂度**：$O(nk)$，用于存储哈希表及分组结果。

### 写法二：26 位字符频次元组作键（长字符串最优）
```python
from collections import defaultdict


class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
        groups: dict[tuple[int, ...], list[str]] = defaultdict(list)
        for s in strs:
            cnt = [0] * 26
            for ch in s:
                cnt[ord(ch) - ord("a")] += 1
            groups[tuple(cnt)].append(s)
        return list(groups.values())
```

- **时间复杂度**：$O(n(k + \Sigma))$，其中字符集大小 $\Sigma = 26$。
- **空间复杂度**：$O(n(k + \Sigma))$。

## 易错点 & 边界
- **Python `list` 不可作为字典的键**：`sorted(s)` 返回的是 `list[str]`，`cnt` 是 `list[int]`，直接当 `dict` 键会报 `TypeError: unhashable type: 'list'`，必须转成 `str`（`"".join(...)`）或 `tuple(...)`。
- **包含空字符串 `""` 或重复字符串**：空字符串排序键为 `""`、频次键为全 0 元组，多个 `""` 会自然聚到同一组；重复字符串也会正常保留在原组内，不会误去重。
- **不要直接用字符 ASCII 和 / 乘积当键**：不同字母组合的和可能撞车（如 `"ad"` 与 `"bc"`），质数乘积在大长度 $k = 100$ 时会迅速产生大整数运算开销，不如排序或频次元组稳妥。

## 关联题
- [438. 找到字符串中所有字母异位词](../06_Sliding_Window/02_438_Find_All_Anagrams_In_A_String.md)（同样用 26 位频次数组刻画字母异位词，结合定长滑动窗口）
- [1. 两数之和](01_1_Two_Sum.md)（哈希表基础应用）
