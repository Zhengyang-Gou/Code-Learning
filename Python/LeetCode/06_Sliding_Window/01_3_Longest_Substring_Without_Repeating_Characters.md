---
order: 23
id: 3
title: 无重复字符的最长子串
stage: 一、数组与基础算法
module: 06_Sliding_Window · 滑动窗口
difficulty: 中等
round1: false
round2: false
round3: false
url: https://leetcode.cn/problems/longest-substring-without-repeating-characters/
tags:
  - hot100
---

# 3. 无重复字符的最长子串

- **链接**：[力扣 3](https://leetcode.cn/problems/longest-substring-without-repeating-characters/)
- **难度**：中等
- **标签**：`滑动窗口` `哈希表` `字符串`

## 原题
给定一个字符串 `s` ，请你找出其中不含有重复字符的 **最长子串** 的长度。

**示例 1：**
- 输入：`s = "abcabcbb"`
- 输出：`3`（因为无重复字符的最长子串是 `"abc"`，所以其长度为 `3`）

**示例 2：**
- 输入：`s = "bbbbb"`
- 输出：`1`（因为无重复字符的最长子串是 `"b"`，所以其长度为 `1`）

**示例 3：**
- 输入：`s = "pwwkew"`
- 输出：`3`（因为无重复字符的最长子串是 `"wke"`，所以其长度为 `3`。注意答案必须是 **子串** 的长度，`"pwke"` 是一个子序列而非子串）

**提示：**
- `0 <= s.length <= 5 * 10^4`
- `s` 由英文字母、数字、符号和空格组成

## 题意提炼
在字符串 `s` 中寻找不含任何重复字符的**最长连续子串**的长度；要求在 $O(n)$ 时间、$O(|\Sigma|)$ 空间（$|\Sigma|$ 为字符集大小）内完成。

## 思路
### 1. 暴力做法与瓶颈
枚举每个起点 `i`，不断向右扩展终点 `j` 并用集合查重，遇到重复字符就停下，总时间复杂度 $O(n^2)$。当 `n <= 5 * 10^4` 时极易超时。瓶颈在于：起点 `i` 右移一位后，区间 `[i + 1, j - 1]` 明明已经确认无重复，却被重新扫描了一遍。

### 2. 核心切入点：不定长滑动窗口 + 哈希表记录最后出现位置
维护闭区间滑动窗口 `[left, right]`，始终保持如下核心不变量：
> **窗口 `[left, right]` 内的所有字符两两互不相同。**

当右端点 `right` 向右扩展时，对应的最左合法起点 `left` 只会**单调不减**（绝不会向左回退），因此可用双指针一次扫完：
1. 用哈希表 `last_pos` 记录每个字符**最近一次出现的下标**；
2. 遍历右指针 `right` 和当前字符 `ch = s[right]`：
   - 如果 `ch` 曾经出现过，并且上次出现的位置落在当前窗口内（即 `last_pos[ch] >= left`），说明发生冲突，直接把 `left` 一步跳到 `last_pos[ch] + 1`（等价于统一写 `left = max(left, last_pos[ch] + 1)`）；
   - 更新 `last_pos[ch] = right`；
   - 用当前合法窗口长度 `right - left + 1` 刷新最大答案 `ans`。

### 3. 手动推演示例
以 `s = "pwwkew"` 为例（初始 `left = 0, ans = 0, last_pos = {}`）：
1. `right = 0, ch = 'p'`：未出现 → `last_pos['p'] = 0`，窗口 `"p"`，`ans = 1`
2. `right = 1, ch = 'w'`：未出现 → `last_pos['w'] = 1`，窗口 `"pw"`，`ans = 2`
3. `right = 2, ch = 'w'`：上次在 `1 >= left(0)` → `left` 跳至 `1 + 1 = 2`，`last_pos['w'] = 2`，窗口 `"w"`，`ans = 2`
4. `right = 3, ch = 'k'`：未出现 → `last_pos['k'] = 3`，窗口 `"wk"`，`ans = 2`
5. `right = 4, ch = 'e'`：未出现 → `last_pos['e'] = 4`，窗口 `"wke"`，`ans = 3`
6. `right = 5, ch = 'w'`：上次在 `2 >= left(2)` → `left` 跳至 `2 + 1 = 3`，`last_pos['w'] = 5`，窗口 `"kew"`，`ans = 3` ✅

### 4. 对比：`set` 逐步收缩 vs `dict` 跳跃更新
- **`set` 逐步收缩**：遇到重复时 `while ch in window: window.remove(s[left]); left += 1`。左右指针各最多走 `n` 步，同样是 $O(n)$，且模板通用，容易迁移到更复杂的滑窗题。
- **`dict` 跳跃更新（推荐）**：直接通过 `last_pos[ch] + 1` 让 `left` 一步到位，省去内层 `while` 循环与集合删除操作，代码更简洁、运行常数更低。

## 代码实现（Python）
```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        last_pos: dict[str, int] = {}
        left = 0
        ans = 0

        for right, ch in enumerate(s):
            # 若 ch 在当前窗口内出现过，左边界直接跳到上次出现位置的下一位
            if ch in last_pos and last_pos[ch] >= left:
                left = last_pos[ch] + 1
            last_pos[ch] = right
            ans = max(ans, right - left + 1)

        return ans
```

- **时间复杂度**：$O(n)$，右指针线性遍历字符串一次，哈希表查询与更新均摊 $O(1)$。
- **空间复杂度**：$O(\min(n, |\Sigma|))$，哈希表最多存储字符集大小个键（ASCII 字符集下 $|\Sigma| \le 128$，可视为常数空间）。

## 易错点 & 边界
- **左边界绝不能往回退**：如果直接写成 `left = last_pos[ch] + 1` 而不判断 `last_pos[ch] >= left`（或不取 `max`），遇到 `"abba"` 在 `right = 3` 读到第二个 `'a'` 时，`last_pos['a'] = 0` 会把 `left` 从 `2` 倒退回 `1`，错误地把两个 `'b'` 重新包进窗口。
- **空字符串 `s = ""`**：`ans` 必须初始化为 `0`，循环不执行时自然返回 `0`，不要误初始化为 `1`。
- **字符集不限于小写字母**：题面明确包含数字、符号和空格，不能用长度 26 的数组做 `ord(ch) - ord('a')` 映射，应使用 `dict` 或长度为 128 的数组。

## 关联题
- [438. 找到字符串中所有字母异位词](02_438_Find_All_Anagrams_In_A_String.md)（从不定长滑窗过渡到定长滑窗 + 频次匹配）
- [76. 最小覆盖子串](../07_Substrings/03_76_Minimum_Window_Substring.md)（不定长滑动窗口的进阶难题，求满足覆盖条件的最短窗口）
