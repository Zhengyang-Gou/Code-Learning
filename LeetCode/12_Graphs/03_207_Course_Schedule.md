---
order: 67
id: 207
title: 课程表
stage: 三、非线性结构与搜索
module: 12_Graphs · 图论
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/course-schedule/
tags:
  - hot100
---

# 207. 课程表

- **链接**：[力扣 207](https://leetcode.cn/problems/course-schedule/)
- **难度**：中等
- **标签**：`图论` `拓扑排序` `BFS` `有向图判环`

## 原题
你这个学期必须选修 `numCourses` 门课程，记为 `0` 到 `numCourses - 1` 。

在选修某些课程之前需要一些先修课程。先修课程按数组 `prerequisites` 给出，其中 `prerequisites[i] = [a_i, b_i]` ，表示如果要学习课程 `a_i` 则 **必须** 先学习课程 `b_i` 。
- 例如，先修课程对 `[0, 1]` 表示：想要学习课程 `0` ，你需要先完成课程 `1` 。

请你判断是否可能完成所有课程的学习？如果可以，返回 `true` ；否则，返回 `false` 。

**示例 1：**
- 输入：`numCourses = 2, prerequisites = [[1,0]]`
- 输出：`true`（总共有 2 门课程。学习课程 1 之前，你需要完成课程 0，这是可能的）

**示例 2：**
- 输入：`numCourses = 2, prerequisites = [[1,0],[0,1]]`
- 输出：`false`（总共有 2 门课程。学习课程 1 之前，你需要先完成课程 0；并且学习课程 0 之前，你还应先完成课程 1，这是不可能的）

**提示：**
- `1 <= numCourses <= 2000`
- `0 <= prerequisites.length <= 5000`
- `prerequisites[i].length == 2`
- `0 <= a_i, b_i < numCourses`
- `prerequisites[i]` 中的所有课程对 **互不相同**

## 题意提炼
给定 $V = \text{numCourses}$ 个节点与 $E = \text{len}(\text{prerequisites})$ 条有向先修边 $b \to a$，判断该有向图是否为**有向无环图（DAG，即存在合法拓扑序）**，目标时间 $O(V + E)$、空间 $O(V + E)$。

## 思路
### 1. 暴力做法与瓶颈
如果反复扫描所有尚未学习的课程，检查它的全部前置课程是否都已修完：每修完一门课就重新扫一遍边表，最坏需要 $V$ 轮，时间复杂度达到 $O(V \cdot (V + E))$。若直接从每个节点出发做不带记忆化的 DFS 找环，也会因重复探索公共子图而产生指数级开销。

### 2. 核心切入点：Kahn 算法（入度表 + BFS 拓扑排序）
将每条先修关系 `[a, b]` 建成一条有向边 `b -> a`（修完 `b` 才能解锁 `a`），维护两个结构：
- **邻接表 `graph[b]`**：记录修完 `b` 后可以解锁哪些后续课程；
- **入度数组 `indegree[a]`**：记录课程 `a` 当前还有多少门未完成的前置课。

算法核心不变量非常直观：
> **任何时刻，只有 `indegree[u] == 0` 的课程不依赖其他未修课程，可以直接学习；学完 `u` 后，把它所有后继 `v` 的 `indegree[v]` 减 1，若减为 `0` 则说明 `v` 的前置条件已全部满足，立即入队。**

如果图中存在环，环上的每个节点都至少被环内的另一节点指向，因此环上节点的入度永远 $\ge 1$，绝不可能入队。最终只需判断**已学课程总数 `learned == numCourses`**，即可等价判断有向图是否无环。

### 3. 手动推演示例
以 `numCourses = 4, prerequisites = [[1,0],[2,0],[3,1],[3,2]]` 为例：
1. 建图完成：`graph = [[1, 2], [3], [3], []]`，`indegree = [0, 1, 1, 2]`；
2. 初始入队所有入度为 0 的节点：`queue = [0]`，`learned = 0`；
3. 弹出 `0`（`learned = 1`）：后继 `1, 2` 入度各减 1 → `indegree = [0, 0, 0, 2]`，`1, 2` 入队 `queue = [1, 2]`；
4. 弹出 `1`（`learned = 2`）：后继 `3` 入度减 1 → `indegree[3] = 1`（尚未归零，不入队）；
5. 弹出 `2`（`learned = 3`）：后继 `3` 入度减 1 → `indegree[3] = 0`，`3` 入队 `queue = [3]`；
6. 弹出 `3`（`learned = 4`）：队列为空，核对 `learned == 4 == numCourses`，返回 **`True`** ✅

（若再补一条边 `[0, 3]` 构成环 `0 -> 1 -> 3 -> 0`，则初始所有节点入度均 $\ge 1$，队列直接为空，`learned = 0 != 4`，返回 `False`。）

### 4. 解法对比：Kahn BFS vs 三色标记 DFS
另一经典写法是**三色 DFS 判环**，为每个节点维护状态 `0`（未访问）、`1`（正在当前递归路径中）、`2`（已确认无环并完成回溯）：搜索过程中只要碰到状态为 `1` 的节点，说明发现后向边（有环），直接返回 `False`。
- 两者时间与空间复杂度同为 $O(V + E)$；
- **Kahn BFS 采用迭代队列，无递归栈溢出风险，且出队序列天然就是合法拓扑序**（稍作收集即可直接解「课程表 II」），实战中推荐优先使用。

## 代码实现（Python）
```python
from collections import deque


class Solution:
    def canFinish(self, numCourses: int, prerequisites: list[list[int]]) -> bool:
        graph: list[list[int]] = [[] for _ in range(numCourses)]
        indegree = [0] * numCourses

        for course, prereq in prerequisites:
            graph[prereq].append(course)
            indegree[course] += 1

        queue = deque(i for i in range(numCourses) if indegree[i] == 0)
        learned = 0

        while queue:
            u = queue.popleft()
            learned += 1
            for v in graph[u]:
                indegree[v] -= 1
                if indegree[v] == 0:
                    queue.append(v)

        return learned == numCourses
```

- **时间复杂度**：$O(V + E)$，其中 $V = \text{numCourses}$、$E = \text{len}(\text{prerequisites})$，每个节点最多入队出队一次，每条有向边仅在建图与减入度时各访问一次。
- **空间复杂度**：$O(V + E)$，用于存储邻接表 `graph`、入度数组 `indegree` 与 BFS 队列。

## 易错点 & 边界
- **先修边方向不要建反**：`[a, b]` 表示修 `a` 之前必须先修 `b`，因此有向边是 `b -> a`（`graph[b].append(a)` 且 `indegree[a] += 1`）。虽然仅判环时整图反向结果不变，但一旦涉及输出选课顺序就会完全颠倒，务必保持语义准确。
- **无依赖或孤立课程**（`prerequisites = []`）：所有节点入度均为 `0`，初始化时必须遍历 `range(numCourses)` 而非只遍历出现在 `prerequisites` 中的课程，确保孤立节点也能计入 `learned`。
- **非连通有向图**：图可能拆成多个独立连通分量（例如一部分无环、另一部分成环）。Kahn 算法将全局入度为 `0` 的节点统一入队并在最后校验 `learned == numCourses`，天然处理非连通图。

## 关联题
- [994. 腐烂的橘子](02_994_Rotting_Oranges.md)（同为多源起点一次性入队的 BFS 框架）
- [141. 环形链表](../08_Linked_Lists/04_141_Linked_List_Cycle.md)（每个节点出度至多为 1 的特例有向图判环问题）
