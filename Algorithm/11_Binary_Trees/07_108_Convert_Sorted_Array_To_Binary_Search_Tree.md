---
order: 56
id: 108
title: 将有序数组转换为二叉搜索树
stage: 三、非线性结构与搜索
module: 11_Binary_Trees · 二叉树
difficulty: 简单
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/convert-sorted-array-to-binary-search-tree/
tags:
  - hot100
---

# 108. 将有序数组转换为二叉搜索树

- **链接**：[力扣 108](https://leetcode.cn/problems/convert-sorted-array-to-binary-search-tree/)
- **难度**：简单
- **标签**：`二叉搜索树` `分治` `递归`

## 原题
给你一个整数数组 `nums` ，其中元素已经按 **升序** 排列，请你将其转换为一棵 **平衡** 二叉搜索树。

> 注：平衡二叉树是指该树所有节点的左右子树的高度相差不超过 1。

**示例 1：**
- 输入：`nums = [-10,-3,0,5,9]`
- 输出：`[0,-3,9,-10,null,5]`
- 解释：`[0,-10,5,null,-3,null,9]` 也将被视为正确答案

**示例 2：**
- 输入：`nums = [1,3]`
- 输出：`[3,1]`
- 解释：`[1,null,3]` 和 `[3,1]` 都是高度平衡二叉搜索树

**提示：**
- `1 <= nums.length <= 10^4`
- `-10^4 <= nums[i] <= 10^4`
- `nums` 按 **严格递增** 顺序排列

## 题意提炼
将一个严格递增数组构造成一棵**高度平衡的二叉搜索树**（任意节点左右子树高度差 $\le 1$），要求时间复杂度 $O(n)$、额外辅助空间复杂度 $O(\log n)$。

## 思路
### 1. 暴力做法与瓶颈
如果把有序数组中的元素按顺序逐个插入空 BST，树会完全退化成一条单边右斜链表，树高达到 $O(n)$，既违反高度平衡要求，总插入耗时也会退化为 $O(n^2)$。即便引入 AVL/红黑树的旋转平衡机制，实现繁琐且建树耗时 $O(n \log n)$，没有利用输入「已经整体有序」的优势。

### 2. 核心切入点：BST 中序遍历即升序数组 + 取区间中点分治
二叉搜索树的一个核心性质是：**中序遍历（左 → 根 → 右）结果恰好是严格递增序列**。因此，给定有序闭区间 `nums[left..right]`：
1. 任选下标 `mid` 作为当前子树的根节点时：
   - 左侧子数组 `nums[left..mid - 1]` 所有元素都严格小于 `nums[mid]`，恰好构成左子树；
   - 右侧子数组 `nums[mid + 1..right]` 所有元素都严格大于 `nums[mid]`，恰好构成右子树。
2. 为了同时满足**高度平衡**，我们每次都选区间正中央的下标 `mid = (left + right) // 2` 作为根节点：
   - 左右子数组的长度差始终 $\le 1$；
   - 由数学归纳法，左右子树的节点数量与高度差也始终 $\le 1$，整棵树的高度被严格压在 $\lfloor \log_2 n \rfloor + 1$。
3. 递归终止条件：当 `left > right` 时表示当前子区间为空，返回 `None`。

### 3. 手动推演示例
以 `nums = [-10, -3, 0, 5, 9]` 为例（闭区间 `[left, right]`，选左中点 `mid = (left + right) // 2`）：
1. `build(0, 4)`：`mid = 2` → 创建根 `0`，左右分别递归 `build(0, 1)`、`build(3, 4)`
2. `build(0, 1)`：`mid = 0` → 创建 `-10`，左 `build(0, -1)` 返回 `None`，右递归 `build(1, 1)`
3. `build(1, 1)`：`mid = 1` → 创建叶子 `-3`，挂在 `-10` 右侧（其左右均为空区间）
4. `build(3, 4)`：`mid = 3` → 创建 `5`，左 `build(3, 2)` 返回 `None`，右递归 `build(4, 4)`
5. `build(4, 4)`：`mid = 4` → 创建叶子 `9`，挂在 `5` 右侧
6. 最终得到树 `[0, -10, 5, null, -3, null, 9]`，中序遍历还原为原数组且各节点高度差均 $\le 1$ ✅

### 4. 空间 / 时间优化：下标区间传递 vs 列表切片
- **切忌直接切片传参**（如 `sortedArrayToBST(nums[:mid])`）：Python 列表切片会拷贝子数组，每层递归合计拷贝 $O(n)$ 个元素，共 $O(\log n)$ 层，导致时间退化到 $O(n \log n)$、额外空间涨到 $O(n)$。
- 改为在辅助函数中传递闭区间边界 `(left, right)`，全程零拷贝访问原数组，时间严格 $O(n)$，递归栈空间严格 $O(\log n)$。
- 当区间长度为偶数时，选左中点 `(left + right) // 2` 或右中点 `(left + right + 1) // 2` 都会得到合法的平衡 BST，两者答案均被力扣判题机接受。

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
    def sortedArrayToBST(self, nums: list[int]) -> Optional[TreeNode]:
        def build(left: int, right: int) -> Optional[TreeNode]:
            if left > right:
                return None

            mid = (left + right) // 2
            return TreeNode(
                nums[mid],
                build(left, mid - 1),
                build(mid + 1, right),
            )

        return build(0, len(nums) - 1)
```

- **时间复杂度**：$O(n)$，数组中的每个元素恰好被访问一次并创建为一个 `TreeNode`。
- **空间复杂度**：$O(\log n)$，仅计算递归调用栈的深度（等于平衡树高度），不计返回结果树本身占用的 $O(n)$ 空间。

## 易错点 & 边界
- **区间开闭定义必须一致**：采用闭区间 `[left, right]` 时，初始调用为 `build(0, len(nums) - 1)`，空区间条件必须是 `left > right`；若误写成 `left >= right`，单元素区间（`left == right`）会被直接丢弃导致漏建叶子节点。
- **避免使用数组切片 `nums[:mid]`**：虽然写法更短，但会引入 $O(n \log n)$ 的拷贝时间与 $O(n)$ 的临时数组开销，面试中务必用索引闭区间实现。
- **小规模输入验证**：当 `len(nums) == 1` 时，`mid = 0`，左右子区间分别触发 `0 > -1` 与 `1 > 0` 返回 `None`，正确返回单节点树；当 `len(nums) == 2` 时，选左中点 `mid = 0`，`nums[1]` 成为右子节点，高度差为 1 合法。

## 关联题
- [98. 验证二叉搜索树](08_98_Validate_Binary_Search_Tree.md)（从「构造 BST」切换到「校验 BST」，深入理解 BST 全局有序约束）
- [105. 从前序与中序遍历序列构造二叉树](12_105_Construct_Binary_Tree_From_Preorder_And_Inorder_Traversal.md)（同样通过下标闭区间分治递归建树，避免切片拷贝）
