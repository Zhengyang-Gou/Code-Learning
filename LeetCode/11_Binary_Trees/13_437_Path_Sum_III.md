---
order: 62
id: 437
title: 路径总和 III
stage: 三、非线性结构与搜索
module: 11_Binary_Trees · 二叉树
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/path-sum-iii/
tags:
  - hot100
---

# 437. 路径总和 III

- **链接**：[力扣 437](https://leetcode.cn/problems/path-sum-iii/)
- **难度**：中等
- **标签**：`二叉树` `前缀和` `哈希表` `回溯`

## 原题
给定一个二叉树的根节点 `root` ，和一个整数 `targetSum` ，求该二叉树里节点值之和等于 `targetSum` 的 **路径** 的数目。

**路径** 不需要从根节点开始，也不需要在叶子节点结束，但是路径方向必须是向下的（只能从父节点到子节点）。

**示例 1：**
- 输入：`root = [10,5,-3,3,2,null,11,3,-2,null,1], targetSum = 8`
- 输出：`3`（和等于 `8` 的路径有 3 条：`5 -> 3`、`5 -> 2 -> 1`、`-3 -> 11`）

**示例 2：**
- 输入：`root = [5,4,8,11,null,13,4,7,2,null,null,5,1], targetSum = 22`
- 输出：`3`

**提示：**
- 二叉树的节点个数的范围是 `[0, 1000]`
- `-10^9 <= Node.val <= 10^9`
- `-1000 <= targetSum <= 1000`

## 题意提炼
统计二叉树中所有**方向严格向下**（起止点任意）且节点值之和等于 `targetSum` 的路径总数；由于节点值可正可负，无法通过单调性剪枝，目标复杂度为时间 $O(n)$、空间 $O(n)$。

## 思路
### 1. 暴力做法与瓶颈
采用**双重 DFS**：外层递归遍历树中每个节点，把它当作路径起点；内层递归从该起点向下累加路径和并统计等于 `targetSum` 的次数。
当二叉树退化为一条链时，每个节点都要重复向下扫描后续所有节点，时间复杂度退化为 $O(n^2)$，存在大量重复求和。

### 2. 核心切入点：树上前缀和 + 哈希表 + 回溯恢复现场
把一维数组经典题 [560. 和为 K 的子数组](../07_Substrings/01_560_Subarray_Sum_Equals_K.md) 迁移到二叉树上：
因为路径方向必须**严格向下**，任意一条以当前节点 `node` 结尾的合法路径，本质上都是「**从 `root` 到 `node` 这条根链上的某个连续后缀**」。

设从 `root` 到当前节点 `node` 的路径前缀和为 `curr_sum`。如果在这条根链上存在某个祖先节点的前缀和为 `pre_sum`，满足：
$$\text{curr\_sum} - \text{pre\_sum} = \text{targetSum} \iff \text{pre\_sum} = \text{curr\_sum} - \text{targetSum}$$
那么从该祖先的下一个子节点到 `node` 的路径和就恰好等于 `targetSum`！

因此用哈希表 `prefix_cnt` 记录**当前根到当前节点父路径上**各前缀和的出现次数（初始化 `prefix_cnt[0] = 1`，表示空前缀，用以统计直接从 `root` 出发的路径）：
1. 更新当前前缀和：`curr_sum += node.val`；
2. **先查表计数**：`res = prefix_cnt[curr_sum - targetSum]`；
3. **再入表**：`prefix_cnt[curr_sum] += 1`；
4. 递归统计左右子树：`res += dfs(node.left, curr_sum) + dfs(node.right, curr_sum)`；
5. **回溯恢复现场**：离开 `node` 时执行 `prefix_cnt[curr_sum] -= 1`，避免左子树的前缀和污染同层或上层的右子树分支。

### 3. 手动推演示例
以示例 1 的核心分支 `10 -> 5 -> 3`、`10 -> 5 -> 2 -> 1`、`10 -> -3 -> 11`（`targetSum = 8`）为例，初始 `prefix_cnt = {0: 1}`：
1. 访问 `10`：`curr = 10`，查 `10 - 8 = 2`（0 次）；入表 `{0: 1, 10: 1}`；
2. 访问 `5`：`curr = 15`，查 `15 - 8 = 7`（0 次）；入表 `{0: 1, 10: 1, 15: 1}`；
3. 访问 `3`：`curr = 18`，查 `18 - 8 = 10`（命中 **1** 次，对应 `5 -> 3`）；入表后递归空子树，**回溯删 `18`**；
4. 回到 `5` 转右子 `2 -> 1`：访问 `2` 得 `curr = 17` 入表；访问 `1` 得 `curr = 18`，查 `18 - 8 = 10`（命中 **1** 次，对应 `5 -> 2 -> 1`）；回溯依次清除 `18, 17, 15`；
5. 回到 `10` 转右子 `-3 -> 11`：此时表恢复为 `{0: 1, 10: 1}`，访问 `-3` 得 `curr = 7`，访问 `11` 得 `curr = 18`，查 `18 - 8 = 10`（命中 **1** 次，对应 `-3 -> 11`）。累计返回 **`3`** ✅。

### 4. 对比双重 DFS 与时空权衡
双重 DFS 空间为 $O(h)$（无需哈希表），但在链状树上时间退化到 $O(n^2)$；前缀和 + 回溯通过额外维护至多 $h + 1$ 个键的哈希表，将每个节点的计算均摊至 $O(1)$，实现严格 $O(n)$ 一次遍历。另外题目节点值可达 $\pm 10^9$，Python 整数自动大数无溢出风险（若用 C++/Java 需用 `long` 存前缀和）。

## 代码实现（Python）
```python
from __future__ import annotations
from collections import defaultdict
from typing import Optional

# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val: int = 0, left: Optional[TreeNode] = None, right: Optional[TreeNode] = None):
#         self.val = val
#         self.left = left
#         self.right = right


class Solution:
    def pathSum(self, root: Optional[TreeNode], targetSum: int) -> int:
        prefix_cnt: dict[int, int] = defaultdict(int)
        prefix_cnt[0] = 1  # 空路径前缀和为 0，覆盖从根节点出发的路径

        def dfs(node: Optional[TreeNode], curr_sum: int) -> int:
            if not node:
                return 0

            curr_sum += node.val
            # 1. 先查询当前节点作为终点时，合法起点的数量
            res = prefix_cnt[curr_sum - targetSum]

            # 2. 将当前前缀和加入路径表，向左右子树继续探索
            prefix_cnt[curr_sum] += 1
            res += dfs(node.left, curr_sum)
            res += dfs(node.right, curr_sum)

            # 3. 离开当前子树前撤销计数，防止污染其他分支
            prefix_cnt[curr_sum] -= 1
            return res

        return dfs(root, 0)
```

- **时间复杂度**：$O(n)$，每个节点仅访问一次，哈希表查询与增减均为 $O(1)$。
- **空间复杂度**：$O(n)$，递归栈深度与哈希表当前存储的键数均不超过树高 $h$，最坏（链状树）为 $O(n)$。

## 易错点 & 边界
- **先查表、再入表，顺序绝不能颠倒**：当 `targetSum == 0` 时，若先把 `curr_sum` 写入 `prefix_cnt` 再查 `curr_sum - 0`，会把当前节点自己减去自己形成的「空路径」误算为一条合法路径！
- **忘记回溯减 1**：二叉树存在左右分叉，必须只在「同一条祖先链」上匹配前缀和；若不执行 `prefix_cnt[curr_sum] -= 1`，左子树的前缀和会残留在哈希表中，被右子树错误匹配。
- **漏掉初始值 `prefix_cnt[0] = 1`**：若不预先放入 `0: 1`，当从 `root` 到当前节点的整条路径和恰好等于 `targetSum`（即 `curr_sum - targetSum == 0`）时会漏计。

## 关联题
- [560. 和为 K 的子数组](../07_Substrings/01_560_Subarray_Sum_Equals_K.md)（本题的一维数组原型：前缀和 + 哈希表）
- [124. 二叉树中的最大路径和](15_124_Binary_Tree_Maximum_Path_Sum.md)（对比本题「仅向下路径」与「可拐弯任意路径」的树上解题范式）
