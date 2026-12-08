---
order: 55
id: 102
title: 二叉树的层序遍历
stage: 三、非线性结构与搜索
module: 11_Binary_Trees · 二叉树
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/binary-tree-level-order-traversal/
tags:
  - hot100
---

# 102. 二叉树的层序遍历

- **链接**：[力扣 102](https://leetcode.cn/problems/binary-tree-level-order-traversal/)
- **难度**：中等
- **标签**：`二叉树` `广度优先搜索` `队列`

## 原题
给你二叉树的根节点 `root` ，返回其节点值的 **层序遍历** 。（即逐层地，从左到右访问所有节点）。

**示例 1：**
- 输入：`root = [3,9,20,null,null,15,7]`
- 输出：`[[3],[9,20],[15,7]]`

**示例 2：**
- 输入：`root = [1]`
- 输出：`[[1]]`

**示例 3：**
- 输入：`root = []`
- 输出：`[]`

**提示：**
- 树中节点数目在范围 `[0, 2000]` 内
- `-1000 <= Node.val <= 1000`

## 题意提炼
按深度从浅到深、同层从左到右将二叉树所有节点的值分组输出为二维数组；核心在于**清晰界定每一层的起止边界**，目标时间复杂度 $O(n)$、空间复杂度 $O(n)$。

## 思路
### 1. 暴力做法与瓶颈
若只用普通队列做常规 BFS（循环弹出队首并把子节点入队），队列里会同时混杂「当前层剩余节点」与「下一层新入队节点」，无法直接区分层级。若给每个节点额外绑定 `(node, depth)` 二元组或插入哨兵标记 `None` 来分层，会增加不必要的元组分配或分支判断。

### 2. 核心切入点：每轮开始前用 `len(queue)` 锁定当前层边界
利用队列先进先出（FIFO）的天然单调性，可以建立一个简洁的**循环不变量**：
> **每当外层 `while queue:` 新一轮开始时，队列中恰好且仅包含当前一整层的全部节点（按从左到右排列）。**

基于这一不变量，分层操作只需两步：
1. 进入新一轮时，立刻取当前队列长度 `level_size = len(queue)`，锁定本层需要处理的节点个数；
2. 内层循环严格执行 `level_size` 次：
   - 弹出队首节点 `node`，将其值追加到本层列表 `level`；
   - 若 `node.left` 非空则入队，若 `node.right` 非空则入队（新入队的节点属于下一层，不会干扰本轮已锁定的 `level_size`）。
3. 内层循环结束时，本层节点全部出队，队列里剩下的恰好是完整的下一层，将 `level` 加入结果集 `res`。

### 3. 手动推演示例
以 `root = [3, 9, 20, null, null, 15, 7]` 为例：
1. 初始：`queue = [3]`，`res = []`
2. 第 1 轮：`level_size = 1`
   - 弹出 `3`，入队 `9, 20` → `level = [3]`
   - `res = [[3]]`，`queue = [9, 20]`
3. 第 2 轮：`level_size = 2`
   - 弹出 `9`（无子节点）
   - 弹出 `20`，入队 `15, 7`
   - `level = [9, 20]` → `res = [[3], [9, 20]]`，`queue = [15, 7]`
4. 第 3 轮：`level_size = 2`
   - 弹出 `15`（无子节点），弹出 `7`（无子节点）
   - `level = [15, 7]` → `res = [[3], [9, 20], [15, 7]]`，`queue = []`
5. 队列为空，返回 `[[3], [9, 20], [15, 7]]` ✅

### 4. 对比另一种思路：DFS 前序遍历 + `depth` 参数
也可以用 DFS 递归函数 `dfs(node, depth)` 实现：当 `depth == len(res)` 时说明首次到达该层，先执行 `res.append([])`，再把 `node.val` 追加到 `res[depth]`，最后依次递归左、右子树。
- 两者时间复杂度同为 $O(n)$；
- BFS 空间复杂度取决于树的最大宽度 $O(w)$（满二叉树最底层约 $n / 2$），DFS 空间复杂度取决于树高 $O(h)$（平衡树为 $O(\log n)$，链状退化树为 $O(n)$）；
- 但 **BFS 按层快照模板**更直观且能直接迁移到右视图、多源 BFS 最短路等高频题，是面试首选解法。

## 代码实现（Python）
```python
from __future__ import annotations

from collections import deque
from typing import Optional

# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right


class Solution:
    def levelOrder(self, root: Optional[TreeNode]) -> list[list[int]]:
        if not root:
            return []

        res: list[list[int]] = []
        queue: deque[TreeNode] = deque([root])

        while queue:
            level: list[int] = []
            # 提前锁定本层节点数，避免把下一层新入队的节点混入当前层
            for _ in range(len(queue)):
                node = queue.popleft()
                level.append(node.val)
                if node.left:
                    queue.append(node.left)
                if node.right:
                    queue.append(node.right)
            res.append(level)

        return res
```

- **时间复杂度**：$O(n)$，每个节点恰好入队和出队一次。
- **空间复杂度**：$O(n)$，队列最多同时存储某一层的全部节点，满二叉树最底层可达 $\lceil n / 2 \rceil$ 个节点。

## 易错点 & 边界
- **空树特判**：当 `root` 为 `None` 时必须直接返回 `[]`；如果把 `None` 放进 `deque([root])`，进入循环后访问 `node.val` 会触发 `AttributeError`。
- **务必使用 `collections.deque` 而非普通 `list`**：`deque.popleft()` 是 $O(1)$，而 `list.pop(0)` 是 $O(n)$，在宽树场景下会导致整体时间复杂度退化。
- **内层循环次数必须固定**：Python 的 `for _ in range(len(queue)):` 只在进入内层循环前计算一次 `len(queue)`，安全可靠；切忌在内层误写成 `while queue:`，否则整棵树会被压扁成同一层。

## 关联题
- [199. 二叉树的右视图](10_199_Binary_Tree_Right_Side_View.md)（层序遍历的直接变体，每层仅保留最右侧节点）
- [994. 腐烂的橘子](../12_Graphs/02_994_Rotting_Oranges.md)（网格图多源 BFS，同样用 `len(queue)` 锁定每一轮扩散边界）
