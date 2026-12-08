---
order: 61
id: 105
title: 从前序与中序遍历序列构造二叉树
stage: 三、非线性结构与搜索
module: 11_Binary_Trees · 二叉树
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/construct-binary-tree-from-preorder-and-inorder-traversal/
tags:
  - hot100
---

# 105. 从前序与中序遍历序列构造二叉树

- **链接**：[力扣 105](https://leetcode.cn/problems/construct-binary-tree-from-preorder-and-inorder-traversal/)
- **难度**：中等
- **标签**：`二叉树` `分治` `哈希表`

## 原题
给定两个整数数组 `preorder` 和 `inorder` ，其中 `preorder` 是二叉树的 **先序遍历**， `inorder` 是同一棵树的 **中序遍历**，请构造二叉树并返回其根节点。

**示例 1：**
- 输入：`preorder = [3,9,20,15,7], inorder = [9,3,15,20,7]`
- 输出：`[3,9,20,null,null,15,7]`

**示例 2：**
- 输入：`preorder = [-1], inorder = [-1]`
- 输出：`[-1]`

**提示：**
- `1 <= preorder.length <= 3000`
- `inorder.length == preorder.length`
- `-3000 <= preorder[i], inorder[i] <= 3000`
- `preorder` 和 `inorder` 均 **无重复** 元素
- `inorder` 均出现在 `preorder`
- `preorder` **保证** 为二叉树的前序遍历序列
- `inorder` **保证** 为二叉树的中序遍历序列

## 题意提炼
已知一棵**节点值互不相同**的二叉树的前序遍历和中序遍历序列，还原出唯一的二叉树结构，目标时间复杂度 $O(n)$、空间复杂度 $O(n)$。

## 思路
### 1. 暴力做法与瓶颈
直接按定义递归：每次取 `preorder[0]` 作为根，用 `inorder.index(root_val)` 线性扫描找到根在中序中的下标，再用列表切片构造左右子数组传给下一层。
瓶颈有两处：当树退化为链状时，每层线性扫描 + 列表切片的开销均为 $O(n)$，导致总时间复杂度退化为 $O(n^2)$，切片产生的额外内存也达到 $O(n^2)$。

### 2. 核心切入点：前序定根、中序定大小 + 哈希表索引区间分治
对于任意一棵子树，它的前序和中序序列满足严格的块对应关系：
- **前序遍历**：`[ 根节点 | 左子树前序 (长度 left_size) | 右子树前序 ]`
- **中序遍历**：`[ 左子树中序 (长度 left_size) | 根节点 | 右子树中序 ]`

利用题目给出的**所有节点值互不相同**这一关键条件，先预处理哈希表 `index_map = {val: i for i, val in enumerate(inorder)}` 实现 $O(1)$ 查根，并用**闭区间下标**替代数组切片：
1. 定义 `build(pre_l, pre_r, in_l, in_r)` 构造对应区间的子树；
2. 若 `pre_l > pre_r`，区间为空，返回 `None`；
3. 当前根节点值为 `root_val = preorder[pre_l]`，在中序中的位置为 `in_root = index_map[root_val]`；
4. 计算左子树节点数：`left_size = in_root - in_l`；
5. 精确切分左右子树闭区间并递归：
   - 左子树：前序 `[pre_l + 1, pre_l + left_size]`，中序 `[in_l, in_root - 1]`；
   - 右子树：前序 `[pre_l + left_size + 1, pre_r]`，中序 `[in_root + 1, in_r]`。

### 3. 手动推演示例
以 `preorder = [3, 9, 20, 15, 7]`、`inorder = [9, 3, 15, 20, 7]` 为例，`index_map = {9: 0, 3: 1, 15: 2, 20: 3, 7: 4}`：
1. `build(0, 4, 0, 4)`：根 `3`，`in_root = 1`，`left_size = 1 - 0 = 1` → 左 `build(1, 1, 0, 0)`，右 `build(2, 4, 2, 4)`；
2. `build(1, 1, 0, 0)`：根 `9`，`in_root = 0`，`left_size = 0` → 左右均为空区间，返回叶节点 `9`；
3. `build(2, 4, 2, 4)`：根 `20`，`in_root = 3`，`left_size = 3 - 2 = 1` → 左 `build(3, 3, 2, 2)`，右 `build(4, 4, 4, 4)`；
4. `build(3, 3, 2, 2)` 返回叶节点 `15`，`build(4, 4, 4, 4)` 返回叶节点 `7`；
5. 逐层回溯组装出 `3 -> (左 9, 右 20 -> (左 15, 右 7))` ✅。

### 4. 空间 / 时间优化与替代写法
- **单指针简化递归**：因为递归顺序严格遵循「根 → 左 → 右」，恰好与 `preorder` 一致，所以可以用一个递增索引 `pre_idx` 依次消费 `preorder`，函数参数简化为 `build(in_l, in_r)`，减少边界计算出错概率。
- **迭代 + 栈写法**：维护一个栈存放「尚未确定右子树的节点」和指向 `inorder` 的指针 `in_idx`，一路向左压栈，栈顶等于 `inorder[in_idx]` 时持续弹栈并将新节点挂为最后一个弹出节点的右孩子。时间 $O(n)$、空间 $O(h)$（无需哈希表）。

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
    def buildTree(self, preorder: list[int], inorder: list[int]) -> Optional[TreeNode]:
        index_map = {val: i for i, val in enumerate(inorder)}

        def build(pre_l: int, pre_r: int, in_l: int, in_r: int) -> Optional[TreeNode]:
            if pre_l > pre_r:
                return None

            root_val = preorder[pre_l]
            in_root = index_map[root_val]
            left_size = in_root - in_l

            root = TreeNode(root_val)
            root.left = build(pre_l + 1, pre_l + left_size, in_l, in_root - 1)
            root.right = build(pre_l + left_size + 1, pre_r, in_root + 1, in_r)
            return root

        n = len(preorder)
        return build(0, n - 1, 0, n - 1)
```

- **时间复杂度**：$O(n)$，建立哈希表耗费 $O(n)$，每个节点递归创建一次且查表为 $O(1)$。
- **空间复杂度**：$O(n)$，哈希表占用 $O(n)$ 空间，递归调用栈占用 $O(h)$（最坏 $O(n)$）空间。

## 易错点 & 边界
- **混淆 `in_root` 与 `left_size`**：中序里根的下标 `in_root` 是全局下标，左子树节点数必须是相对长度 `left_size = in_root - in_l`，切忌直接用 `in_root` 去推算前序右边界。
- **前序区间起止错位**：左子树前序从 `pre_l + 1` 开始，长度为 `left_size`，因此右端点是 `pre_l + left_size`（闭区间包含两端），右子树前序紧接着从 `pre_l + left_size + 1` 开始。
- **为何前序 + 后序不能唯一建树**：只有结合中序遍历才能确定左右子树的精确分界；当某节点只有一个孩子时，前序与后序无法区分它是左孩子还是右孩子。

## 关联题
- [108. 将有序数组转换为二叉搜索树](07_108_Convert_Sorted_Array_To_Binary_Search_Tree.md)（同样用闭区间下标分治递归建树）
- [94. 二叉树的中序遍历](01_94_Binary_Tree_Inorder_Traversal.md)（理解中序序列与树结构的对应关系）
