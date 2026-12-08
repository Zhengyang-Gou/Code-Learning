---
order: 51
id: 104
title: 二叉树的最大深度
stage: 三、非线性结构与搜索
module: 11_Binary_Trees · 二叉树
difficulty: 简单
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/maximum-depth-of-binary-tree/
tags:
  - hot100
---

# 104. 二叉树的最大深度

- **链接**：[力扣 104](https://leetcode.cn/problems/maximum-depth-of-binary-tree/)
- **难度**：简单
- **标签**：`二叉树` `DFS` `BFS`

## 原题
给定一个二叉树 `root` ，返回其最大深度。

二叉树的 **最大深度** 是指从根节点到最远叶子节点的最长路径上的节点数。

**示例 1：**
- 输入：`root = [3,9,20,null,null,15,7]`
- 输出：`3`

**示例 2：**
- 输入：`root = [1,null,2]`
- 输出：`2`

**提示：**
- 树中节点的数量在 `[0, 10^4]` 区间内。
- `-100 <= Node.val <= 100`

## 题意提炼
计算二叉树从根节点到最远叶子节点路径上的**节点总数**（空树深度为 `0`），目标时间复杂度 $O(n)$，空间复杂度 $O(h)$（DFS）或 $O(w)$（BFS，$w$ 为树的最大宽度）。

## 思路
### 1. 直观想法与冗余开销
最朴素的直觉是找出所有「根到叶子」的路径并记录每条路径经过的节点列表，最后取最长路径的长度。但题目只要求深度数值而非具体路径，显式保存路径会带来无谓的拷贝与内存开销；借助二叉树天生的递归结构，只需自底向上传递一个整数即可。

### 2. 核心切入点：自底向上的分治（后序递归）
二叉树的最大深度满足天然的最优子结构：
- **基准情况**：空节点 `None` 不含任何节点，最大深度为 `0`；
- **状态转移**：以 `root` 为根的子树，其最远叶子要么落在左子树中，要么落在右子树中。因此整棵树的最大深度等于左右子树最大深度的较大值加上当前根节点本身（`+ 1`）：

$$\text{maxDepth}(\text{root}) = \max\big(\text{maxDepth}(\text{root.left}),\ \text{maxDepth}(\text{root.right})\big) + 1$$

每个节点只需要向左右孩子各询问一次「你的最大深度是多少」，汇总结果后再 `+ 1` 汇报给父节点，整棵树只需一次 DFS 即可完成计算。

### 3. 手动推演示例
以 `root = [3, 9, 20, null, null, 15, 7]` 为例，观察后序回溯的返回值：
1. 递归左子树 `9`：左右孩子均为 `None`（返回 `0`），故 `maxDepth(9) = max(0, 0) + 1 = 1`
2. 递归右子树 `20` 的左孩子 `15`：左右为空 → `maxDepth(15) = 1`
3. 递归右子树 `20` 的右孩子 `7`：左右为空 → `maxDepth(7) = 1`
4. 回溯到节点 `20`：`maxDepth(20) = max(1, 1) + 1 = 2`
5. 回溯到根节点 `3`：`maxDepth(3) = max(1, 2) + 1 = 3` → 返回 `3` ✅

### 4. 对比另一种解法：BFS 层序遍历
除了递归 DFS，还可以借助队列 `deque` 按层遍历：
- 初始将 `root` 入队，`depth = 0`；
- 每一轮先冻结当前层的节点数 `size = len(queue)`，连续弹出这 `size` 个节点，并将它们的非空左右孩子依次入队；
- 每处理完完整的一层，令 `depth += 1`，直到队列为空。

两种方法时间复杂度均为 $O(n)$，空间侧重点不同：
- **DFS 递归**：空间 $O(h)$，在平衡树上仅需 $O(\log n)$ 且代码只有 3 行，但极端单链树深度可达 $10^4$；
- **BFS 迭代**：空间 $O(w)$（满二叉树最底层可达 $n/2 = O(n)$），但完全不消耗系统调用栈，可避免深度过大时的栈溢出风险。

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
    def maxDepth(self, root: Optional[TreeNode]) -> int:
        if root is None:
            return 0
        left_depth = self.maxDepth(root.left)
        right_depth = self.maxDepth(root.right)
        return max(left_depth, right_depth) + 1
```

- **时间复杂度**：$O(n)$，每个节点恰好被访问一次。
- **空间复杂度**：$O(h)$，消耗在递归调用栈上（$h$ 为二叉树高度，平衡树为 $O(\log n)$，最坏退化为单链时为 $O(n)$）。

## 易错点 & 边界
- **区分「节点数」与「边数」**：本题最大深度按**节点数**计算，所以空树返回 `0`、单节点树返回 `1`；切勿与 [543. 二叉树的直径](05_543_Diameter_Of_Binary_Tree.md) 中按「边数」计数的定义混淆。
- **极端斜树的递归深度风险**：题目节点数上限为 $10^4$，若整棵树退化为一条单链，递归深度会达到 $10^4$（超出 Python 本地默认 1000 的递归上限）；在受限运行环境下应改用 BFS 队列或显式栈迭代。
- **BFS 写法切勿漏掉按层冻结长度**：若用队列实现，每层必须先用 `for _ in range(len(queue)):` 严格弹出当前层所有节点后再执行 `depth += 1`，否则每弹出一个节点就累加会误算成节点总数。

## 关联题
- [543. 二叉树的直径](05_543_Diameter_Of_Binary_Tree.md)（在求子树最大深度的后序递归中，顺带用 `left + right` 更新全局最大路径边数）
- [102. 二叉树的层序遍历](06_102_Binary_Tree_Level_Order_Traversal.md)（标准 BFS 按层遍历模板，直接对应本题的迭代解法）
