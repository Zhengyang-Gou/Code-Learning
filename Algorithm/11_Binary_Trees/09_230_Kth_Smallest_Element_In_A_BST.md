---
order: 58
id: 230
title: 二叉搜索树中第 K 小的元素
stage: 三、非线性结构与搜索
module: 11_Binary_Trees · 二叉树
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/kth-smallest-element-in-a-bst/
tags:
  - hot100
---

# 230. 二叉搜索树中第 K 小的元素

- **链接**：[力扣 230](https://leetcode.cn/problems/kth-smallest-element-in-a-bst/)
- **难度**：中等
- **标签**：`二叉搜索树` `中序遍历` `栈`

## 原题
给定一个二叉搜索树的根节点 `root` ，和一个整数 `k` ，请你设计一个算法查找其中第 `k` 小的元素（`k` 从 1 开始计数）。

**示例 1：**
- 输入：`root = [3,1,4,null,2], k = 1`
- 输出：`1`

**示例 2：**
- 输入：`root = [5,3,6,2,4,null,null,1], k = 3`
- 输出：`3`

**提示：**
- 树中的节点数为 `n` 。
- `1 <= k <= n <= 10^4`
- `0 <= Node.val <= 10^4`

**进阶：** 如果二叉搜索树经常被修改（插入/删除操作）并且你需要频繁地查找第 `k` 小的值，你将如何优化算法？

## 题意提炼
在含 `n` 个节点的二叉搜索树中找出第 `k` 小（1-indexed）的节点值；核心在于利用 BST 中序有序性并**提前终止遍历**，做到 $O(h + k)$ 时间与 $O(h)$ 空间（$h$ 为树高）。

## 思路
### 1. 暴力做法与瓶颈
最直接的做法是对整棵树做一次完整的中序遍历，把全部 `n` 个节点值存入数组 `arr`，再返回 `arr[k - 1]`。这种方法的时间和空间恒为 $O(n)$：即便 `k = 1` 且树非常庞大，也要白白遍历并保存整棵树，没有利用「找到第 `k` 个即可立即停止」的剪枝机会。

### 2. 核心切入点：显式栈迭代中序遍历 + 计数到 `k` 立即返回
BST 的中序遍历（左 → 根 → 右）天然按节点值**严格从小到大**依次访问所有节点，因此中序序列中第 `k` 次被访问的节点就是答案。

相比递归需要层层回溯或靠外部状态短路，用**显式栈迭代中序遍历**能把控制权完全握在手里，命中即刻 `return`：
1. **一路向左压栈**：只要 `curr` 非空，就不断 `stack.append(curr)` 并 `curr = curr.left`，直到触底——此时栈顶一定是当前未访问节点中的最小值；
2. **弹栈计数**：弹出栈顶 `curr = stack.pop()`，将 `k` 减 1；若此时 `k == 0`，直接返回 `curr.val`；
3. **转向右子树**：令 `curr = curr.right`，进入下一轮，在右子树中继续重复「一路向左压栈」。

整个过程先沿最左链走最多 $h$ 步触底，随后每弹栈 1 次消耗 1 个 `k`，总步数严格收敛在 $O(h + k)$。

### 3. 手动推演示例
以 `root = [5, 3, 6, 2, 4, null, null, 1], k = 3` 为例：
1. 初始 `curr = 5`，一路向左压栈：`stack = [5, 3, 2, 1]`，`curr = None`
2. 弹栈 `curr = 1`，`k` 减为 `2`；`1.right` 为空，`curr = None`
3. 弹栈 `curr = 2`，`k` 减为 `1`；`2.right` 为空，`curr = None`
4. 弹栈 `curr = 3`，`k` 减为 `0` → **立即返回 `3`** ✅（右子树 `4`、祖先 `5` 与右分支 `6` 均无需展开）

### 4. 进阶优化：高频修改 + 频繁查询第 `k` 小
若树频繁执行插入/删除且反复查询不同的 `k`，每次 $O(h + k)$ 在 `k` 较大时仍接近 $O(n)$。
- **顺序统计树（维护子树节点数 `size`）**：在每个节点中额外记录以该节点为根的子树节点总数 `size`（插入/删除时沿路径自底向上 $O(h)$ 更新）。
- 查询第 `k` 小时，设当前节点左子树大小为 `left_size`：
  - 若 `k == left_size + 1`：当前节点即为答案；
  - 若 `k <= left_size`：答案在左子树，递归查左子树的第 `k` 小；
  - 若 `k > left_size + 1`：答案在右子树，递归查右子树的第 `k - left_size - 1` 小。
- 配合平衡 BST（AVL / 红黑树），查询与修改均可稳定在 $O(\log n)$。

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
    def kthSmallest(self, root: Optional[TreeNode], k: int) -> int:
        stack: list[TreeNode] = []
        curr = root

        while curr or stack:
            # 沿左链一路压栈，栈顶即为当前未访问的最小节点
            while curr:
                stack.append(curr)
                curr = curr.left

            curr = stack.pop()
            k -= 1
            if k == 0:
                return curr.val

            curr = curr.right

        return -1
```

- **时间复杂度**：$O(h + k)$，其中 $h$ 为树高。触底最小节点最多走 $h$ 步，随后弹出 $k$ 个节点即可结束（平衡树为 $O(\log n + k)$，最坏链状退化树为 $O(n)$）。
- **空间复杂度**：$O(h)$，显式栈最多同时保存一条从根到叶子的路径节点（最坏退化为 $O(n)$）。

## 易错点 & 边界
- **`k` 从 1 开始计数**：第 1 小对应第一次弹栈的节点，必须先 `k -= 1` 再判断 `k == 0`，避免错位成第 `k + 1` 小。
- **外层循环条件必须为 `while curr or stack:`**：初始时 `stack` 为空但 `curr = root` 非空；访问完某个叶子节点后 `curr` 为 `None` 但 `stack` 非空，漏掉任意一半都会提前退出。
- **递归写法容易遗漏真正剪枝**：若改用递归中序遍历，必须在入口或递归返回后立刻判断 `k == 0` 短路，否则仍会白白遍历完剩余的整棵右子树。

## 关联题
- [94. 二叉树的中序遍历](01_94_Binary_Tree_Inorder_Traversal.md)（显式栈迭代中序遍历的标准模板来源）
- [98. 验证二叉搜索树](08_98_Validate_Binary_Search_Tree.md)（同样借助 BST 中序遍历严格有序的性质求解）
