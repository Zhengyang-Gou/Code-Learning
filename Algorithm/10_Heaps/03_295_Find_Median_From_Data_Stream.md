---
order: 49
id: 295
title: 数据流的中位数
stage: 二、线性数据结构
module: 10_Heaps · 堆
difficulty: 困难
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/find-median-from-data-stream/
tags:
  - hot100
---

# 295. 数据流的中位数

- **链接**：[力扣 295](https://leetcode.cn/problems/find-median-from-data-stream/)
- **难度**：困难
- **标签**：`堆` `双堆` `设计` `数据流`

## 原题
**中位数**是有序整数列表中的中间值。如果列表的大小是偶数，则没有中间值，中位数是两个中间值的平均值。

- 例如 `arr = [2,3,4]` 的中位数是 `3` 。
- 例如 `arr = [2,3]` 的中位数是 `(2 + 3) / 2 = 2.5` 。

实现 `MedianFinder` 类：
- `MedianFinder()` 初始化 `MedianFinder` 对象。
- `void addNum(int num)` 将数据流中的整数 `num` 添加到数据结构中。
- `double findMedian()` 返回到目前为止所有元素的中位数。与实际答案相差 `10^-5` 以内的答案将被接受。

**示例 1：**
- 输入：`["MedianFinder", "addNum", "addNum", "findMedian", "addNum", "findMedian"]`，`[[], [1], [2], [], [3], []]`
- 输出：`[null, null, null, 1.5, null, 2.0]`
- 解释：
  - `MedianFinder medianFinder = new MedianFinder();`
  - `medianFinder.addNum(1);` // arr = `[1]`
  - `medianFinder.addNum(2);` // arr = `[1, 2]`
  - `medianFinder.findMedian();` // 返回 `1.5` (`(1 + 2) / 2`)
  - `medianFinder.addNum(3);` // arr = `[1, 2, 3]`
  - `medianFinder.findMedian();` // 返回 `2.0`

**提示：**
- `-10^5 <= num <= 10^5`
- 在调用 `findMedian` 之前，数据结构中至少有一个元素
- 最多 `5 * 10^4` 次调用 `addNum` 和 `findMedian`

**进阶：**
- 如果数据流中所有整数都在 `0` 到 `100` 范围内，你将如何优化你的算法？
- 如果数据流中 `99%` 的整数都在 `0` 到 `100` 范围内，你将如何优化你的算法？

## 题意提炼
在不断追加整数的动态数据流中，设计数据结构支持高效插入 `addNum`（目标 $O(\log n)$）与实时查询当前中位数 `findMedian`（目标 $O(1)$）。

## 思路
### 1. 暴力做法与瓶颈
- **每次查询前重新排序**：`addNum` 为 $O(1)$，但 `findMedian` 为 $O(n \log n)$，总操作数达 $5 \times 10^4$ 时必然超时。
- **维护有序数组 + 二分插入**：虽能 $O(\log n)$ 找到插入位置，但数组元素后移仍需 $O(n)$。

瓶颈在于：**求中位数根本不需要整个序列完全有序**，我们只关心「正中间的那 1 个或 2 个数」。

### 2. 核心切入点：对顶堆（大顶堆存左半 + 小顶堆存右半）
把已接收的数据按大小一分为二，用两个堆分别维护左半（较小的一半）和右半（较大的一半）：
- `small`：**大顶堆**，存放较小的一半元素，堆顶是左半的**最大值**；
- `large`：**小顶堆**，存放较大的一半元素，堆顶是右半的**最小值**。

只要时刻维护以下**两条不变量**：
1. **有序不变量**：`small` 中所有元素 $\le$ `large` 中所有元素，等价于 $\max(\text{small}) \le \min(\text{large})$；
2. **平衡不变量**：约定 `small` 的元素个数要么等于 `large`，要么恰好比 `large` 多 1 个，即：
   $$\text{len(small)} = \text{len(large)} \quad \text{或} \quad \text{len(small)} = \text{len(large)} + 1$$

在此约束下，**中位数直接暴露在两个堆顶**，`findMedian()` 严格 $O(1)$：
- 总数为奇数（`len(small) > len(large)`）：返回 `small` 的堆顶；
- 总数为偶数（`len(small) == len(large)`）：返回 `(small 堆顶 + large 堆顶) / 2.0`。

**`addNum(num)` 的「借道过筛」写法**（无需手写复杂的大小比较分支）：
- 当 `len(small) == len(large)`（插入后总数为奇数，最终需让 `small` 多 1 个）：先把 `num` 压入 `large` 过筛，再把 `large` 堆顶（最小者）弹出压入 `small`；
- 当 `len(small) > len(large)`（插入后总数为偶数，最终需让 `large` 多 1 个）：先把 `num` 压入 `small` 过筛，再把 `small` 堆顶（最大者）弹出压入 `large`。

每次都经由另一侧堆过滤极值后再转入目标堆，天然同时维持**有序不变量**与**平衡不变量**！在 Python 中，`heapq` 仅提供小顶堆，因此 `small` 通过存储**相反数 `-x`** 来模拟大顶堆。

### 3. 手动推演示例
依次插入 `5, 2, 8, 3`（以下用实际数值表示，`small` 为大顶堆、`large` 为小顶堆）：
1. `addNum(5)`：`len` 相等 `(0 == 0)` → `5` 经 `large` 过筛弹出 `5` 入 `small` → `small = [5], large = []` → 中位数 `5.0`；
2. `addNum(2)`：`len(small) > len(large)` → `2` 入 `small` 得 `[5, 2]`，弹出最大 `5` 入 `large` → `small = [2], large = [5]` → 中位数 `(2 + 5) / 2 = 3.5`；
3. `addNum(8)`：`len` 相等 `(1 == 1)` → `8` 入 `large` 得 `[5, 8]`，弹出最小 `5` 入 `small` → `small = [5, 2], large = [8]` → 中位数 `5.0`；
4. `addNum(3)`：`len(small) > len(large)` → `3` 入 `small` 得 `[5, 3, 2]`，弹出最大 `5` 入 `large` → `small = [3, 2], large = [5, 8]` → 中位数 `(3 + 5) / 2 = 4.0` ✅

### 4. 进阶问题优化（面试高频追问）
- **进阶 1（所有整数在 `[0, 100]`）**：改用长度为 `101` 的频次数组 `cnt` + 总数 `total`。`addNum` 为 $O(1)$；`findMedian` 从 `0` 累加频次到 `100` 找到第 $\lfloor(\text{total}+1)/2\rfloor$ 与 $\lfloor(\text{total}+2)/2\rfloor$ 个数，时间 $O(101) = O(1)$、空间 $O(1)$。
- **进阶 2（99% 的整数在 `[0, 100]`）**：仍用 `[0, 100]` 的计数数组，配合记录 `< 0` 数量的 `low_cnt`（以及处理极端离群值的有序结构）；绝大多数情况下中位数必然落在 `[0, 100]` 内，只需扣除 `low_cnt` 后在计数数组中线性扫过即可在 $O(1)$ 内得到结果。

## 代码实现（Python）
```python
import heapq


class MedianFinder:
    def __init__(self) -> None:
        # small 用相反数模拟大顶堆，存较小一半；large 为小顶堆，存较大一半
        # 维持不变量：len(small) == len(large) 或 len(small) == len(large) + 1
        self.small: list[int] = []
        self.large: list[int] = []

    def addNum(self, num: int) -> None:
        if len(self.small) == len(self.large):
            # 先入 large 过筛，再把 large 的最小值移入 small
            min_in_large = heapq.heappushpop(self.large, num)
            heapq.heappush(self.small, -min_in_large)
        else:
            # 先入 small 过筛，再把 small 的最大值移入 large
            max_in_small = -heapq.heappushpop(self.small, -num)
            heapq.heappush(self.large, max_in_small)

    def findMedian(self) -> float:
        if len(self.small) > len(self.large):
            return float(-self.small[0])
        return (-self.small[0] + self.large[0]) / 2.0
```

- **时间复杂度**：`addNum` 为 $O(\log n)$（最多两次堆操作），`findMedian` 为 $O(1)$（仅读取堆顶）。
- **空间复杂度**：$O(n)$，两个堆合计存储数据流中的全部 `n` 个元素。

## 易错点 & 边界
- **Python 模拟大顶堆时漏写负号**：所有进出 `self.small` 的元素必须统一取反（入堆 `-num`，弹出或读取堆顶时再取负 `-self.small[0]`），哪怕漏掉一处符号也会破坏有序不变量。
- **`findMedian` 误用整除 `//` 或未处理浮点**：当元素总数为偶数时必须用 `/`（如 `/ 2.0`）返回浮点平均值，奇数时返回 `float(-self.small[0])` 保持返回类型一致。
- **首元素插入的空堆边界**：若手动按 `num <= -self.small[0]` 分流，必须特判 `self.small` 为空；而 `heapq.heappushpop([], num)` 在空堆时会直接返回 `num` 且保持堆为空，借道过筛法天然避免了空堆越界。

## 关联题
- [4. 寻找两个正序数组的中位数](../03_Binary_Search/06_4_Median_Of_Two_Sorted_Arrays.md)（静态有序数组的中位数问题，使用二分划分实现 $O(\log(\min(m, n)))$）
- [239. 滑动窗口最大值](../07_Substrings/02_239_Sliding_Window_Maximum.md)（同样在动态数据流中实时维护极值，借助单调队列实现均摊 $O(1)$）
