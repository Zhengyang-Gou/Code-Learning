---
order: 75
id: 131
title: 分割回文串
stage: 三、非线性结构与搜索
module: 13_Backtracking · 回溯
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/palindrome-partitioning/
tags:
  - hot100
---

# 131. 分割回文串

- **链接**：[力扣 131](https://leetcode.cn/problems/palindrome-partitioning/)
- **难度**：中等
- **标签**：`回溯` `动态规划` `字符串`

## 原题
给你一个字符串 `s`，请你将 `s` 分割成一些子串，使每个子串都是 **回文串** 。返回 `s` 所有可能的分割方案。

**示例 1：**
- 输入：`s = "aab"`
- 输出：`[["a","a","b"],["aa","b"]]`

**示例 2：**
- 输入：`s = "a"`
- 输出：`[["a"]]`

**提示：**
- `1 <= s.length <= 16`
- `s` 仅由小写英文字母组成

## 题意提炼
枚举字符串 `s` 的所有切割方式，使得切出的每一段子串都是回文串；本质是对 `n - 1` 个相邻间隙做**子集/组合型回溯**，并通过区间 DP 预处理将回文判定加速至 $O(1)$。

## 思路
### 1. 暴力做法与瓶颈
长度为 `n` 的字符串共有 `n - 1` 个可下刀的间隙，对应 $2^{n-1}$ 种切分方式。若先枚举出全部切分再逐段校验是否回文，既无法在前段非回文时提前剪枝，又会在不同分支中反复对同一子区间 `s[i..j]` 做 $O(n)$ 双指针回文校验。

### 2. 核心切入点：按起点切分回溯 + 区间 DP 预处理回文表
把问题拆成「**预处理判定**」与「**组合式切分回溯**」两步：

1. **区间 DP 预处理 `is_pal[i][j]`**（表示闭区间 `s[i..j]` 是否为回文串）：
   $$is\_pal[i][j] = (s[i] == s[j]) \land (j - i \le 2 \lor is\_pal[i + 1][j - 1])$$
   - 当 `j - i <= 2`（长度为 1、2、3）时，只要首尾字符相等即为回文；
   - 长度更长时，依赖去掉首尾后的子串 `is_pal[i + 1][j - 1]`。
   - 因此填表时 `i` 从 `n - 1` 倒序到 `0`，`j` 从 `i` 正序到 `n - 1`，总耗时仅 $O(n^2)$。

2. **回溯搜索 `backtrack(start)`**（已切分好前缀 `s[0..start-1]`，继续切分后缀 `s[start..n-1]`）：
   - **终止条件**：若 `start == n`，说明整串已全部合法切完，记录 `path.copy()`；
   - **枚举切分点**：遍历结束下标 `end` 从 `start` 到 `n - 1`：
     - 若 `is_pal[start][end]` 为 `False`，说明当前段不是回文，**直接剪枝跳过**；
     - 若为 `True`，将 `s[start : end + 1]` 压入 `path`，递归 `backtrack(end + 1)`，返回后 `path.pop()` 恢复现场。

### 3. 手动推演示例
以 `s = "aab"`（`n = 3`）为例，预处理得回文区间为 `[0,0], [1,1], [2,2], [0,1]`：
1. `backtrack(0)`：
   - `end = 0`：`s[0..0] = "a"` 是回文 → `path = ["a"]`，进入 `backtrack(1)`
2. `backtrack(1)`：
   - `end = 1`：`s[1..1] = "a"` 是回文 → `path = ["a", "a"]`，进入 `backtrack(2)`
3. `backtrack(2)`：
   - `end = 2`：`s[2..2] = "b"` 是回文 → `path = ["a", "a", "b"]`，进入 `backtrack(3)` → `start == 3`，收割 **`["a", "a", "b"]`** ✅
4. 回溯回 `backtrack(1)`，尝试 `end = 2`：`s[1..2] = "ab"` 非回文 → 剪枝跳过
5. 回溯回 `backtrack(0)`，尝试 `end = 1`：`s[0..1] = "aa"` 是回文 → `path = ["aa"]`，进入 `backtrack(2)`，切出 `"b"` 后收割 **`["aa", "b"]`** ✅
6. 回溯回 `backtrack(0)`，尝试 `end = 2`：`s[0..2] = "aab"` 非回文 → 剪枝跳过，搜索结束。

### 4. 空间 / 时间优化与视角对比
- **DP 预处理 vs 现场双指针**：如果不建 `is_pal` 表、每次现场双指针判断回文，额外空间可从 $O(n^2)$ 降到 $O(n)$；但在高度重复字符串（如 `"aaaaaaaa"`）中，DP 预处理彻底消除了重复扫描，且 `n <= 16` 时 `16 × 16` 布尔表几乎不占内存，综合表现更优。
- **枚举视角对比**：除了“枚举当前段结束位置 `end`”（组合视角，与 [39. 组合总和](04_39_Combination_Sum.md) 模板一致），也可以从“每个间隙选切或不切”（子集视角）写回溯，两者搜索树节点同阶，但“枚举结束位置”无需维护上一刀起点，代码更干净。

## 代码实现（Python）
```python
class Solution:
    def partition(self, s: str) -> list[list[str]]:
        n = len(s)
        # 1. 区间 DP 预处理：is_pal[i][j] 表示 s[i..j] 是否为回文串
        is_pal = [[False] * n for _ in range(n)]
        for i in range(n - 1, -1, -1):
            for j in range(i, n):
                if s[i] == s[j] and (j - i <= 2 or is_pal[i + 1][j - 1]):
                    is_pal[i][j] = True

        res: list[list[str]] = []
        path: list[str] = []

        # 2. 回溯枚举下一段回文子串的结束下标 end
        def backtrack(start: int) -> None:
            if start == n:
                res.append(path.copy())
                return

            for end in range(start, n):
                if is_pal[start][end]:
                    path.append(s[start : end + 1])
                    backtrack(end + 1)
                    path.pop()

        backtrack(0)
        return res
```

- **时间复杂度**：$O(n \cdot 2^n)$。最坏情况（如全相同字母 `"aaa...a"`）有 $2^{n-1}$ 种合法分割，每种分割构造切片并拷贝答案耗时 $O(n)$；预处理 DP 表耗时 $O(n^2)$，被指数项吸收。
- **空间复杂度**：$O(n^2)$，用于存储 `n × n` 的回文判定表 `is_pal`，递归栈深度与 `path` 长度均为 $O(n)$（不计输出结果）。

## 易错点 & 边界
- **DP 填表方向不能写反**：`is_pal[i][j]` 依赖左下角状态 `is_pal[i + 1][j - 1]`，所以外层 `i` 必须**从大到小倒序遍历**（`n - 1` 到 `0`）；若正序遍历，读到的 `is_pal[i + 1][j - 1]` 尚未计算，结果全错。
- **收集答案必须拷贝 `path.copy()`**：`path` 在回溯中会被不断 `append` / `pop`，直接写 `res.append(path)` 会导致所有结果最终变成同一个空列表 `[]`。
- **闭区间下标与 Python 左闭右开切片**：`end` 表示闭区间右端点，取子串必须是 `s[start : end + 1]`，下一层递归起点是 `end + 1`，切勿漏掉 `+ 1` 导致死循环。

## 关联题
- [5. 最长回文子串](../16_Multidimensional_DP/03_5_Longest_Palindromic_Substring.md)（同样使用区间 DP 判定 `s[i..j]` 是否回文，可对比中心扩展法）
- [78. 子集](02_78_Subsets.md)（理解“在 `n - 1` 个间隙上选或不选”与子集枚举的同构本质）
