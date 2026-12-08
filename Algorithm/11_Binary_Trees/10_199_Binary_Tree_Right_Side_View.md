---
order: 59
id: 199
title: 二叉树的右视图
stage: 三、非线性结构与搜索
module: 11_Binary_Trees · 二叉树
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/binary-tree-right-side-view/
tags:
  - hot100
---

# 199. 二叉树的右视图

- **链接**：[力扣 199](https://leetcode.cn/problems/binary-tree-right-side-view/)
- **难度**：中等
- **标签**：`二叉树` `深度优先搜索` `广度优先搜索`

## 原题
给定一个二叉树的 **根节点** `root`，想象自己站在它的右侧，按照从顶部到底部的顺序，返回从右侧所能看到的节点值。

**示例 1：**
- 输入：`root = [1,2,3,null,5,null,4]`
- 输出：`[1,3,4]`

**示例 2：**
- 输入：`root = [1,2,3,4,null,null,null,5]`
- 输出：`[1,3,4,5]`

**示例 3：**
- 输入：`root = [1,null,3]`
- 输出：`[1,3]`

**示例 4：**
- 输入：`root = []`
- 输出：`[]`

**提示：**
- 二叉树的节点个数的范围是 `[0,100]`
- `-100 <= Node.val <= 100`

## 题意提炼
按深度从浅到深返回二叉树**每一层最靠右的节点值**；注意不能只沿右指针走（左子树可能更深），目标时间复杂度 $O(n)$、空间复杂度 $O(h)$（DFS）或 $O(w)$（BFS）。

## 思路
### 1. 常见误区与朴素做法
- **经典误区**：从根节点一路只走 `curr = curr.right`！当右子树较浅而左子树更深时（例如示例 2），在右子树已经结束的更深层中，从右侧看过去仍能看到左子树里最靠右的节点，只走右链会直接漏掉它们。
- **朴素正确做法**：先套用 [102. 二叉树的层序遍历](06_102_Binary_Tree_Level_Order_Traversal.md) 构造完整的二维层序数组，再取每层最后一个元素 `level[-1]`。虽然时间同为 $O(n)$，但存储了大量无关的中间节点值。

### 2. 核心切入点：「根 → 右 → 左」DFS，每层首次到达即答案
如果我们改变前序遍历的递归顺序，改为 **先当前节点 → 再右子树 → 最后左子树**，并携带当前深度 `depth`（根为 `0`），就会获得一个非常漂亮的不变量：
> **对于任意深度 `depth`，递归过程中第一次到达该深度时访问到的节点，必然是这一层最靠右的节点！**

为什么？因为在每一处分叉，我们都严格先探索完右子树才去探索左子树，因此同层中任何更靠右的节点都一定先于更靠左的节点被访问到。

由此，记录答案的条件极其简洁：
- 结果列表 `res` 的当前长度 `len(res)` 恰好代表「目前已经记录了多少层」；
- 当 `depth == len(res)` 时，说明这是**第一次**抵达第 `depth` 层，立刻执行 `res.append(node.val)`；
- 当后续更靠左的分支再次抵达第 `depth` 层时，`depth < len(res)`，自动跳过不覆盖；
- 但仍要继续向下递归，因为左子树可能比右子树更深，在更深层会再次满足 `depth == len(res)`。

### 3. 手动推演示例
以左子树更深的示例 2 `root = [1, 2, 3, 4, null, null, null, 5]`（`1` 左 `2` 右 `3`，`2` 左 `4`，`4` 左 `5`）为例：
1. `dfs(1, 0)`：`0 == len(res)(0)` → 记录 `1`，`res = [1]`；先递归右子 `3`
2. `dfs(3, 1)`：`1 == len(res)(1)` → 记录 `3`，`res = [1, 3]`；`3` 无子节点返回
3. 回溯到 `1`，递归左子 `2`：`dfs(2, 1)`：`1 != len(res)(2)`，跳过记录；先递归右子（空），再递归左子 `4`
4. `dfs(4, 2)`：`2 == len(res)(2)` → 记录 `4`，`res = [1, 3, 4]`；递归左子 `5`
5. `dfs(5, 3)`：`3 == len(res)(3)` → 记录 `5`，`res = [1, 3, 4, 5]`
6. 遍历完成，返回 `[1, 3, 4, 5]` ✅（成功捕获浅右子树下方露出的深层左子树节点）

### 4. 对比另一种解法：BFS 层序遍历取每层末尾
也可以直接用 BFS 队列，在每层 `for i in range(level_size):` 中正常出队与入队子节点，仅当 `i == level_size - 1` 时将 `node.val` 追加到 `res`（无需构造整层数组）。
- 两种方法时间复杂度均为 $O(n)$（每个节点必须访问一次，否则无法确认左子树是否存在更深层）；
- **DFS（根 → 右 → 左）** 空间复杂度为 $O(h)$（平衡树仅 $O(\log n)$，最坏退化链状树 $O(n)$），代码最精简；
- **BFS** 空间复杂度为 $O(w)$（最大层宽，满二叉树底层达 $O(n)$），但迭代写法无递归栈溢出风险。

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
    def rightSideView(self, root: Optional[TreeNode]) -> list[int]:
        res: list[int] = []

        def dfs(node: Optional[TreeNode], depth: int) -> None:
            if not node:
                return
            # 每层优先走右子树，首次抵达该深度时即为该层最右侧节点
            if depth == len(res):
                res.append(node.val)
            dfs(node.right, depth + 1)
            dfs(node.left, depth + 1)

        dfs(root, 0)
        return res
```

- **时间复杂度**：$O(n)$，每个节点恰好被访问一次。
- **空间复杂度**：$O(h)$，$h$ 为二叉树高度，即递归调用栈的最大深度（最坏退化为链表时为 $O(n)$）。

## 易错点 & 边界
- **切忌只沿右指针遍历**：当左子树深度大于右子树时，更深层的右视图节点来自左子树，因此左右子树都必须完整遍历。
- **DFS 递归顺序绝对不能写反**：必须先 `dfs(node.right, depth + 1)` 再 `dfs(node.left, depth + 1)`；如果先左后右，得到的就是二叉树的「左视图」。
- **空树边界 `root = None`**：`dfs(None, 0)` 直接命中 `if not node: return`，安全返回空列表 `[]`。

## 关联题
- [102. 二叉树的层序遍历](06_102_Binary_Tree_Level_Order_Traversal.md)（本题的 BFS 模板来源，层序遍历中每层最后一个元素即右视图）
- [104. 二叉树的最大深度](02_104_Maximum_Depth_Of_Binary_Tree.md)（右视图结果数组的长度恰好等于二叉树的最大深度）
