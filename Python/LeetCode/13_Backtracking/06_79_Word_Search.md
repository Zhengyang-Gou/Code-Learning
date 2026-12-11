---
order: 74
id: 79
title: 单词搜索
stage: 三、非线性结构与搜索
module: 13_Backtracking · 回溯
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/word-search/
tags:
  - hot100
---

# 79. 单词搜索

- **链接**：[力扣 79](https://leetcode.cn/problems/word-search/)
- **难度**：中等
- **标签**：`回溯` `DFS` `矩阵`

## 原题
给定一个 `m x n` 二维字符网格 `board` 和一个字符串单词 `word` 。如果 `word` 存在于网格中，返回 `true` ；否则，返回 `false` 。

单词必须按照字母顺序，通过相邻的单元格内的字母构成，其中“相邻”单元格是那些水平相邻或垂直相邻的单元格。同一个单元格内的字母不允许被重复使用。

**示例 1：**
- 输入：`board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "ABCCED"`
- 输出：`true`

**示例 2：**
- 输入：`board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "SEE"`
- 输出：`true`

**示例 3：**
- 输入：`board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "ABCB"`
- 输出：`false`

**提示：**
- `m == board.length`
- `n = board[i].length`
- `1 <= m, n <= 6`
- `1 <= word.length <= 15`
- `board` 和 `word` 仅由大小写英文字母组成
- **进阶**：你可以使用搜索剪枝的技术来优化解决方案，使其在 `board` 更大的情况下可以更快解决问题？

## 题意提炼
在 `m × n` 字符网格中判断是否存在一条**不重复经过同一格子**的四连通路径，按顺序拼出目标串 `word`；核心是网格 DFS + 路径原地回溯标记 + 频次与方向剪枝。

## 思路
### 1. 暴力做法与瓶颈
枚举网格中每个格子作为起点，沿上下左右四个方向深度优先搜索长度为 `L = len(word)` 的路径。如果不做及时的字符失配剪枝，或使用独立 `visited` 矩阵并在每条分支拷贝状态，最坏时间达到 $O(m \cdot n \cdot 4^L)$ 且空间开销大；面对全相同字符但末尾失配的极端用例（如全 `'A'` 网格搜 `"AAAAAAAAAB"`）更是容易超时。

### 2. 核心切入点：网格 DFS + 原地占位回溯
定义递归函数 `dfs(r, c, idx)`：表示当前站在 `(r, c)`，尝试匹配 `word[idx]` 及后续所有字符，返回是否成功。

每一步遵循「**先校验 → 判终点 → 占位探索 → 恢复现场**」四步走：
1. **越界或字符失配**：若 `(r, c)` 越界或 `board[r][c] != word[idx]`，直接返回 `False`；
2. **命中终点**：若 `idx == len(word) - 1`，说明整个单词已完全匹配，直接返回 `True`；
3. **原地标记已访问**：保存 `ch = board[r][c]`，将其改为占位符 `"#"`（非字母字符，必然与 `word` 后续任意字母不匹配），防止当前路径走回头路；
4. **四方向扩展与回溯**：依次探测上、下、左、右四邻格的 `dfs(nr, nc, idx + 1)`，只要有一个方向返回 `True` 即提前终止；退出前**务必还原 `board[r][c] = ch`**，让其他路径可以重新使用该格。

### 3. 手动推演示例
以示例 1 `board = [["A","B","C","E"], ["S","F","C","S"], ["A","D","E","E"]]`，`word = "ABCCED"` 为例：
1. 起点 `(0,0)='A'` 匹配 `idx=0`，标记 `(0,0)='#'`；
2. 向右 `(0,1)='B'` 匹配 `idx=1`，标记 `(0,1)='#'`；
3. 向右 `(0,2)='C'` 匹配 `idx=2`，标记 `(0,2)='#'`；
4. 向下 `(1,2)='C'` 匹配 `idx=3`，标记 `(1,2)='#'`；
5. 向下 `(2,2)='E'` 匹配 `idx=4`，标记 `(2,2)='#'`；
6. 向左 `(2,1)='D'` 匹配 `idx=5 == len(word) - 1` → 命中终点，沿递归链逐层恢复 `'#'` 并返回 **`True`** ✅

### 4. 空间 / 时间优化（进阶剪枝技巧）
1. **原地标记替代 `visited` 二维数组**：省去 $O(mn)$ 的访问数组空间，只保留 $O(L)$ 递归栈。
2. **字符频次预检剪枝**：搜索前统计网格与 `word` 的字母频次，若存在任意字母在网格中出现次数少于 `word` 所需次数，直接返回 `False`，瞬间拦截 `"AAAAAAAAB"` 类无解陷阱。
3. **稀有端反转剪枝**：若 `word[-1]` 在网格中出现的次数严格少于 `word[0]`，则将 `word = word[::-1]` 从末尾倒着搜——路径存在性完全等价，但起点的分支因子显著减小。

## 代码实现（Python）
```python
from collections import Counter


class Solution:
    def exist(self, board: list[list[str]], word: str) -> bool:
        m, n = len(board), len(board[0])
        word_len = len(word)
        if word_len > m * n:
            return False

        # 剪枝 1：字符频次预检，网格字母不够直接返回 False
        board_cnt = Counter(ch for row in board for ch in row)
        word_cnt = Counter(word)
        if any(board_cnt[ch] < cnt for ch, cnt in word_cnt.items()):
            return False

        # 剪枝 2：从网格中出现次数更少的那一端开始搜，大幅减少起点分叉
        if board_cnt[word[-1]] < board_cnt[word[0]]:
            word = word[::-1]

        def dfs(r: int, c: int, idx: int) -> bool:
            if board[r][c] != word[idx]:
                return False
            if idx == word_len - 1:
                return True

            ch = board[r][c]
            board[r][c] = "#"  # 原地占位，避免同条路径重复访问
            found = False
            for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                nr, nc = r + dr, c + dc
                if 0 <= nr < m and 0 <= nc < n and board[nr][nc] != "#":
                    if dfs(nr, nc, idx + 1):
                        found = True
                        break
            board[r][c] = ch  # 无论成功与否，恢复现场
            return found

        for r in range(m):
            for c in range(n):
                if dfs(r, c, 0):
                    return True
        return False
```

- **时间复杂度**：$O(m \cdot n \cdot 3^L)$，其中 `L = len(word)`。起点至多 `m·n` 个，除了第一步最多 4 个方向，后续每步因为不能走回头路至多只有 3 个分支；加上频次预检与首尾反转剪枝，实际运行远快于理论上界。
- **空间复杂度**：$O(L)$，递归栈最大深度为 `L`（不超过 `m·n`）；原地标记无需 `visited` 矩阵，英文字母频次表大小不超过 `52` 为 $O(1)$。

## 易错点 & 边界
- **单字符单词 + `1 × 1` 网格**：必须先检查 `if idx == word_len - 1: return True`，再进入四方向循环；如果把终止条件放在进入邻居后才判断（如 `idx == word_len`），在 `1 × 1` 网格中四邻全部越界会漏判为 `False`。
- **与图遍历（如岛屿数量）的本质区别**：岛屿数量是“沉岛”式永久标记，而本题同一格子可以被**不同路径**重复尝试，因此退出 `dfs` 前必须撤销标记 `board[r][c] = ch`。
- **提前 `return True` 时别忘恢复现场**：上面代码用 `found = True; break` 统一走最后的 `board[r][c] = ch`，既能立刻剪断剩余方向，又不破坏调用方传入的原始 `board`。

## 关联题
- [200. 岛屿数量](../12_Graphs/01_200_Number_Of_Islands.md)（同为网格四连通 DFS，但属于永久访问标记而非路径回溯）
- [208. 实现 Trie (前缀树)](../12_Graphs/04_208_Implement_Trie_Prefix_Tree.md)（进阶题「单词搜索 II」需要结合 Trie 与本题的网格回溯同时检索多个单词）
