---
order: 73
id: 22
title: 括号生成
stage: 三、非线性结构与搜索
module: 13_Backtracking · 回溯
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/generate-parentheses/
tags:
  - hot100
---

# 22. 括号生成

- **链接**：[力扣 22](https://leetcode.cn/problems/generate-parentheses/)
- **难度**：中等
- **标签**：`回溯` `剪枝` `字符串`

## 原题
数字 `n` 代表生成括号的对数，请你设计一个函数，用于能够生成所有可能的并且 **有效的** 括号组合。

**示例 1：**
- 输入：`n = 3`
- 输出：`["((()))","(()())","(())()","()(())","()()()"]`

**示例 2：**
- 输入：`n = 1`
- 输出：`["()"]`

**提示：**
- `1 <= n <= 8`

## 题意提炼
构造所有由 `n` 个 `'('` 和 `n` 个 `')'` 组成的**合法括号字符串**；核心是在逐位生成时用前缀合法性不变量实时剪枝，将搜索空间直接收敛至第 `n` 个卡特兰数规模。

## 思路
### 1. 暴力做法与瓶颈
对长度为 `2n` 的每个位置分别尝试填入 `'('` 或 `')'`，生成全部 $2^{2n}$ 个字符串后再逐个校验合法性，总耗时 $O(n \cdot 2^{2n})$。大量分支在前几位就已经出现右括号多于左括号（如 `")..."`）或左括号超出 `n` 个，继续向下搜索毫无意义。

### 2. 核心切入点：前缀合法性不变量 + 实时剪枝
一个长度为 `2n` 的括号串合法的充要条件是：
1. 任意前缀中，**已放置的左括号数 `open_cnt` 始终不小于右括号数 `close_cnt`**（否则会出现无法匹配的右括号）；
2. 最终满足 `open_cnt == close_cnt == n`。

将这个充要条件直接转化为回溯的分支约束，在当前状态 `(open_cnt, close_cnt)` 下：
- **放 `'('` 的条件**：`open_cnt < n`（左括号还没用完）；
- **放 `')'` 的条件**：`close_cnt < open_cnt`（存在尚未闭合的左括号，可以配对）；
- **递归终止条件**：当 `len(path) == 2 * n`（等价于 `open_cnt == n and close_cnt == n`）时，因为每一步都严格维持合法不变量，当前 `path` 必然合法，直接收割答案。

这样构造出的决策树中**没有任何死胡同或非法叶子**，每条通往叶子的路径都一一对应一个有效解。

### 3. 手动推演示例
以 `n = 2` 为例（初始 `path = []`, `open_cnt = 0, close_cnt = 0`）：
1. `(0, 0)`：只能放 `'('` → `path = ['(']`，进入 `(1, 0)`
2. `(1, 0)`：既可放 `'('` 也可放 `')'`，先放 `'('` → `path = ['(', '(']`，进入 `(2, 0)`
3. `(2, 0)`：左括号已满，只能连放两个 `')'` → `path = ['(', '(', ')', ')']`，长度达 `4`，收割 **`"(())"`** ✅
4. 回溯回 `(1, 0)`（撤销 `'('` 后 `path = ['(']`），尝试另一分支放 `')'` → `path = ['(', ')']`，进入 `(1, 1)`
5. `(1, 1)`：`close_cnt == open_cnt` 不能放 `')'`，只能放 `'('` → `path = ['(', ')', '(']`，进入 `(2, 1)`
6. `(2, 1)`：只能放 `')'` → `path = ['(', ')', '(', ')']`，长度达 `4`，收割 **`"()()"`** ✅

最终返回 `["(())", "()()"]`。

### 4. 空间 / 时间优化与对比
- **路径列表替代字符串拼接**：若每层递归传 `cur + "("`，每次都会拷贝生成新字符串；改用共享列表 `path` 配合 `append` / `pop`，只在叶子节点调用一次 `"".join(path)`，能减少中间对象分配。
- **对比动态规划写法**：也可以按最左侧括号的匹配位置拆分状态：`dp[i] = ["(" + a + ")" + b for p in range(i) for a in dp[p] for b in dp[i - 1 - p]]`。但 DP 需要缓存所有中间层结果，空间占用更大；回溯剪枝代码最精炼且空间仅 $O(n)$，是面试首选。

## 代码实现（Python）
```python
class Solution:
    def generateParenthesis(self, n: int) -> list[str]:
        res: list[str] = []
        path: list[str] = []

        def backtrack(open_cnt: int, close_cnt: int) -> None:
            if len(path) == 2 * n:
                res.append("".join(path))
                return

            # 分支 1：只要左括号还有剩余，就可以放 '('
            if open_cnt < n:
                path.append("(")
                backtrack(open_cnt + 1, close_cnt)
                path.pop()

            # 分支 2：只有右括号数量严格少于左括号时，才可以放 ')'
            if close_cnt < open_cnt:
                path.append(")")
                backtrack(open_cnt, close_cnt + 1)
                path.pop()

        backtrack(0, 0)
        return res
```

- **时间复杂度**：$O\left(\frac{4^n}{\sqrt{n}}\right)$。有效括号组合总数是第 `n` 个卡特兰数 $C_n = \frac{1}{n+1}\binom{2n}{n} \sim \frac{4^n}{n^{3/2}\sqrt{\pi}}$，每个解拼接字符串耗时 $O(n)$，总时间约 $O(n \cdot C_n) = O\left(\frac{4^n}{\sqrt{n}}\right)$。
- **空间复杂度**：$O(n)$，递归调用栈深度和路径列表 `path` 的长度均为 `2n`（不计输出结果列表 `res`）。

## 易错点 & 边界
- **右括号条件误写成 `close_cnt < n`**：这是最高频错误，会生成 `")("`、`")()("` 等右括号抢跑的非法串；必须严格写为 `close_cnt < open_cnt`。
- **回溯后忘记 `path.pop()`**：使用共享列表时，`append` 与 `pop` 必须成对出现，否则后续兄弟分支会带上残留字符导致长度失控。
- **极小输入 `n = 1`**：只走一次 `'('` 再走一次 `')'`，直接返回 `["()"]`，无特殊边界问题。

## 关联题
- [20. 有效的括号](../09_Stacks/01_20_Valid_Parentheses.md)（用栈检验括号序列是否合法，是本题的逆向判定问题）
- [32. 最长有效括号](../15_Dynamic_Programming/10_32_Longest_Valid_Parentheses.md)（同样围绕有效括号前缀平衡性展开的经典 DP / 栈难题）
