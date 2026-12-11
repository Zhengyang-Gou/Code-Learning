---
order: 71
id: 17
title: 电话号码的字母组合
stage: 三、非线性结构与搜索
module: 13_Backtracking · 回溯
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/letter-combinations-of-a-phone-number/
tags:
  - hot100
---

# 17. 电话号码的字母组合

- **链接**：[力扣 17](https://leetcode.cn/problems/letter-combinations-of-a-phone-number/)
- **难度**：中等
- **标签**：`回溯` `哈希表` `字符串`

## 原题
给定一个仅包含数字 `2-9` 的字符串，返回所有它能表示的字母组合。答案可以按 **任意顺序** 返回。

给出数字到字母的映射如下（与电话按键相同）。注意 `1` 不对应任何字母：
- `2`：`abc`、`3`：`def`、`4`：`ghi`、`5`：`jkl`
- `6`：`mno`、`7`：`pqrs`、`8`：`tuv`、`9`：`wxyz`

**示例 1：**
- 输入：`digits = "23"`
- 输出：`["ad","ae","af","bd","be","bf","cd","ce","cf"]`

**示例 2：**
- 输入：`digits = ""`
- 输出：`[]`

**示例 3：**
- 输入：`digits = "2"`
- 输出：`["a","b","c"]`

**提示：**
- `0 <= digits.length <= 4`
- `digits[i]` 是范围 `['2', '9']` 的一个数字

## 题意提炼
给定长度为 `n`（$0 \le n \le 4$）的数字字符串 `digits`，每位数字独立映射到 3 或 4 个字母，求这 `n` 个字母集合的**笛卡尔积**（全部长度等于 `n` 的拼接字符串），空串返回 `[]`。

## 思路
### 1. 暴力做法与瓶颈
如果输入固定是两位数字（如 `"23"`），两层嵌套 `for` 循环就能轻松写出所有组合；但输入长度 `n` 在运行时才确定，手写固定层数的循环无法扩展。需要借助递归（回溯）或队列迭代来动态展开 `n` 层循环。

### 2. 核心切入点：按位推进的多集合组合树
先对比一下它和前两题的结构差异：
- [46. 全排列](01_46_Permutations.md) 与 [78. 子集](02_78_Subsets.md) 都是**从同一个集合中反复挑选元素**，因此必须用 `used` 或 `start` 处理集合内去重；
- 本题是**从 `n` 个相互独立的集合中各选 1 个元素**——第 `index` 层递归只负责处理 `digits[index]` 对应的候选字母，各层之间互不干扰，因此**不需要 `used` 数组，也不存在跨层元素冲突**。

具体设计如下：
1. **建立映射表**：用字典 `PHONE` 保存 `'2' ~ '9'` 对应的字母串；
2. **特判空串**：如果 `digits` 为空，直接返回 `[]`（避免误产出一个空字符串 `[""]`）；
3. **回溯函数 `backtrack(index)`**：`index` 表示当前正在为 `digits[index]` 选择字母，`path` 保存前 `index` 位已选的字符列表：
   - **终止条件**：当 `index == len(digits)` 时，所有数字都已选完对应字母，将 `"".join(path)` 存入 `res` 并返回；
   - **枚举选择**：遍历 `ch in PHONE[digits[index]]`，执行 `path.append(ch)` → `backtrack(index + 1)` → `path.pop()`。

### 3. 手动推演示例
以 `digits = "23"`（`'2' -> "abc"`，`'3' -> "def"`）为例：
1. `backtrack(0)`：查 `'2'` 得 `"abc"`，选 `'a'` → `path = ['a']`
2. `backtrack(1)`：查 `'3'` 得 `"def"`，选 `'d'` → `path = ['a', 'd']`
3. `backtrack(2)`：`index == 2 == len(digits)` → 拼接并收集 `"ad"` ✅，返回
4. 撤销 `'d'`，继续选 `'e'`、`'f'` → 依次收集 `"ae"`、`"af"` ✅
5. 回溯撤销 `'a'`，回到第 0 层选 `'b'` → 依次收集 `"bd"`、`"be"`、`"bf"` ✅
6. 同理选 `'c'` → 收集 `"cd"`、`"ce"`、`"cf"` ✅，共 $3 \times 3 = 9$ 个组合。

### 4. 对比另一种思路：BFS / 迭代逐位扩展
也可以不写递归，用迭代方式逐位拼接：初始化 `res = [""]`，每读入一个数字 `d`，就把已有结果集扩展为 `[prefix + ch for prefix in res for ch in PHONE[d]]`。
- **迭代法**代码极短（约 5 行），没有函数调用栈开销，但在处理过程中需要在内存里同时保存整层中间前缀，额外空间为 $O(4^n)$；
- **回溯 DFS** 同一时刻只在内存里维护一条长度为 `n` 的路径 `path`，辅助空间仅 $O(n)$，在 `n` 更大或需要中途剪枝的变体中优势明显。

## 代码实现（Python）
```python
class Solution:
    def letterCombinations(self, digits: str) -> list[str]:
        if not digits:
            return []

        phone = {
            "2": "abc",
            "3": "def",
            "4": "ghi",
            "5": "jkl",
            "6": "mno",
            "7": "pqrs",
            "8": "tuv",
            "9": "wxyz",
        }
        n = len(digits)
        res: list[str] = []
        path: list[str] = []

        def backtrack(index: int) -> None:
            if index == n:
                res.append("".join(path))
                return

            for ch in phone[digits[index]]:
                path.append(ch)
                backtrack(index + 1)
                path.pop()

        backtrack(0)
        return res
```

- **时间复杂度**：$O(n \cdot 3^m \cdot 4^k)$（最坏 $O(n \cdot 4^n)$），其中 $m$ 为输入中对应 3 个字母的数字个数，$k$ 为对应 4 个字母的数字个数（$m + k = n$）。共有 $3^m \cdot 4^k$ 个合法组合，每个组合调用 `"".join(path)` 耗时 $O(n)$。
- **空间复杂度**：$O(n)$（不计返回值 `res` 占用的空间），递归栈深度与 `path` 长度均为 `n`，映射表 `phone` 为常数空间 $O(1)$。

## 易错点 & 边界
- **必须特判空输入 `digits = ""`**：如果不加 `if not digits: return []`，`backtrack(0)` 会立刻命中 `index == n` 从而把 `""` 加入 `res`，错误地返回 `[""]` 而非 `[]`。
- **核对按键 `7` 和 `9` 的字母个数**：电话键盘中 `7` 对应 4 个字母 `"pqrs"`，`8` 对应 3 个字母 `"tuv"`，`9` 对应 4 个字母 `"wxyz"`，手写字典时极易漏写 `'s'` 或 `'z'` 导致后续字母全错位。
- **用可变列表 `path` 收集字符再 `join`**：Python 字符串是不可变对象，如果每层递归都做 `cur_str + ch` 拼接，会在每个内部节点额外分配临时字符串；用 `list` 配合 `append / pop` 并在叶子统一 `"".join(path)` 是更标准的回溯写法。

## 关联题
- [78. 子集](02_78_Subsets.md)（单个集合内的元素组合，与本题的「多个独立集合求笛卡尔积」形成对比）
- [22. 括号生成](05_22_Generate_Parentheses.md)（同样按位置构造定长字符串，额外增加了左右括号合法性的剪枝约束）
