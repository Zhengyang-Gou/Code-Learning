---
order: 57
id: 98
title: 验证二叉搜索树
stage: 三、非线性结构与搜索
module: 11_Binary_Trees · 二叉树
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/validate-binary-search-tree/
tags:
  - hot100
---

# 98. 验证二叉搜索树

- **链接**：[力扣 98](https://leetcode.cn/problems/validate-binary-search-tree/)
- **难度**：中等
- **标签**：`二叉搜索树` `深度优先搜索` `中序遍历`

## 原题
给你一个二叉树的根节点 `root` ，判断其是否是一个有效的二叉搜索树。

**有效** 二叉搜索树定义如下：
- 节点的左子树只包含 **严格小于** 当前节点的数。
- 节点的右子树只包含 **严格大于** 当前节点的数。
- 所有左子树和右子树自身必须也是二叉搜索树。

**示例 1：**
- 输入：`root = [2,1,3]`
- 输出：`true`

**示例 2：**
- 输入：`root = [5,1,4,null,null,3,6]`
- 输出：`false`
- 解释：根节点的值是 5 ，但是右子节点的值是 4 。

**提示：**
- 树中节点数目范围在 `[1, 10^4]` 内
- `-2^31 <= Node.val <= 2^31 - 1`

## 题意提炼
判定一棵二叉树是否满足**每个节点的整棵左子树所有值严格小于它、整棵右子树所有值严格大于它**；关键在于把祖先施加的**全局值域约束**沿树传递，目标时间复杂度 $O(n)$、空间复杂度 $O(h)$。

## 思路
### 1. 常见错误与暴力瓶颈
- **最高频错误**：只局部检查 `node.left.val < node.val < node.right.val`。这会漏判**跨层违例**——例如根为 `5`、右子为 `7`、`7` 的左子为 `3`：局部看 `3 < 7` 成立，但 `3` 位于 `5` 的右子树内，却小于 `5`，整棵树非法！
- **暴力正确做法**：对每个节点都遍历其整个左子树求最大值、遍历整个右子树求最小值再与当前节点比较，最坏（链状树）时间退化为 $O(n^2)$。

### 2. 核心切入点：自顶向下传递开区间上下界 `(low, high)`
每个节点合法与否，不仅取决于它的直接父节点，还取决于它**所有祖先**构成的联合约束。幸运的是，所有祖先约束的交集永远可以压缩成一个开区间 `(low, high)`：
- 根节点没有祖先约束，合法值域为 $(-\infty, +\infty)$；
- 访问节点 `node` 时，首先检查 `low < node.val < high`，不满足则立刻返回 `False`；
- 递归进入**左子树**时，左子树所有节点还必须严格小于 `node.val`，上界收紧为 `node.val`，新区间为 `(low, node.val)`；
- 递归进入**右子树**时，右子树所有节点还必须严格大于 `node.val`，下界收紧为 `node.val`，新区间为 `(node.val, high)`。

这样每个节点只访问一次，即可同时校验全部祖先的全局约束。

### 3. 手动推演示例
以典型跨层反例 `root = [5, 1, 7, null, null, 3, 6]`（`5` 的右子为 `7`，`7` 的左子为 `3`）为例：
1. 访问 `5`，区间 `(-inf, +inf)`：`-inf < 5 < +inf` ✓
2. 左子 `1`，区间 `(-inf, 5)`：`-inf < 1 < 5` ✓，左右子均为空，返回 `True`
3. 右子 `7`，区间 `(5, +inf)`：`5 < 7 < +inf` ✓
4. `7` 的左子 `3`，区间收紧为 `(5, 7)`：检查 `5 < 3 < 7` → **`3 <= 5` 违例**，返回 `False` ✅
5. 逻辑 `and` 短路回传，最终整棵树返回 `False`。

### 4. 对比另一种经典思路：中序遍历严格单调递增
BST 有一个等价充要性质：**中序遍历（左 → 根 → 右）得到的节点值序列必须严格递增**。
- 无需把中序结果存成数组，只需在遍历时维护上一个访问的值 `prev = float("-inf")`；
- 每访问一个节点，检查 `node.val > prev`：若不成立直接返回 `False`，否则更新 `prev = node.val`。
- 两种方法同为 $O(n)$ 时间、$O(h)$ 空间：**上下界递归法**纯函数无外部可变状态、直击定义本质；**中序遍历法**则可直接迁移到 [230. 二叉搜索树中第 K 小的元素](09_230_Kth_Smallest_Element_In_A_BST.md) 等有序性问题。

## 代码实现（Python）
```python
from __future__ import annotations

from typing import Optional

# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right


class Solution:
    def isValidBST(self, root: Optional[TreeNode]) -> bool:
        def dfs(node: Optional[TreeNode], low: float, high: float) -> bool:
            if not node:
                return True
            if not (low < node.val < high):
                return False
            return dfs(node.left, low, node.val) and dfs(node.right, node.val, high)

        return dfs(root, float("-inf"), float("inf"))
```

- **时间复杂度**：$O(n)$，每个节点至多被访问一次。
- **空间复杂度**：$O(h)$，$h$ 为二叉树高度，即递归调用栈的最大深度；最坏情况下退化为链表，空间复杂度为 $O(n)$。

## 易错点 & 边界
- **节点值边界达到 32 位整型极值**：题目范围包含 `-2^31` 和 `2^31 - 1`（例如单节点 `[2147483647]` 是合法 BST），初始上下界绝不能写成 `-2**31` / `2**31 - 1`，否则会把极值节点误判为非法；Python 中使用 `float("-inf")` 和 `float("inf")` 最稳妥。
- **严格不等号不能含等号**：有效 BST 不允许相同值（如 `[2, 2, 2]` 必须返回 `False`），因此上下界校验必须是 `low < node.val < high`（中序遍历法必须判断 `node.val <= prev` 时返回 `False`）。
- **只比父子节点会漏判跨层违例**：务必记住 BST 约束的是「整棵子树」而非仅仅直接左右孩子。

## 关联题
- [94. 二叉树的中序遍历](01_94_Binary_Tree_Inorder_Traversal.md)（掌握中序遍历模板，理解 BST 与严格升序序列的等价关系）
- [230. 二叉搜索树中第 K 小的元素](09_230_Kth_Smallest_Element_In_A_BST.md)（同样利用 BST 中序遍历严格递增的核心性质）
