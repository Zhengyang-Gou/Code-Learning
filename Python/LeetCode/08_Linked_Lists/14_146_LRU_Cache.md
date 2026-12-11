---
order: 41
id: 146
title: LRU 缓存
stage: 二、线性数据结构
module: 08_Linked_Lists · 链表
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/lru-cache/
tags:
  - hot100
---

# 146. LRU 缓存

- **链接**：[力扣 146](https://leetcode.cn/problems/lru-cache/)
- **难度**：中等
- **标签**：`链表` `哈希表` `双向链表` `设计`

## 原题
请你设计并实现一个满足 **LRU (最近最少使用) 缓存** 约束的数据结构。

实现 `LRUCache` 类：
- `LRUCache(int capacity)` 以 **正整数** 作为容量 `capacity` 初始化 LRU 缓存
- `int get(int key)` 如果关键字 `key` 存在于缓存中，则返回关键字的值，否则返回 `-1` 。
- `void put(int key, int value)` 如果关键字 `key` 已经存在，则变更其数据值 `value` ；如果不存在，则向缓存中插入该组 `key-value` 。如果插入操作导致关键字数量超过 `capacity` ，则应该 **逐出** 最久未使用的关键字。

函数 `get` 和 `put` 必须以 $O(1)$ 的平均时间复杂度运行。

**示例 1：**
- 输入：
  `["LRUCache", "put", "put", "get", "put", "get", "put", "get", "get", "get"]`
  `[[2], [1, 1], [2, 2], [1], [3, 3], [2], [4, 4], [1], [3], [4]]`
- 输出：
  `[null, null, null, 1, null, -1, null, -1, 3, 4]`
- 解释：
  - `lRUCache = LRUCache(2)`
  - `lRUCache.put(1, 1)` → 缓存 `{1=1}`
  - `lRUCache.put(2, 2)` → 缓存 `{1=1, 2=2}`
  - `lRUCache.get(1)` → 返回 `1`（`1` 变为最近使用）
  - `lRUCache.put(3, 3)` → 淘汰最久未使用的 `2`，缓存 `{1=1, 3=3}`
  - `lRUCache.get(2)` → 返回 `-1`（未找到）
  - `lRUCache.put(4, 4)` → 淘汰最久未使用的 `1`，缓存 `{4=4, 3=3}`
  - `lRUCache.get(1)` → 返回 `-1`；`get(3)` → `3`；`get(4)` → `4`

**提示：**
- `1 <= capacity <= 3000`
- `0 <= key <= 10^4`
- `0 <= value <= 10^5`
- 最多调用 `2 * 10^5` 次 `get` 和 `put`

## 题意提炼
设计一个固定容量的键值缓存，支持**查询、更新、插入并在超限时淘汰最久未使用项**，严格要求 `get` 与 `put` 的平均时间复杂度均为 $O(1)$。

## 思路
### 1. 暴力做法与瓶颈
LRU 同时要求**快速查找**和**快速维护访问时序**，单一基础数据结构无法兼顾：
- **仅用哈希表**：查找和更新为 $O(1)$，但哈希表无序，淘汰时需扫描全表找最早访问时间戳，耗时 $O(\text{capacity})$。
- **仅用数组或单链表**：虽然能维护访问顺序，但按 `key` 查找需要 $O(n)$；且单链表即使拿到了目标节点，删除它仍需从头遍历找前驱，同样是 $O(n)$。

### 2. 核心切入点：哈希表 + 带头尾双哨兵的双向链表
把两种数据结构互补组合，就能让所有操作严格落在 $O(1)$：
1. **哈希表 `cache: dict[int, _Node]`**：把 `key` 直接映射到双向链表中的节点引用，实现 $O(1)$ 定位节点；
2. **双向链表（约定越靠近 `head` 越新，越靠近 `tail` 越旧）**：
   - 节点同时持有 `prev` 和 `next` 指针，给定任意节点引用即可 **$O(1)$ 原地摘除**（`_remove`）；
   - 新访问或新插入的节点 **$O(1)$ 头插到 `head` 后**（`_add_to_front`）；
   - 容量溢出时，最久未使用的节点就是 `tail.prev`，直接 **$O(1)$ 摘除并淘汰**！
3. **头尾双哨兵 `head` / `tail`**：初始化时令 `head.next = tail` 且 `tail.prev = head`，这样链表永远非空，所有节点都有合法的 `prev` 与 `next`，彻底消除空表和首尾边界的 `None` 特判。
4. **节点必须同时存 `key` 和 `val`**：超限淘汰 `lru = tail.prev` 时，必须通过 `lru.key` 反向同步删除哈希表中的 `cache[lru.key]`。

### 3. 手动推演示例
以 `capacity = 2` 为例（链表顺序展示为 `head <-> [最新 ... 最旧] <-> tail`）：
1. `put(1, 1)`：插入头部 → `head <-> (1:1) <-> tail`，`cache = {1}`。
2. `put(2, 2)`：插入头部 → `head <-> (2:2) <-> (1:1) <-> tail`，`cache = {1, 2}`。
3. `get(1)`：命中 `1`，将其摘除并移至头部 → `head <-> (1:1) <-> (2:2) <-> tail`，返回 `1`。
4. `put(3, 3)`：头插 `(3:3)` 后长度为 `3 > 2`，淘汰 `tail.prev = (2:2)` 并 `del cache[2]` → `head <-> (3:3) <-> (1:1) <-> tail`，`cache = {1, 3}`。
5. `get(2)`：`2 not in cache` → 返回 `-1` ✅。

### 4. 工程实现对比：`collections.OrderedDict` vs 手写双向链表
- Python 标准库的 `collections.OrderedDict`（底层就是哈希表 + 双向链表）提供了 `move_to_end(key)` 和 `popitem(last=False)`，实际工程开发可直接 15 行写完。
- 但在算法面试中，此题核心正是考察**手写双向链表与哈希表的协同封装能力**，必须熟练掌握下文的手写实现。

## 代码实现（Python）
```python
from __future__ import annotations
from typing import Optional


class _Node:
    __slots__ = ("key", "val", "prev", "next")

    def __init__(self, key: int = 0, val: int = 0):
        self.key = key
        self.val = val
        self.prev: Optional[_Node] = None
        self.next: Optional[_Node] = None


class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache: dict[int, _Node] = {}
        # 头尾双哨兵：head 后为最近使用，tail 前为最久未使用
        self.head = _Node()
        self.tail = _Node()
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node: _Node) -> None:
        node.prev.next = node.next
        node.next.prev = node.prev

    def _add_to_front(self, node: _Node) -> None:
        node.prev = self.head
        node.next = self.head.next
        self.head.next.prev = node
        self.head.next = node

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        node = self.cache[key]
        self._remove(node)
        self._add_to_front(node)
        return node.val

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            node = self.cache[key]
            node.val = value
            self._remove(node)
            self._add_to_front(node)
            return

        node = _Node(key, value)
        self.cache[key] = node
        self._add_to_front(node)

        if len(self.cache) > self.capacity:
            lru = self.tail.prev
            self._remove(lru)
            del self.cache[lru.key]
```

- **时间复杂度**：`get` 和 `put` 均为 $O(1)$，哈希表查询/删除与双向链表摘除/头插均为常数时间。
- **空间复杂度**：$O(\text{capacity})$，哈希表与双向链表最多同时保存 `capacity + 1` 个有效节点（淘汰前瞬间）外加 2 个哨兵节点。

## 易错点 & 边界
- **双向链表节点忘记存 `key`**：只在节点里存 `val` 会导致淘汰 `tail.prev` 时无法知道它在哈希表中的键名，从而无法执行 `del self.cache[lru.key]`，造成内存泄漏与容量计数错乱。
- **`put` 更新已存在的 `key` 时忘记刷新「最近使用」顺序，或误触发淘汰**：已存在的 `key` 调用 `put` 属于一次访问，必须先更新 `val` 并移动到链表头部后直接 `return`，**绝不能当成新节点插入导致重复键或错误淘汰**。
- **`_add_to_front` 的 4 条指针赋值顺序错误**：必须先将 `self.head.next.prev = node` 改好，再覆盖 `self.head.next = node`（或提前用 `first = self.head.next` 保存旧首节点），否则会丢失原头节点导致链表断裂。

## 关联题
- [155. 最小栈](../09_Stacks/02_155_Min_Stack.md)（同为要求所有核心接口严格 $O(1)$ 的数据结构设计高频题）
- [138. 随机链表的复制](11_138_Copy_List_With_Random_Pointer.md)（同样结合「哈希表映射链表节点」来加速随机节点定位）
