---
order: 53
id: 101
title: 对称二叉树
stage: 三、非线性结构与搜索
module: 11_Binary_Trees · 二叉树
difficulty: 简单
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/symmetric-tree/
tags:
  - hot100
---

# 101. 对称二叉树

- **链接**：[力扣 101](https://leetcode.cn/problems/symmetric-tree/)
- **难度**：简单
- **标签**：`二叉树` `DFS` `BFS`

## 原题
给你一个二叉树的根节点 `root` ，检查它是否轴对称。

**示例 1：**
- 输入：`root = [1,2,2,3,4,4,3]`
- 输出：`true`

**示例 2：**
- 输入：`root = [1,2,2,null,3,null,3]`
- 输出：`false`

**提示：**
- 树中节点数目在范围 `[1, 1000]` 内
- `-100 <= Node.val <= 100`

**进阶**：你可以运用递归和迭代两种方法解决这个问题吗？

## 题意提炼
判断一棵二叉树沿根节点中轴线左右翻转后，**节点值与树形结构**是否都与自身完全一致；要求时间复杂度 $O(n)$，空间复杂度 $O(h)$（递归）或 $O(n)$（队列迭代）。

## 思路
### 1. 常见误区与暴力做法
- **误区：中序遍历判回文**。很多人直觉认为轴对称树的中序遍历必为回文，反之亦然，但这是**错误的**！例如 `[1, 2, 2, 2, null, 2]` 的中序遍历是 `[2, 2, 1, 2, 2]`（回文），但它的左右子树形态完全不对称。
- **暴力做法**：先深拷贝整棵树并用 [226. 翻转二叉树](03_226_Invert_Binary_Tree.md) 翻转副本，再逐节点对比原树与副本。虽然正确，但需要额外分配 $O(n)$ 的树节点内存且多遍历一遍。

### 2. 核心切入点：双指针同步镜像递归
整棵树轴对称，等价于**根节点的左子树和右子树互为镜像**。因此可以把单树问题转化为双树问题，定义 `is_mirror(p, q)` 判断两棵子树 `p` 和 `q` 是否互为镜像：
1. 若 `p` 与 `q` 同时为空：两者结构一致，返回 `True`；
2. 若只有一个为空，或两者值不等（`p.val != q.val`）：结构或数值不匹配，立即返回 `False`；
3. 否则递归检验它们的**外侧孩子**与**内侧孩子**是否也互为镜像：

$$\text{is\_mirror}(p, q) \iff (p.\text{val} == q.\text{val}) \land \text{is\_mirror}(p.\text{left},\ q.\text{right}) \land \text{is\_mirror}(p.\text{right},\ q.\text{left})$$

只需从 `is_mirror(root.left, root.right)` 启动，一对对镜像节点同步推进，一旦发现不对称立刻短路返回。

### 3. 手动推演示例
以 `root = [1, 2, 2, 3, 4, 4, 3]` 为例：
1. 入口调用 `is_mirror(2_L, 2_R)`：值相等（`2 == 2`），拆分为外侧与内侧两对
2. 检查外侧 `is_mirror(3_L, 3_R)`：值相等（`3 == 3`），继续检查 `(None, None)` 与 `(None, None)` → 返回 `True`
3. 检查内侧 `is_mirror(4_L, 4_R)`：值相等（`4 == 4`），左右孩子均为空 → 返回 `True`
4. 合并 `True and True` → 最终返回 `True` ✅

再看反例 `root = [1, 2, 2, null, 3, null, 3]`：
- `is_mirror(2_L, 2_R)` 校验外侧时调用 `is_mirror(2_L.left=None, 2_R.right=3)` → 一空一非空，直接短路返回 `False` ✅

### 4. 进阶做法：BFS 队列迭代实现
要改成迭代法，只需用队列 `deque` 显式存放待校验的节点对：
- 初始入队 `(root.left, root.right)`；
- 循环每次弹出两个节点 `p, q`：
  - 若 `p is None and q is None`：这对空节点匹配成功，`continue` 检查队列中剩余节点对；
  - 若单空或 `p.val != q.val`：直接返回 `False`；
  - 按镜像配对将 `(p.left, q.right)` 与 `(p.right, q.left)` 依次入队。
- 队列清空仍未返回 `False` 即返回 `True`。时间复杂度同样为 $O(n)$，空间复杂度为 $O(n)$。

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
    def isSymmetric(self, root: Optional[TreeNode]) -> bool:
        if root is None:
            return True

        def is_mirror(p: Optional[TreeNode], q: Optional[TreeNode]) -> bool:
            if p is None and q is None:
                return True
            if p is None or q is None or p.val != q.val:
                return False
            return is_mirror(p.left, q.right) and is_mirror(p.right, q.left)

        return is_mirror(root.left, root.right)
```

- **时间复杂度**：$O(n)$，树中每对镜像位置的节点最多各被访问一次。
- **空间复杂度**：$O(h)$，取决于递归调用栈深度（平衡树为 $O(\log n)$，最坏退化为单链时为 $O(n)$）。

## 易错点 & 边界
- **误把「子树各自对称」当成充要条件**：如 `[1, 2, 2, 3, 4, 4, 3]` 的左子树 `[2, 3, 4]` 本身并不对称，但整棵树是轴对称的；切勿写成 `isSymmetric(root.left) and isSymmetric(root.right)`，必须跨子树成对比较 `(p.left, q.right)` 与 `(p.right, q.left)`。
- **空节点判断顺序不可颠倒**：必须先处理「双空返回 `True`」，再处理「单空返回 `False`」，最后才能安全访问 `p.val != q.val`，避免空指针异常。
- **迭代法遇到双空节点要 `continue` 而非 `return True`**：一对节点均为空只说明当前分支对称，队列中可能还有其他不对称的分支尚未检查，提前 `return True` 会漏判。

## 关联题
- [226. 翻转二叉树](03_226_Invert_Binary_Tree.md)（翻转与轴对称互为镜像概念，理解两者能打通树的结构递归思维）
- [102. 二叉树的层序遍历](06_102_Binary_Tree_Level_Order_Traversal.md)（本题进阶的队列迭代解法正是按镜像顺序成对入队的 BFS 变体）
