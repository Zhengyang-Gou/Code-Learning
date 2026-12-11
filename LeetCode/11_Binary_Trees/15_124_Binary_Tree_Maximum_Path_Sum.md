---
order: 64
id: 124
title: 二叉树中的最大路径和
stage: 三、非线性结构与搜索
module: 11_Binary_Trees · 二叉树
difficulty: 困难
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/binary-tree-maximum-path-sum/
tags:
  - hot100
---

# 124. 二叉树中的最大路径和

- **链接**：[力扣 124](https://leetcode.cn/problems/binary-tree-maximum-path-sum/)
- **难度**：困难
- **标签**：`二叉树` `树形 DP` `DFS`

## 原题
二叉树中的 **路径** 被定义为一条节点序列，序列中每对相邻节点之间都存在一条边。同一个节点在一条路径序列中 **至多出现一次** 。该路径 **至少包含一个** 节点，且不一定经过根节点。

**路径和** 是路径中各节点值的总和。

给你一个二叉树的根节点 `root` ，返回其 **最大路径和** 。

**示例 1：**
- 输入：`root = [1,2,3]`
- 输出：`6`（最优路径是 `2 -> 1 -> 3` ，路径和为 `2 + 1 + 3 = 6`）

**示例 2：**
- 输入：`root = [-10,9,20,null,null,15,7]`
- 输出：`42`（最优路径是 `15 -> 20 -> 7` ，路径和为 `15 + 20 + 7 = 42`）

**提示：**
- 树中节点数目范围是 `[1, 3 * 10^4]`
- `-1000 <= Node.val <= 1000`

## 题意提炼
在节点值**可为负数**的二叉树中，找一条**至少包含 1 个节点、允许在某处拐弯但不能分叉**的简单路径，使其节点值之和最大，要求时间 $O(n)$、空间 $O(h)$。

## 思路
### 1. 暴力做法与瓶颈
二叉树中任意两个节点之间存在唯一简单路径，共有 $O(n^2)$ 对端点。若枚举每对端点并求最近公共祖先来累加路径和，总时间复杂度高达 $O(n^2)$ 甚至 $O(n^3)$，在 $n = 3 \times 10^4$ 的规模下必然超时。

### 2. 核心切入点：树形 DP——区分「拐点完整路径」与「单边向上贡献」
树上任意一条简单路径，都必然存在**唯一一个深度最浅的节点（最高点 / 拐点）`u`**。路径在 `u` 处可以同时向左、右两个孩子向下延伸，但在向 `u` 的父节点延伸时，**绝不能同时带走左右两条分支**（否则路径会出现三叉，不再合法）。

因此我们枚举每个节点 `u` 作为最高拐点，设计后序 DFS 函数 `max_gain(u)`，赋予它明确的双重职责：
1. **函数返回值（对父节点的单边最大贡献）**：从 `u` 出发、**只沿左或右一条分支向下走**所能获得的最大路径和。
   - 若某棵子树返回的贡献小于 `0`，带上它只会拉低总和，不如直接舍弃：`left_gain = max(max_gain(u.left), 0)`、`right_gain = max(max_gain(u.right), 0)`；
   - 向上返回给父节点的单边贡献为：`u.val + max(left_gain, right_gain)`。
2. **遍历副作用（更新全局最优解）**：以 `u` 为最高拐点、同时连接左右正贡献分支的完整路径和为：
   $$\text{path\_sum}(u) = u.\text{val} + \text{left\_gain} + \text{right\_gain}$$
   在后序位置实时更新 `ans = max(ans, path_sum(u))`。

### 3. 手动推演示例
以示例 2 `root = [-10, 9, 20, null, null, 15, 7]` 为例，初始 `ans = -inf`：
1. 叶节点 `9`：`left = 0, right = 0`，更新 `ans = max(-inf, 9) = 9`，向上返回单边贡献 `9`；
2. 叶节点 `15`：`left = 0, right = 0`，更新 `ans = max(9, 15) = 15`，向上返回 `15`；
3. 叶节点 `7`：`left = 0, right = 0`，更新 `ans = max(15, 7) = 15`，向上返回 `7`；
4. 节点 `20`：`left = 15, right = 7`，拐点路径和 `20 + 15 + 7 = 42` → 更新 `ans = 42`；向上**只能选较大单边**，返回 `20 + max(15, 7) = 35`；
5. 根节点 `-10`：`left = 9, right = 35`，拐点路径和 `-10 + 9 + 35 = 34 < 42`，`ans` 保持 `42`；返回 `25`。最终答案 **`42`** ✅。

### 4. 与同类题的统一范式及空间说明
本题与 [543. 二叉树的直径](05_543_Diameter_Of_Binary_Tree.md) 属于同一套「**后序树形 DP 双角色模板**」：内部用 `left + right + cur` 更新跨左右子树的全局答案，返回值只向上传递 `max(left, right) + cur` 的单链值。不同点在于本题存在负权节点，因而多了「负贡献与 `0` 取 `max` 剪枝」一步——这也与一维数组上的 [53. 最大子数组和](../01_Arrays/01_53_Maximum_Subarray.md) 一脉相承。空间上只需隐式递归栈 $O(h)$，无需额外 DP 数组。

## 代码实现（Python）
```python
from __future__ import annotations
from math import inf
from typing import Optional

# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val: int = 0, left: Optional[TreeNode] = None, right: Optional[TreeNode] = None):
#         self.val = val
#         self.left = left
#         self.right = right


class Solution:
    def maxPathSum(self, root: Optional[TreeNode]) -> int:
        ans = -inf

        def max_gain(node: Optional[TreeNode]) -> int:
            nonlocal ans
            if not node:
                return 0

            # 负贡献子树直接舍弃（取 0），不纳入路径
            left_gain = max(max_gain(node.left), 0)
            right_gain = max(max_gain(node.right), 0)

            # 1. 以当前节点为最高拐点，尝试更新全局最大路径和
            ans = max(ans, node.val + left_gain + right_gain)

            # 2. 向上返回给父节点时，只能选择左或右其中一条单边链
            return node.val + max(left_gain, right_gain)

        max_gain(root)
        return int(ans)
```

- **时间复杂度**：$O(n)$，每个节点仅在后序遍历中被访问一次，单次计算为 $O(1)$。
- **空间复杂度**：$O(h)$，递归调用栈深度为树的高度 $h$，最坏（链状树）为 $O(n)$。

## 易错点 & 边界
- **`ans` 绝对不能初始化为 `0`**：题目要求路径**至少包含一个节点**。当整棵树全为负数（例如 `[-3]`）时，正确答案为 `-3`；若 `ans` 初始化为 `0`，会错误返回 `0`。务必初始化为 `-inf`（或 `root.val`）。
- **混淆「更新答案」与「函数返回值」**：更新全局答案时允许同时加左右两边（`node.val + left_gain + right_gain`），但返回值**只能取单边**（`node.val + max(left_gain, right_gain)`），否则父节点再接上去就形成了不合法的「人字形」分叉路径。
- **不要把 `node.val` 也和 `0` 取 `max`**：`max(..., 0)` 只能作用在左右子树的贡献上；在计算拐点路径和与返回值时，当前节点 `node.val` 本身必须包含，否则路径会断开或变成空路径。

## 关联题
- [543. 二叉树的直径](05_543_Diameter_Of_Binary_Tree.md)（同源树形 DP 模板：后序拐点更新全局 + 单边向上汇报）
- [437. 路径总和 III](13_437_Path_Sum_III.md)（对比仅向下的前缀和路径计数与可拐弯的最大路径和）
- [53. 最大子数组和](../01_Arrays/01_53_Maximum_Subarray.md)（一维序列上的「负贡献截断归零」思想）
