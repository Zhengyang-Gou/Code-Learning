---
order: 50
id: 94
title: 二叉树的中序遍历
stage: 三、非线性结构与搜索
module: 11_Binary_Trees · 二叉树
difficulty: 简单
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/binary-tree-inorder-traversal/
tags:
  - hot100
---

# 94. 二叉树的中序遍历

- **链接**：[力扣 94](https://leetcode.cn/problems/binary-tree-inorder-traversal/)
- **难度**：简单
- **标签**：`二叉树` `栈` `DFS`

## 原题
给定一个二叉树的根节点 `root` ，返回它的 **中序** 遍历。

**示例 1：**
- 输入：`root = [1,null,2,3]`
- 输出：`[1,3,2]`

**示例 2：**
- 输入：`root = []`
- 输出：`[]`

**示例 3：**
- 输入：`root = [1]`
- 输出：`[1]`

**提示：**
- 树中节点数目在范围 `[0, 100]` 内
- `-100 <= Node.val <= 100`

**进阶**：递归算法很简单，你可以通过迭代算法完成吗？

## 题意提炼
按「**左子树 → 根节点 → 右子树**」的顺序收集二叉树所有节点的值；要求时间复杂度 $O(n)$，空间复杂度 $O(h)$（$h$ 为树高），进阶需脱离系统递归栈、使用显式迭代完成。

## 思路
### 1. 常规做法与进阶挑战
递归写法几乎是定义的直译：先递归 `root.left`，再把 `root.val` 加入结果，最后递归 `root.right`。它非常简洁，但隐式依赖系统调用栈；当树极深或面试官明确要求迭代写法时，需要我们自己维护遍历状态。

### 2. 核心切入点：显式栈模拟「一路向左」的递归调用栈
中序遍历之所以比前序稍绕，是因为**「遇到节点的时机」和「访问输出节点的时机」分离**：
- 刚遇到一个节点时，不能立刻输出它的值，因为它的左子树还没遍历完，必须先把它**压栈暂存**，继续往左走；
- 只有当一路向左撞到空指针 `curr is None` 时，栈顶节点才是当前「左子树已全部处理完毕」的节点，此时将其**出栈并记录节点值**；
- 记录完当前节点后，再把指针转向它的右子树 `curr = node.right`，重复上述过程。

整个过程维持一个极简循环不变量：
> 栈中保存的始终是「**已路过、正在等待其左子树遍历完毕**」的祖先节点链；循环持续的条件为 `curr is not None or stack`。

### 3. 手动推演示例
以 `root = [1, null, 2, 3]`（`1` 的右孩子是 `2`，`2` 的左孩子是 `3`）为例，初始 `curr = 1, stack = [], res = []`：
1. `curr = 1` 非空，一路向左入栈：`stack = [1]`，`curr = 1.left = None`
2. 弹出栈顶 `1`，记录 `res = [1]`，转向右子树：`curr = 1.right = 2`
3. `curr = 2` 非空，一路向左入栈：`stack = [2, 3]`，`curr = 3.left = None`
4. 弹出栈顶 `3`，记录 `res = [1, 3]`，转向右子树：`curr = 3.right = None`
5. 弹出栈顶 `2`，记录 `res = [1, 3, 2]`，转向右子树：`curr = 2.right = None`
6. 此时 `curr` 为空且 `stack` 为空，循环结束，返回 `[1, 3, 2]` ✅

### 4. 空间优化：Morris 遍历（$O(1)$ 额外空间）
如果想进一步省去 $O(h)$ 的显式栈，可以使用 **Morris 遍历**：
- 若当前节点 `curr` 没有左子树，直接记录 `curr.val` 并走 `curr = curr.right`；
- 若 `curr` 有左子树，先找到左子树最右节点 `predecessor`（即 `curr` 的中序前驱）：
  - 若 `predecessor.right is None`，说明是第一次来到 `curr`，令 `predecessor.right = curr` 建立临时回溯线索，然后 `curr = curr.left`；
  - 若 `predecessor.right == curr`，说明左子树已遍历完毕，断开线索 `predecessor.right = None` 恢复原树，记录 `curr.val`，然后 `curr = curr.right`。

Morris 遍历时间复杂度仍为 $O(n)$（每条边最多经过两次），额外空间降至 $O(1)$，但会临时修改树指针，工程与面试中仍以**显式栈迭代法**为最稳妥的标准解。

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
    def inorderTraversal(self, root: Optional[TreeNode]) -> list[int]:
        res: list[int] = []
        stack: list[TreeNode] = []
        curr = root

        while curr is not None or stack:
            while curr is not None:
                stack.append(curr)
                curr = curr.left

            node = stack.pop()
            res.append(node.val)
            curr = node.right

        return res
```

- **时间复杂度**：$O(n)$，每个节点恰好入栈一次、出栈一次。
- **空间复杂度**：$O(h)$，显式栈最多同时存储从根到当前节点路径上的节点（最坏退化为单链时 $O(n)$，平衡树时 $O(\log n)$）。

## 易错点 & 边界
- **外层循环条件必须是 `curr is not None or stack`**：如果只写 `while stack:`，初始栈为空根本进不去循环，而且在根节点弹出转向右子树时栈恰好为空也会提前退出；如果只写 `while curr:`，走到最左叶子后会直接终止。
- **入栈时机与输出时机勿混淆**：在 `while curr:` 内入栈时就把 `curr.val` 加入 `res` 是**前序遍历**；中序遍历必须在 `stack.pop()` 之后才收集节点值。
- **空树与单节点树**：当 `root = None` 时，`curr` 为空且 `stack` 为空，直接跳过循环返回 `[]`，无需额外特判。

## 关联题
- [98. 验证二叉搜索树](08_98_Validate_Binary_Search_Tree.md)（BST 的中序遍历结果严格递增，可直接套用本题迭代框架校验）
- [230. 二叉搜索树中第 K 小的元素](09_230_Kth_Smallest_Element_In_A_BST.md)（在迭代中序遍历出栈计数到第 `k` 个即可提前返回）
