---
order: 54
id: 543
title: 二叉树的直径
stage: 三、非线性结构与搜索
module: 11_Binary_Trees · 二叉树
difficulty: 简单
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/diameter-of-binary-tree/
tags:
  - hot100
---

# 543. 二叉树的直径

- **链接**：[力扣 543](https://leetcode.cn/problems/diameter-of-binary-tree/)
- **难度**：简单
- **标签**：`二叉树` `DFS` `树形 DP`

## 原题
给你一棵二叉树的根节点，返回该树的 **直径** 。

二叉树的 **直径** 是指树中任意两个节点之间最长路径的 **长度** 。这条路径可能经过也可能不经过根节点 `root` 。

两节点之间路径的 **长度** 由它们之间边数表示。

**示例 1：**
- 输入：`root = [1,2,3,4,5]`
- 输出：`3`（取路径 `[4,2,1,3]` 或 `[5,2,1,3]` 的长度）

**示例 2：**
- 输入：`root = [1,2]`
- 输出：`1`

**提示：**
- 树中节点数目在范围 `[1, 10^4]` 内
- `-100 <= Node.val <= 100`

## 题意提炼
求二叉树中任意两节点间最长简单路径的**边数**（路径可以不经过整棵树的根节点），目标时间复杂度 $O(n)$，空间复杂度 $O(h)$。

## 思路
### 1. 暴力做法与瓶颈
树上任意一条路径都一定经过某一个「最高节点（拐点）`u`」。如果枚举每个节点 `u`，分别调用一次求最大深度的函数计算 `depth(u.left) + depth(u.right)` 并取最大值，那么深层子树的高度会被上层祖先反复重复计算，最坏情况下（如偏斜树）时间复杂度退化为 $O(n^2)$。

### 2. 核心切入点：后序遍历一次完成「返回单链深度」与「更新拐点直径」
我们在 [104. 二叉树的最大深度](02_104_Maximum_Depth_Of_Binary_Tree.md) 中已经知道，单次后序 DFS 就能自底向上算出所有子树的最大深度。本题只需在这个递归函数里**同步维护两件事**：
- 设 `L = dfs(u.left)`、`R = dfs(u.right)` 分别为左右子树的最大深度（节点数，恰好等于从 `u` 分别向左、向右延伸到底的最长**边数**）；
- **更新全局答案（经过 `u` 拐弯的完整路径）**：以 `u` 为最高拐点的最长路径边数为 `L + R`，用它刷新全局最大值：

$$\text{ans} = \max(\text{ans},\ L + R)$$

- **向上返回值（供父节点拼接的单侧链）**：路径进入父节点时不能分叉，因此只能从左右子树中挑更深的那一条继续向上延伸：

$$\text{dfs}(u) = \max(L, R) + 1$$

每个节点只访问一次，既算清了子树高度，又穷尽了所有可能作为拐点的最长路径，时间复杂度直接降为 $O(n)$。

### 3. 手动推演示例
以 `root = [1, 2, 3, 4, 5]` 为例（初始 `ans = 0`）：
1. 叶子 `4`：`L = 0, R = 0` → `ans = max(0, 0) = 0`，向上返回 `1`
2. 叶子 `5`：`L = 0, R = 0` → `ans = max(0, 0) = 0`，向上返回 `1`
3. 节点 `2`：`L = 1, R = 1` → 拐点路径 `1 + 1 = 2`，`ans = 2`，向上返回 `max(1, 1) + 1 = 2`
4. 叶子 `3`：`L = 0, R = 0` → 拐点路径 `0`，`ans = 2`，向上返回 `1`
5. 根节点 `1`：`L = 2, R = 1` → 拐点路径 `2 + 1 = 3`，`ans = 3`，向上返回 `max(2, 1) + 1 = 3`
6. 遍历结束，返回 `ans = 3` ✅

### 4. 举一反三：树形路径 DP 通用范式
本题虽然标为简单，却是树形 DP 最经典的入门模板，核心思想在于**「返回值」与「答案更新」分离**：
- **函数返回值**：从当前节点向下延伸的**单链最优值**，保证父节点可以合法接续；
- **全局更新值**：在当前节点把左右两条单链拼成倒 V 形拐弯路径，捕获「**不必经过整棵树根节点**」的最优解。

后续困难题 [124. 二叉树中的最大路径和](15_124_Binary_Tree_Maximum_Path_Sum.md) 完全复用这一套后序框架，只需把边数换成带正负权的节点值之和即可。

## 代码实现（Python）
```python
from __future__ import annotations
from typing import Optional

# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val: int = 0, left: Optional[TreeNode] = None, right: Optional[TreeNode] = None):
#         self.val = val
#         self.left = left
#         self.right = right


class Solution:
    def diameterOfBinaryTree(self, root: Optional[TreeNode]) -> int:
        ans = 0

        def dfs(node: Optional[TreeNode]) -> int:
            nonlocal ans
            if node is None:
                return 0

            left_depth = dfs(node.left)
            right_depth = dfs(node.right)
            # 经过当前节点拐弯的路径边数为 left_depth + right_depth
            ans = max(ans, left_depth + right_depth)
            # 向上只返回更长的那一侧单链深度
            return max(left_depth, right_depth) + 1

        dfs(root)
        return ans
```

- **时间复杂度**：$O(n)$，每个节点恰好在后序遍历中被访问一次。
- **空间复杂度**：$O(h)$，消耗在递归调用栈上（平衡树为 $O(\log n)$，最坏退化为单链时为 $O(n)$）。

## 易错点 & 边界
- **最长路径不一定经过根节点**：例如根节点没有右子树，而左子树是一棵深度很大的满二叉树，直径完全藏在左子树内部；因此必须在**每个节点**都执行 `ans = max(ans, left_depth + right_depth)`，绝不能只在根节点算一次。
- **直径计的是「边数」而非「节点数」**：当空节点返回 `0`、叶子节点返回 `1` 时，子树深度数值恰好等于从父节点往下伸出的边数，因此拐点路径长度直接是 `left_depth + right_depth`；若误写成 `+ 1`，算出来的是路径节点数，会比正确答案多 `1`。
- **单节点树边界（`root = [1]`）**：左右深度均为 `0`，`ans` 保持 `0` 并返回 `0`（单节点无边，直径为 `0`），逻辑自然覆盖。

## 关联题
- [104. 二叉树的最大深度](02_104_Maximum_Depth_Of_Binary_Tree.md)（本题的后序递归骨架直接建立在计算子树最大深度之上）
- [124. 二叉树中的最大路径和](15_124_Binary_Tree_Maximum_Path_Sum.md)（同款树形路径 DP 范式的困难进阶题，引入节点权值与负贡献截断）
