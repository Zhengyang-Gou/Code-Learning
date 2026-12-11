---
order: 68
id: 208
title: 实现 Trie (前缀树)
stage: 三、非线性结构与搜索
module: 12_Graphs · 图论
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/implement-trie-prefix-tree/
tags:
  - hot100
---

# 208. 实现 Trie (前缀树)

- **链接**：[力扣 208](https://leetcode.cn/problems/implement-trie-prefix-tree/)
- **难度**：中等
- **标签**：`图论` `字典树` `设计` `字符串`

## 原题
**Trie**（发音类似 "try"）或者说 **前缀树** 是一种树形数据结构，用于高效地存储和检索字符串数据集中的键。这一数据结构有相当多的应用情景，例如自动补全和拼写检查。

请你实现 Trie 类：
- `Trie()` 初始化前缀树对象。
- `void insert(String word)` 向前缀树中插入字符串 `word` 。
- `boolean search(String word)` 如果字符串 `word` 在前缀树中，返回 `true`（即，在检索之前已经插入）；否则，返回 `false` 。
- `boolean startsWith(String prefix)` 如果之前已经插入的字符串 `word` 的前缀之一为 `prefix` ，返回 `true` ；否则，返回 `false` 。

**示例：**
- 输入：
  - `["Trie", "insert", "search", "search", "startsWith", "insert", "search"]`
  - `[[], ["apple"], ["apple"], ["app"], ["app"], ["app"], ["app"]]`
- 输出：`[null, null, true, false, true, null, true]`
- 解释：
  - `trie = Trie()`
  - `trie.insert("apple")`
  - `trie.search("apple")` → 返回 `True`
  - `trie.search("app")` → 返回 `False`
  - `trie.startsWith("app")` → 返回 `True`
  - `trie.insert("app")`
  - `trie.search("app")` → 返回 `True`

**提示：**
- `1 <= word.length, prefix.length <= 2000`
- `word` 和 `prefix` 仅由小写英文字母组成
- `insert`、`search` 和 `startsWith` 调用次数 **总计** 不超过 `3 * 10^4` 次

## 题意提炼
设计一种支持字符串插入、精确查找和前缀匹配的数据结构，使每次操作的时间复杂度只取决于当前字符串长度 $L$，即 **$O(L)$**，而与已插入的单词总数 $N$ 无关。

## 思路
### 1. 暴力做法与瓶颈
- **列表线性存储**：插入 $O(1)$，但 `search` 和 `startsWith` 都需要遍历全部 $N$ 个单词逐字符比较，时间高达 $O(N \cdot L)$；
- **哈希集合 `set`**：虽然能让 `search` 达到均摊 $O(L)$，但无法直接支持前缀查询。若把每个单词的所有前缀都存入另一张哈希表，单次插入就要切出 $L$ 个子串，耗时和空间都会膨胀到 $O(L^2)$，当 $L = 2000$ 时严重超标。

### 2. 核心切入点：共享公共前缀的多叉树（字符在边，结尾在点）
前缀树的核心思想是**把字符串的公共前缀合并为同一条从根出发的路径**。每个树节点 `TrieNode` 只需维护两个字段：
- `children`：字典 `dict[str, TrieNode]`，映射「下一个字符 → 子节点」；
- `is_end`：布尔标记，表示**是否有完整单词恰好结束于当前节点**。

基于这两个字段，三个接口完全共享同一套「沿字符逐层下沉」逻辑：
1. **`insert(word)`**：从 `root` 出发逐字符前进，若字符不在 `node.children` 中则新建子节点；走完最后一个字符后，令 `node.is_end = True`。
2. **抽离公共查找 `_find_node(prefix)`**：从 `root` 出发逐字符前进，中途任意字符缺失即返回 `None`，顺利走完则返回终点节点。
3. **`startsWith(prefix)`**：只需 `_find_node(prefix) is not None`（路径存在即可）。
4. **`search(word)`**：必须同时满足终点节点存在 **且** `node.is_end is True`（路径存在且曾作为完整单词插入）。

### 3. 手动推演示例
按题目示例依次操作：
1. `insert("apple")`：建链 `root -a-> n1 -p-> n2 -p-> n3 -l-> n4 -e-> n5`，将 `n5.is_end = True`（其余节点 `is_end = False`）；
2. `search("apple")`：沿 `a-p-p-l-e` 走到 `n5`，`n5.is_end == True` → 返回 **`True`**；
3. `search("app")`：沿 `a-p-p` 走到 `n3`，`n3.is_end == False` → 返回 **`False`**；
4. `startsWith("app")`：沿 `a-p-p` 走到 `n3`，节点非空 → 返回 **`True`**；
5. `insert("app")`：复用已有路径走到 `n3`，将其标记更新为 `n3.is_end = True`（保留其子节点 `n4`）；
6. `search("app")`：再次走到 `n3`，此时 `n3.is_end == True` → 返回 **`True`** ✅

### 4. 空间 / 时间优化与存储结构对比
- **哈希字典 `dict` vs 定长数组 `[None] * 26`**：
  - 题目限定仅含 26 个小写字母，用 `[None] * 26` 配合 `ord(ch) - ord('a')` 访问省去了哈希开销，在分支密集时常数略快，但每个节点固定占 26 个指针槽，稀疏长串下内存浪费明显；
  - 用 `dict` 按需分配子节点，在稀疏场景更省内存，且无需改动即可扩展到大小写或 Unicode 字符集。
- **`__slots__` 瘦身**：在 `TrieNode` 中声明 `__slots__ = ("children", "is_end")`，取消 Python 对象默认的 `__dict__`，在大规模建树（节点数达 $10^5$ 级）时可显著减少内存占用。

## 代码实现（Python）
```python
from typing import Optional


class TrieNode:
    __slots__ = ("children", "is_end")

    def __init__(self) -> None:
        self.children: dict[str, TrieNode] = {}
        self.is_end: bool = False


class Trie:
    def __init__(self) -> None:
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_end = True

    def _find_node(self, prefix: str) -> Optional[TrieNode]:
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return None
            node = node.children[ch]
        return node

    def search(self, word: str) -> bool:
        node = self._find_node(word)
        return node is not None and node.is_end

    def startsWith(self, prefix: str) -> bool:
        return self._find_node(prefix) is not None
```

- **时间复杂度**：单次 `insert`、`search`、`startsWith` 均为 $O(L)$，其中 $L$ 为当前输入字符串长度。
- **空间复杂度**：$O(T)$，其中 $T$ 为所有已插入字符串的字符总数（最坏无任何公共前缀时，每个字符对应一个新建节点）。

## 易错点 & 边界
- **混淆 `search` 与 `startsWith` 的判定条件**：插入 `"apple"` 后，`"app"` 对应的节点已经存在于树中，因此 `startsWith("app")` 为 `True`，但 `search("app")` 必须检查 `node.is_end` 才能正确返回 `False`。
- **插入前缀词时误覆写已有子树**：当树中已有 `"apple"` 再执行 `insert("app")` 时，只能复用已有路径并把终点 `is_end` 改为 `True`，切勿重新构造节点覆盖掉原有的 `children["l"]`。
- **切忌把 `children = {}` 写成类属性**：所有 `TrieNode` 实例必须各自在 `__init__` 中初始化独立的字典 `self.children = {}`，否则所有节点会共享同一个字典导致严重的串键错误。

## 关联题
- [139. 单词拆分](../15_Dynamic_Programming/06_139_Word_Break.md)（可结合 Trie 加速动态规划过程中的字典前缀匹配）
- [146. LRU 缓存](../08_Linked_Lists/14_146_LRU_Cache.md)（同为 Hot 100 高频数据结构设计题，考察结构抽象与接口封装）
