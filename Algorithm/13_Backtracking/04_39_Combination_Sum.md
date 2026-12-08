---
order: 72
id: 39
title: 组合总和
stage: 三、非线性结构与搜索
module: 13_Backtracking · 回溯
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/combination-sum/
tags:
  - hot100
---

# 39. 组合总和

- **链接**：[力扣 39](https://leetcode.cn/problems/combination-sum/)
- **难度**：中等
- **标签**：`回溯` `组合` `剪枝`

## 原题
给你一个 **无重复元素** 的整数数组 `candidates` 和一个目标整数 `target` ，找出 `candidates` 中可以使数字和为目标数 `target` 的 所有 **不同组合** ，并以列表形式返回。你可以按 **任意顺序** 返回这些组合。

`candidates` 中的 **同一个** 数字可以 **无限制重复被选取** 。如果至少一个数字的被选数量不同，则两种组合是不同的。

对于给定的输入，保证和为 `target` 的不同组合数少于 `150` 个。

**示例 1：**
- 输入：`candidates = [2,3,6,7], target = 7`
- 输出：`[[2,2,3],[7]]`（`2 + 2 + 3 = 7`，`7 = 7`）

**示例 2：**
- 输入：`candidates = [2,3,5], target = 8`
- 输出：`[[2,2,2,2],[2,3,3],[3,5]]`

**示例 3：**
- 输入：`candidates = [2], target = 1`
- 输出：`[]`

**提示：**
- `1 <= candidates.length <= 30`
- `2 <= candidates[i] <= 40`
- `candidates` 的所有元素 **互不相同**
- `1 <= target <= 40`

## 题意提炼
在**无重复正整数**数组 `candidates` 中可无限次重复选数（顺序无关），找出所有和恰好等于 `target` 的组合；核心难点在于**既允许重复选同一数字，又要杜绝顺序不同的重复组合，同时尽可能早剪枝**。

## 思路
### 1. 暴力做法与瓶颈
如果每次递归都从下标 `0` 开始遍历 `candidates` 累加求和，会面临两大问题：
- **严重重复**：同一个组合 `[2, 2, 3]` 会以 `[2, 2, 3]`、`[2, 3, 2]`、`[3, 2, 2]` 多次出现；
- **无效探索**：若不提前截断已经超过 `target` 的分支，会在必败子树上浪费大量递归调用。

### 2. 核心切入点：`start` 不回头（传 `i` 允许复用） + 排序 `break` 剪枝
结合 [78. 子集](02_78_Subsets.md) 的去重思想，我们把不变量从「下标严格递增」放宽为：
> **路径 `path` 中所选元素的下标单调不减（允许原地重复，绝不回头）！**

具体落地为两条规则：
1. **去重且允许复用**：在 `backtrack(start, remain)` 中，`for i in range(start, n)` 选中 `candidates[i]` 后，下一层递归**仍传入 `i`（而不是 `i + 1`）**，同时剩余目标值更新为 `remain - candidates[i]`。这样下一层可以继续选 `candidates[i]`，但永远不会回头选 `0 .. i - 1`，从根本上杜绝了 `[2, 3, 2]` 这类乱序重复。
2. **排序 + 可行性剪枝**：因为所有元素都是**正整数**（`candidates[i] >= 2`），我们先将 `candidates` **升序排序**。在同层循环中，一旦遇到 `candidates[i] > remain`，由于后面的元素只会更大，不可能再凑出 `remain`，直接 **`break`** 整片剪掉后续所有分支！

终止条件很简单：当 `remain == 0` 时，说明当前 `path` 之和恰好等于 `target`，将 `path[:]` 加入结果集并返回。

### 3. 手动推演示例
以 `candidates = [2, 3, 6, 7], target = 7`（已升序）为例：
1. `backtrack(0, 7)`：选 `2` → `path = [2], remain = 5`
2. `backtrack(0, 5)`：继续从 `0` 选 `2` → `path = [2, 2], remain = 3`
3. `backtrack(0, 3)`：再选 `2` → `path = [2, 2, 2], remain = 1` → 下层 `candidates[0] = 2 > 1`，直接 `break` 剪枝！撤销最后一个 `2`
4. 回到 `path = [2, 2], remain = 3`：枚举 `i = 1` 选 `3` → `remain = 0`，命中并收集 **`[2, 2, 3]`** ✅；枚举 `i = 2` 时 `6 > 3`，直接 `break`
5. 回到 `path = [2], remain = 5`：枚举 `i = 1` 选 `3` → `path = [2, 3], remain = 2` → 下层从 `i = 1` 起 `candidates[1] = 3 > 2`，立即 `break`
6. 回到 `path = [], remain = 7`：尝试 `3`、`6` 开头均因剪枝无解；最后 `i = 3` 选 `7` → `remain = 0`，收集 **`[7]`** ✅

最终返回 `[[2, 2, 3], [7]]`。

### 4. 对比另一种思路：完全背包式「选 / 不选」递归
也可以按「每个数字选还是不选」展开成二叉树：`dfs(i, remain)` 有两条分支——跳过当前数 `dfs(i + 1, remain)`，或选用当前数并停留在原地 `dfs(i, remain - candidates[i])`。这与完全背包 DP 的状态转移完全同构（只不过本题要输出所有具体方案而非计数或最值，所以用回溯而非 DP）。实践中 **`for` 循环 + 排序 `break` 剪枝**能在浅层直接砍掉整段后缀，常数更优且模板更统一。

## 代码实现（Python）
```python
class Solution:
    def combinationSum(self, candidates: list[int], target: int) -> list[list[int]]:
        candidates.sort()
        n = len(candidates)
        res: list[list[int]] = []
        path: list[int] = []

        def backtrack(start: int, remain: int) -> None:
            if remain == 0:
                res.append(path[:])
                return

            for i in range(start, n):
                num = candidates[i]
                # 已升序排列，当前数已超过剩余目标值，后续更大，直接剪枝
                if num > remain:
                    break
                path.append(num)
                # 传入 i（而非 i + 1）表示允许重复选取当前数字，且不回头
                backtrack(i, remain - num)
                path.pop()

        backtrack(0, target)
        return res
```

- **时间复杂度**：$O(S)$，其中 $S$ 为所有可行解的长度之和（粗略松散上界为 $O(n \cdot 2^{\text{target} / \min(\text{candidates})})$）。排序耗时 $O(n \log n)$，排序剪枝有效避免了无解分支的深入，本题亦保证可行解数量 $< 150$。
- **空间复杂度**：$O(\text{target} / \min(\text{candidates}))$（最坏可写为 $O(\text{target})$，不计返回值 `res`），递归调用栈深度和 `path` 长度最多为全部选取最小候选数时的次数。

## 易错点 & 边界
- **递归下一层的起点必须是 `i`，既不是 `i + 1` 也不是 `start`**：传 `i + 1` 会禁止元素重复使用；传 `start` 会允许选了后面的大数后又回头选前面的小数，导致 `[2, 3]` 和 `[3, 2]` 重复出现。
- **使用 `break` 剪枝前必须先 `sort()`**：如果数组未排序，遇到 `num > remain` 时只能 `continue` 跳过当前元素，盲目 `break` 会漏掉排在后面的更小数字。
- **依赖「正整数」前提保证终止**：题目明确 `candidates[i] >= 2`，因此 `remain` 每层严格减小、必然终止；如果变体题中包含 `0` 或负数，无限复用会导致死循环，必须额外限制选取次数或路径长度。

## 关联题
- [78. 子集](02_78_Subsets.md)（不可重复选元素，递归传 `i + 1`；对比本题允许原地复用传 `i`）
- [322. 零钱兑换](../15_Dynamic_Programming/05_322_Coin_Change.md)（同样是无限次重复选取元素凑目标和，但只需最少个数时转为完全背包 DP）
