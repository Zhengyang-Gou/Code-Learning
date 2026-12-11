---
order: 60
id: 114
title: 二叉树展开为链表
stage: 三、非线性结构与搜索
module: 11_Binary_Trees · 二叉树
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/flatten-binary-tree-to-linked-list/
tags:
  - hot100
---

# 114. 二叉树展开为链表

- **链接**：[力扣 114](https://leetcode.cn/problems/flatten-binary-tree-to-linked-list/)
- **难度**：中等
- **标签**：`二叉树` `链表` `原地算法`

## 原题
给你二叉树的根结点 `root` ，请你将它展开为一个单链表：

- 展开后的单链表应该同样使用 `TreeNode` ，其中 `right` 子指针指向链表中下一个结点，而左子指针始终为 `null` 。
- 展开后的单链表应该与二叉树 **先序遍历** 顺序相同。

**示例 1：**
- 输入：`root = [1,2,5,3,4,null,6]`
- 输出：`[1,null,2,null,3,null,4,null,5,null,6]`

**示例 2：**
- 输入：`root = []`
- 输出：`[]`

**示例 3：**
- 输入：`root = [0]`
- 输出：`[0]`

**提示：**
- 树中结点数在范围 `[0, 2000]` 内
- `-100 <= Node.val <= 100`

**进阶**：你可以使用原地算法（$O(1)$ 额外空间）展开这棵树吗？

## 题意提炼
将一棵二叉树按**先序遍历（根 → 左 → 右）**顺序**原地**拉平成只有 `right` 指针相连的单链表（所有 `left` 置空），最优目标是时间 $O(n)$、额外空间 $O(1)$。

## 思路
### 1. 暴力做法与瓶颈
最直观的做法是先做一次完整先序遍历，把所有节点按顺序收集到列表 `nodes` 中，再线性遍历列表依次修改指针：`nodes[i].left = None`、`nodes[i].right = nodes[i + 1]`。虽然时间复杂度为 $O(n)$，但需要 $O(n)$ 额外数组（及递归栈）空间，无法满足进阶的 $O(1)$ 空间要求。

### 2. 核心切入点：寻找前驱节点，原地把左子树「插队」到右子树前
先序遍历的访问顺序是：`当前节点 curr → 左子树 → 右子树`。
要让左子树完整插入到 `curr` 与 `curr.right` 之间，只需解决一个问题：**原来的右子树 `curr.right` 应该挂到哪里？**

答案是：**挂到左子树中最右边的节点（前驱节点 `predecessor`）的 `right` 上！**
- 沿着 `pre = curr.left` 一路执行 `pre = pre.right` 直到 `pre.right is None`；
- 把原右子树接过去：`pre.right = curr.right`；
- 将整棵左子树移到右侧：`curr.right = curr.left`，并置空 `curr.left = None`；
- 指针向右前进一步：`curr = curr.right`。

> **关键不变量**：如果最右节点 `pre` 自己还有左子树怎么办？完全不影响！因为后续 `curr` 沿着右链走到 `pre` 时，同样会把 `pre` 的左子树插入到 `pre` 与 `pre.right`（即原 `curr.right`）之间。原右子树会被自动推迟到整个左子树真正的最后一个先序节点之后，从而严格维持全局先序顺序。

### 3. 手动推演示例
以 `root = [1, 2, 5, 3, 4, null, 6]` 为例：
1. `curr = 1`：`1.left = 2` 非空，沿 `2` 一路向右找到 `pre = 4`：
   - `4.right = 5`（连带 `5 -> 6`），`1.right = 2`，`1.left = None`；
   - `curr` 移至 `2`。
2. `curr = 2`：`2.left = 3` 非空，沿 `3` 一路向右找到 `pre = 3`：
   - `3.right = 4`（连带 `4 -> 5 -> 6`），`2.right = 3`，`2.left = None`；
   - `curr` 移至 `3`。
3. `curr = 3`：无左子树，直接移至 `4`。
4. `curr = 4`：无左子树，直接移至 `5`。
5. `curr = 5`：无左子树，直接移至 `6` → `None`，循环结束，得到 `1 -> 2 -> 3 -> 4 -> 5 -> 6` ✅。

### 4. 对比其他解法：反向先序遍历（`右 → 左 → 根`）
也可以按「右子树 → 左子树 → 根」的逆先序顺序递归，维护一个指针 `prev` 记录已展开链表的头节点，每访问一个节点就头插：`node.right = prev; node.left = None; prev = node`。该写法代码非常简短，但递归调用栈占用 $O(h)$ 空间；而**前驱节点迭代法**不依赖栈，空间严格为 $O(1)$，是面试最优解。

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
    def flatten(self, root: Optional[TreeNode]) -> None:
        curr = root
        while curr:
            if curr.left:
                # 找到左子树的最右节点（当前节点右子树的前驱）
                pre = curr.left
                while pre.right:
                    pre = pre.right
                # 将原右子树接到前驱节点后面，再把左子树整体移到右侧
                pre.right = curr.right
                curr.right = curr.left
                curr.left = None
            curr = curr.right
```

- **时间复杂度**：$O(n)$。每个节点作为 `curr` 最多访问 1 次；内层 `while` 寻找 `pre` 时走过的每一条右链边，在把 `curr.left` 置空后都不会再被外层回溯重走，因此每个节点最多被访问 2 次。
- **空间复杂度**：$O(1)$，仅使用 `curr` 和 `pre` 两个常数级指针，实现真正的原地展开。

## 易错点 & 边界
- **忘记将 `curr.left` 置空**：把左子树移到 `curr.right` 后必须执行 `curr.left = None`，否则树中仍残留旧的左指针引用，导致结果不符合链表要求（甚至触发判题死循环）。
- **指针修改顺序颠倒**：必须先执行 `pre.right = curr.right` 保存原右子树，再执行 `curr.right = curr.left`，否则原右子树会丢失。
- **空树或单节点树**：`root` 为 `None` 时 `while curr` 直接跳过；单节点或原本就只有右子树时无左子树分支，直接走完右链，均能安全处理。

## 关联题
- [94. 二叉树的中序遍历](01_94_Binary_Tree_Inorder_Traversal.md)（Morris 中序遍历同样利用「找左子树最右前驱节点」实现 $O(1)$ 空间）
- [226. 翻转二叉树](03_226_Invert_Binary_Tree.md)（经典的二叉树原地指针重构练习）
