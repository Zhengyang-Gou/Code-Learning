---
order: 52
id: 226
title: 翻转二叉树
stage: 三、非线性结构与搜索
module: 11_Binary_Trees · 二叉树
difficulty: 简单
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/invert-binary-tree/
tags:
  - hot100
---

# 226. 翻转二叉树

- **链接**：[力扣 226](https://leetcode.cn/problems/invert-binary-tree/)
- **难度**：简单
- **标签**：`二叉树` `DFS` `BFS`

## 原题
给你一棵二叉树的根节点 `root` ，翻转这棵二叉树，并返回其根节点。

**示例 1：**
- 输入：`root = [4,2,7,1,3,6,9]`
- 输出：`[4,7,2,9,6,3,1]`

**示例 2：**
- 输入：`root = [2,1,3]`
- 输出：`[2,3,1]`

**示例 3：**
- 输入：`root = []`
- 输出：`[]`

**提示：**
- 树中节点数目范围在 `[0, 100]` 内
- `-100 <= Node.val <= 100`

## 题意提炼
原地将二叉树左右镜像翻转（使**每个节点的左右子树互换**）并返回原根节点；要求时间复杂度 $O(n)$，空间复杂度 $O(h)$（递归栈）。

## 思路
### 1. 直观想法与冗余开销
如果试图按层序把每一层节点值存到数组里反转，再重新构造一棵新树，不仅需要额外申请 $O(n)$ 的节点空间，还要处理大量缺失节点对应的 `None` 占位。事实上，整棵树的镜像翻转可以直接拆解为**对每一个节点原地交换其 `left` 和 `right` 指针**，无需新建任何节点。

### 2. 核心切入点：递归子问题拆解（前序 / 后序均可）
要翻转以 `root` 为根的整棵二叉树，只需完成两个动作：
1. **交换当前节点的左右孩子**：`root.left, root.right = root.right, root.left`；
2. **递归翻转左右两棵子树**：分别调用 `invertTree(root.left)` 和 `invertTree(root.right)`。

无论选择**前序**（先交换当前节点指针，再向下递归翻转子树）还是**后序**（先递归把两棵子树各自翻好，再交换当前节点的左右指针），最终每个节点都恰好被交换一次，结果完全等价。

### 3. 手动推演示例
以 `root = [4, 2, 7, 1, 3, 6, 9]` 为例（前序自顶向下）：
1. 访问根节点 `4`：交换左右孩子 `2` 和 `7` → `4` 的左右变为 `(7, 2)`
2. 递归进入左孩子 `7`：交换 `6` 和 `9` → `7` 的左右变为 `(9, 6)`
3. 递归进入叶子 `9` 和 `6`：交换 `None` 与 `None` 无变化，直接返回
4. 递归进入右孩子 `2`：交换 `1` 和 `3` → `2` 的左右变为 `(3, 1)`
5. 递归进入叶子 `3` 和 `1`：均为叶子，直接返回
6. 返回根节点 `4`，此时整棵树层序为 `[4, 7, 2, 9, 6, 3, 1]` ✅

### 4. 迭代写法对比与「中序遍历陷阱」
- **BFS 迭代写法**：用队列从 `root` 出发，每次弹出一个节点 `node`，立刻执行 `node.left, node.right = node.right, node.left`，再把非空的 `node.left`、`node.right` 入队。时间 $O(n)$，空间 $O(w)$，适合避免深递归。
- **为什么常规中序遍历会翻错**：如果写成「先翻转 `root.left` → 交换 `root.left` 与 `root.right` → 再翻转 `root.right`」，交换之后**原先已翻转的左子树跑到了 `root.right`**，第三步会把它再翻一次恢复原样，而原先的右子树全程没被翻转！因此翻转操作应固定采用**前序、后序或 BFS**。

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
    def invertTree(self, root: Optional[TreeNode]) -> Optional[TreeNode]:
        if root is None:
            return None

        root.left, root.right = root.right, root.left
        self.invertTree(root.left)
        self.invertTree(root.right)
        return root
```

- **时间复杂度**：$O(n)$，每个节点恰好被访问并交换一次左右指针。
- **空间复杂度**：$O(h)$，取决于递归调用栈深度（平衡树为 $O(\log n)$，最坏退化为单链时为 $O(n)$）。

## 易错点 & 边界
- **串行赋值覆盖原引用**：若采用后序思路写成两行：
  `root.left = self.invertTree(root.right)`
  `root.right = self.invertTree(root.left)`
  第一行已经把 `root.left` 覆盖成了翻转后的右子树，第二行再读 `root.left` 就彻底错了！必须先用临时变量接住，或像上面一样使用 Python 元组解包同步交换。
- **中序遍历误翻两次**：若强行在中序位置交换左右子树，交换后第二次递归必须继续传 `root.left`（它是原先未翻转的右子树），极易写错，实战中直接避开中序写法。
- **空树与单侧缺孩子**：`root is None` 直接返回 `None`；当节点仅有一侧子树时（如 `left = 2, right = None`），直接交换后变为 `left = None, right = 2`，无需对子节点判空。

## 关联题
- [101. 对称二叉树](04_101_Symmetric_Tree.md)（判断一棵树是否与其自身翻转后的形态完全相同）
- [114. 二叉树展开为链表](11_114_Flatten_Binary_Tree_To_Linked_List.md)（同样要求在遍历过程中原地重排二叉树的左右指针）
