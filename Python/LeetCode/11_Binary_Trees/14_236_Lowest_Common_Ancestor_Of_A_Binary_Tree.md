---
order: 63
id: 236
title: 二叉树的最近公共祖先
stage: 三、非线性结构与搜索
module: 11_Binary_Trees · 二叉树
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-tree/
tags:
  - hot100
---

# 236. 二叉树的最近公共祖先

- **链接**：[力扣 236](https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-tree/)
- **难度**：中等
- **标签**：`二叉树` `DFS` `后序遍历`

## 原题
给定一个二叉树, 找到该树中两个指定节点的最近公共祖先。

百度百科中最近公共祖先的定义为：“对于有根树 T 的两个节点 p、q，最近公共祖先表示为一个节点 x，满足 x 是 p、q 的祖先且 x 的深度尽可能大（**一个节点也可以是它自己的祖先**）。”

**示例 1：**
- 输入：`root = [3,5,1,6,2,0,8,null,null,7,4], p = 5, q = 1`
- 输出：`3`（节点 `5` 和节点 `1` 的最近公共祖先是节点 `3`）

**示例 2：**
- 输入：`root = [3,5,1,6,2,0,8,null,null,7,4], p = 5, q = 4`
- 输出：`5`（节点 `5` 和节点 `4` 的最近公共祖先是节点 `5`，因为一个节点也可以是它自己的祖先）

**示例 3：**
- 输入：`root = [1,2], p = 1, q = 2`
- 输出：`1`

**提示：**
- 树中节点数目在范围 `[2, 10^5]` 内。
- `-10^9 <= Node.val <= 10^9`
- 所有 `Node.val` 互不相同。
- `p != q`
- `p` 和 `q` 均存在于给定的二叉树中。

## 题意提炼
在普通二叉树中求两个**保证存在且不同**的节点 `p`、`q` 的深度最大的公共祖先（允许节点本身为另一节点的祖先），目标时间 $O(n)$、额外空间仅递归栈 $O(h)$。

## 思路
### 1. 暴力 / 常规做法与瓶颈
先 DFS 遍历整棵树，用哈希表 `parent[child] = root` 记录每个节点的父节点；然后从 `p` 一路向上爬到根，把路径上的所有祖先存入 `visited` 集合；最后从 `q` 向上爬，遇到的第一个在 `visited` 中的节点就是最近公共祖先。
时间复杂度虽为 $O(n)$，但需要额外 $O(n)$ 的哈希表和集合来存储父指针与路径，代码也较为繁琐。

### 2. 核心切入点：后序遍历自底向上汇报
利用递归函数的清晰语义，直接自底向上一次遍历求解。定义 `lowestCommonAncestor(root, p, q)` 的返回值含义如下：
- 若以 `root` 为根的子树**同时包含** `p` 和 `q`，返回它们的**最近公共祖先**；
- 若子树**只包含** `p` 或 `q` 之一，返回被找到的那个节点；
- 若子树**都不包含**，返回 `None`。

据此可写出极简的分类讨论：
1. **终止条件**：若 `root is None`、`root is p` 或 `root is q`，直接返回 `root`。
   > **为什么遇到 `p`（或 `q`）可以直接返回，不必继续往下搜？**
   > 分两种情况讨论：如果 `q` 就在 `p` 的子树里，那么 `p` 本身就是 LCA，直接返回 `p` 恰好是正确答案；如果 `q` 在另一侧子树里，向上返回 `p` 正好向祖先汇报「我这侧找到了 `p`」，祖先拿到另一侧汇报的 `q` 后就会把自己判定为 LCA！
2. **后序汇总**：递归拿左右子树的汇报 `left` 和 `right`：
   - 若 `left` 和 `right` **均非空**：说明 `p`、`q` 分居 `root` 两侧，`root` 就是最近公共祖先，返回 `root`；
   - 否则返回非空的那一侧（`left or right`）：将已找到的 LCA 或单个目标节点继续向上透传；若均为空则返回 `None`。

### 3. 手动推演示例
在示例 1 的树 `[3, 5, 1, 6, 2, 0, 8, null, null, 7, 4]` 中，查找 `p = 6, q = 4`：
1. `root = 3` → 递归左子树 `5`；
2. `root = 5` → 递归左子树 `6`，命中 `root is p`，直接返回 `6`；
3. `root = 5` → 递归右子树 `2`：`2` 查左 `7` 返回 `None`，查右 `4` 命中 `q` 返回 `4`，故 `2` 向上返回 `4`；
4. 回到 `5`：`left = 6` 且 `right = 4` 均非空 → 判定 `5` 为最近公共祖先，向上返回 `5`；
5. 回到 `3`：递归右子树 `1`（查 `0`、`8` 均得 `None`），得到 `right = None`；`3` 执行 `left or right` 将 `5` 原样透传返回 ✅。

### 4. 对比存储父节点法与场景扩展
- **单次查询**：后序递归法无需额外哈希表，空间复杂度仅为树高 $O(h)$（平衡树为 $O(\log n)$），是面试标准最优解。
- **多组查询 / BST 变体**：若同一棵树需要回答 $Q$ 次 LCA 查询，可结合父指针预处理做**树上倍增**（单次查询 $O(\log n)$）；若树是**二叉搜索树（BST）**，直接比较 `root.val` 与 `p.val, q.val` 大小即可自顶向下 $O(1)$ 空间迭代求解。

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
    def lowestCommonAncestor(
        self, root: Optional[TreeNode], p: Optional[TreeNode], q: Optional[TreeNode]
    ) -> Optional[TreeNode]:
        if root is None or root is p or root is q:
            return root

        left = self.lowestCommonAncestor(root.left, p, q)
        right = self.lowestCommonAncestor(root.right, p, q)

        # p 和 q 分别位于当前节点的左右两侧，当前节点即为 LCA
        if left and right:
            return root
        # 否则返回非空的那一侧（透传已找到的 LCA 或单个节点）
        return left or right
```

- **时间复杂度**：$O(n)$，最坏情况下遍历二叉树的所有节点一次。
- **空间复杂度**：$O(h)$，递归调用栈深度为树的高度 $h$，最坏（链状树）为 $O(n)$。

## 易错点 & 边界
- **该写法强依赖「`p` 和 `q` 均存在于树中」的前提**：如果题目允许 `p` 或 `q` 不在树中，遇到 `root is p` 直接提前返回会把只存在一个节点的情况误判为 `p` 是 LCA，此时必须遍历完整棵树并用布尔标记确认两者都已找到。
- **节点比较用 `is`（引用相等）而非仅依赖 `val`**：虽然本题说明 `val` 互不相同，但按节点对象本身比较 `root is p or root is q` 语义更严谨，且在有重复值的变体题中依然正确。
- **祖先关系（如 `p` 是 `q` 的祖先）**：提前返回机制会自动在遇到 `p` 时截断并返回 `p`，另一侧返回 `None`，最终透传出的正是 `p`，天然兼容示例 2 的情况。

## 关联题
- [124. 二叉树中的最大路径和](15_124_Binary_Tree_Maximum_Path_Sum.md)（同样依赖后序遍历自底向上汇报左右子树状态）
- [160. 相交链表](../08_Linked_Lists/01_160_Intersection_Of_Two_Linked_Lists.md)（记录父指针后，寻找 LCA 本质上就是求两条从节点到根的链表交点）
