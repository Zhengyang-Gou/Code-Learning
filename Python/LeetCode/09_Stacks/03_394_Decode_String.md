---
order: 44
id: 394
title: 字符串解码
stage: 二、线性数据结构
module: 09_Stacks · 栈
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/decode-string/
tags:
  - hot100
---

# 394. 字符串解码

- **链接**：[力扣 394](https://leetcode.cn/problems/decode-string/)
- **难度**：中等
- **标签**：`栈` `字符串` `递归`

## 原题
给定一个经过编码的字符串，返回它解码后的字符串。

编码规则为：`k[encoded_string]`，表示其中方括号内部的 `encoded_string` 正好重复 `k` 次。注意 `k` 保证为正整数。

你可以认为输入字符串总是有效的；输入字符串中没有额外的空格，且输入的方括号总是符合格式要求的。

此外，你可以认为原始数据不包含数字，所有的数字只表示重复的次数 `k` ，例如不会出现像 `3a` 或 `2[4]` 的输入。

**示例 1：**
- 输入：`s = "3[a]2[bc]"`
- 输出：`"aaabcbc"`

**示例 2：**
- 输入：`s = "3[a2[c]]"`
- 输出：`"accaccacc"`

**示例 3：**
- 输入：`s = "2[abc]3[cd]ef"`
- 输出：`"abcabccdcdcdef"`

**提示：**
- `1 <= s.length <= 30`
- `s` 由小写英文字母、数字和方括号 `'[]'` 组成
- `s` 保证是一个 **有效** 的输入
- `s` 中所有整数的取值范围为 `[1, 300]`

## 题意提炼
将支持**任意多层嵌套**与**并列拼接**的 `k[str]` 压缩串还原为明文字符串；核心难点是处理多层括号的「由内向外」展开及多位整数 `k`，目标时空复杂度均为 $O(N + M)$（$M$ 为解码后输出串长度）。

## 思路
### 1. 暴力做法与瓶颈
如果通过循环查找最内层的一对 `[` 和 `]`，再往前解析数字 `k` 并替换整段子串，每解开一层括号都要重新扫描并构造整个字符串。嵌套较深时重复拷贝开销大，且处理并列与多位数边界非常容易出错。

### 2. 核心切入点：用辅助栈保存与恢复「外层上下文」
方括号天然构成嵌套作用域：每当遇到 `'['`，意味着要**暂停外层拼接、进入内层解码**；每当遇到 `']'`，意味着**当前内层已解码完成、需要乘以倍数 `k` 后接回外层前缀**。

维护两个当前层状态变量与一个栈：
- `cur_num`：当前正在累积的重复倍数（可能是多位数）；
- `cur_str`：当前层已经收集到的字符串片段列表（用 `list[str]` 替代反复字符串拼接）；
- `stack`：存放元组 `(外层前缀片段列表, 内层重复倍数)`。

从左到右扫描字符 `ch`，分为四种情况：
1. **数字**（`ch.isdigit()`）：累积多位数 `cur_num = cur_num * 10 + int(ch)`；
2. **左括号 `'['`**：保存当前现场 `stack.append((cur_str, cur_num))`，随即重置 `cur_str = []`、`cur_num = 0`，开始收集内层内容；
3. **右括号 `']'`**：弹出最近一层外层现场 `prev_str, k = stack.pop()`，将当前内层完整串 `"".join(cur_str)` 重复 `k` 次追加到 `prev_str` 末尾，并令 `cur_str = prev_str` 回到外层继续；
4. **普通字母**：直接 `cur_str.append(ch)`。

遍历完成后，`"".join(cur_str)` 即为最终结果。

### 3. 手动推演示例
以 `s = "3[a2[c]]"` 为例：
1. `ch = '3'`：`cur_num = 3`
2. `ch = '['`：压栈 `([], 3)`，重置 `cur_str = []`, `cur_num = 0` → `stack = [([], 3)]`
3. `ch = 'a'`：`cur_str = ['a']`
4. `ch = '2'`：`cur_num = 2`
5. `ch = '['`：压栈 `(['a'], 2)`，重置 `cur_str = []`, `cur_num = 0` → `stack = [([], 3), (['a'], 2)]`
6. `ch = 'c'`：`cur_str = ['c']`
7. `ch = ']'`：弹出 `(['a'], 2)`，将 `"c" * 2 = "cc"` 追加到 `['a']` → `cur_str = ['a', 'cc']`
8. `ch = ']'`：弹出 `([], 3)`，将 `"acc" * 3 = "accaccacc"` 追加到 `[]` → `cur_str = ['accaccacc']`
9. 返回 `"".join(cur_str) = "accaccacc"` ✅

### 4. 对比另一种解法：递归下降（DFS）
嵌套语法也可以写成递归函数 `dfs(i) -> (decoded_str, next_index)`：遇到 `'['` 就递归解码括号内部，遇到 `']'` 就返回当前层结果给调用方。递归本质上是把 `stack` 托管给了系统调用栈；**迭代辅助栈无需维护跨层下标指针，且没有递归栈溢出风险，是面试更稳妥的写法**。

## 代码实现（Python）
```python
class Solution:
    def decodeString(self, s: str) -> str:
        stack: list[tuple[list[str], int]] = []
        cur_str: list[str] = []
        cur_num = 0

        for ch in s:
            if ch.isdigit():
                cur_num = cur_num * 10 + int(ch)
            elif ch == "[":
                stack.append((cur_str, cur_num))
                cur_str = []
                cur_num = 0
            elif ch == "]":
                prev_str, k = stack.pop()
                prev_str.append("".join(cur_str) * k)
                cur_str = prev_str
            else:
                cur_str.append(ch)

        return "".join(cur_str)
```

- **时间复杂度**：$O(N + M)$，其中 $N$ 为输入串长度，$M$ 为解码后输出串长度；每个输入字符处理一次，借助列表收集避免每层反复复制外层前缀字符串。
- **空间复杂度**：$O(N + M)$，栈与字符串片段列表占用的总空间不超过解码结果长度与嵌套深度之和。

## 易错点 & 边界
- **多位数倍数 `k`**（如 `"100[leetcode]"`）：`k` 的范围高达 `300`，不能只取单个数字字符，必须通过 `cur_num = cur_num * 10 + int(ch)` 逐位累加。
- **遇到 `'['` 入栈后忘记重置变量**：若入栈后未把 `cur_str` 置空、`cur_num` 清零，外层字符和数字会残留在内层计算中，导致倍数错乱和重复拼接。
- **括号外的并列与尾随字符**（如 `"2[abc]3[cd]ef"`）：尾随的 `"ef"` 没有被方括号包裹，但因为出栈后始终把结果接回 `cur_str`，最后统一 `"".join(cur_str)` 可以无缝覆盖所有并列段与普通字符。

## 关联题
- [20. 有效的括号](01_20_Valid_Parentheses.md)（用栈匹配嵌套括号结构的基础模型）
- [22. 括号生成](../13_Backtracking/05_22_Generate_Parentheses.md)（从「解析嵌套括号」转向「递归构造合法括号」）
