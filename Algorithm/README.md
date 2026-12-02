# LeetCode Hot 100 学习路线与笔记

---

## 目录与进度总览

| 阶段 | 目录 | 模块 | 题数 | 说明 |
| --- | --- | --- | :---: | --- |
| 一、数组与基础算法 | [`01_Arrays`](01_Arrays/) | 普通数组 | 5 | 遍历、原地操作、区间、前缀/后缀积 |
| 一、数组与基础算法 | [`02_Matrix`](02_Matrix/) | 矩阵 | 4 | 二维模拟、原地标记、坐标变换 |
| 一、数组与基础算法 | [`03_Binary_Search`](03_Binary_Search/) | 二分查找 | 6 | 边界查找、旋转数组、二分进阶 |
| 一、数组与基础算法 | [`04_Hash_Tables`](04_Hash_Tables/) | 哈希 | 3 | 空间换时间、分组与去重 |
| 一、数组与基础算法 | [`05_Two_Pointers`](05_Two_Pointers/) | 双指针 | 4 | 快慢指针、对撞指针 |
| 一、数组与基础算法 | [`06_Sliding_Window`](06_Sliding_Window/) | 滑动窗口 | 2 | 不定长/定长同向窗口 |
| 一、数组与基础算法 | [`07_Substrings`](07_Substrings/) | 子串 | 3 | 前缀和 + 哈希、单调队列、覆盖窗口 |
| 二、线性数据结构 | [`08_Linked_Lists`](08_Linked_Lists/) | 链表 | 14 | 指针操作、虚拟头结点、LRU 缓存 |
| 二、线性数据结构 | [`09_Stacks`](09_Stacks/) | 栈 | 5 | 括号/解码、最小栈、单调栈 |
| 二、线性数据结构 | [`10_Heaps`](10_Heaps/) | 堆 | 3 | `heapq`、Top K、对顶堆 |
| 三、非线性结构与搜索 | [`11_Binary_Trees`](11_Binary_Trees/) | 二叉树 | 15 | 递归 DFS、层序 BFS、BST、LCA |
| 三、非线性结构与搜索 | [`12_Graphs`](12_Graphs/) | 图论 | 4 | 网格 DFS/BFS、拓扑排序、Trie |
| 三、非线性结构与搜索 | [`13_Backtracking`](13_Backtracking/) | 回溯 | 8 | 排列、子集、组合、切割、棋盘 |
| 四、最优化与综合收尾 | [`14_Greedy`](14_Greedy/) | 贪心算法 | 4 | 局部最优与区间覆盖 |
| 四、最优化与综合收尾 | [`15_Dynamic_Programming`](15_Dynamic_Programming/) | 动态规划（一维） | 10 | 线性 DP、完全/01 背包、LIS |
| 四、最优化与综合收尾 | [`16_Multidimensional_DP`](16_Multidimensional_DP/) | 多维动态规划 | 5 | 网格 DP、回文、LCS、编辑距离 |
| 四、最优化与综合收尾 | [`17_Tricks`](17_Tricks/) | 技巧 | 5 | 位运算、摩尔投票、三路划分 |

---

## 笔记约定

- **文件命名**：`<章内序号>_<力扣题号>_<Title_Case_Name>.md`，例如 `01_53_Maximum_Subarray.md`（兼顾章内由浅入深排序与力扣题号检索）。
- **单篇 `.md` 推荐结构**（详见 [`_template.md`](_template.md)）：
  - `# 题号. 题目名称` + 链接 / 难度 / 标签
  - `## 原题`（题面、示例、数据范围提示）
  - `## 题意提炼`（抽象问题 + 关键约束与目标复杂度）
  - `## 思路`（暴力与瓶颈 → 核心切入点 → 手动推演 → 空间/时间优化）
  - `## 代码实现（Python）`（统一使用 `class Solution:`，附时间/空间复杂度）
  - `## 易错点 & 边界`
  - `## 关联题`（Obsidian 相对链接）
- 简单题若一眼秒杀，可只在下方清单打勾，不必每题都写完整笔记。

---

## 完整进度清单（0 / 100）

### 01_Arrays（普通数组 · 5 题）
- [ ] [53. 最大子数组和](01_Arrays/01_53_Maximum_Subarray.md) · [力扣](https://leetcode.cn/problems/maximum-subarray/)（中等）
- [ ] [56. 合并区间](01_Arrays/02_56_Merge_Intervals.md) · [力扣](https://leetcode.cn/problems/merge-intervals/)（中等）
- [ ] [189. 轮转数组](01_Arrays/03_189_Rotate_Array.md) · [力扣](https://leetcode.cn/problems/rotate-array/)（中等）
- [ ] [238. 除自身以外数组的乘积](01_Arrays/04_238_Product_Of_Array_Except_Self.md) · [力扣](https://leetcode.cn/problems/product-of-array-except-self/)（中等）
- [ ] [41. 缺失的第一个正数](01_Arrays/05_41_First_Missing_Positive.md) · [力扣](https://leetcode.cn/problems/first-missing-positive/)（困难）

### 02_Matrix（矩阵 · 4 题）
- [ ] [73. 矩阵置零](02_Matrix/01_73_Set_Matrix_Zeroes.md) · [力扣](https://leetcode.cn/problems/set-matrix-zeroes/)（中等）
- [ ] [54. 螺旋矩阵](02_Matrix/02_54_Spiral_Matrix.md) · [力扣](https://leetcode.cn/problems/spiral-matrix/)（中等）
- [ ] [48. 旋转图像](02_Matrix/03_48_Rotate_Image.md) · [力扣](https://leetcode.cn/problems/rotate-image/)（中等）
- [ ] [240. 搜索二维矩阵 II](02_Matrix/04_240_Search_A_2D_Matrix_II.md) · [力扣](https://leetcode.cn/problems/search-a-2d-matrix-ii/)（中等）

### 03_Binary_Search（二分查找 · 6 题）
- [ ] [35. 搜索插入位置](03_Binary_Search/01_35_Search_Insert_Position.md) · [力扣](https://leetcode.cn/problems/search-insert-position/)（简单）
- [ ] [74. 搜索二维矩阵](03_Binary_Search/02_74_Search_A_2D_Matrix.md) · [力扣](https://leetcode.cn/problems/search-a-2d-matrix/)（中等）
- [ ] [34. 在排序数组中查找元素的第一个和最后一个位置](03_Binary_Search/03_34_Find_First_And_Last_Position_Of_Element_In_Sorted_Array.md) · [力扣](https://leetcode.cn/problems/find-first-and-last-position-of-element-in-sorted-array/)（中等）
- [ ] [33. 搜索旋转排序数组](03_Binary_Search/04_33_Search_In_Rotated_Sorted_Array.md) · [力扣](https://leetcode.cn/problems/search-in-rotated-sorted-array/)（中等）
- [ ] [153. 寻找旋转排序数组中的最小值](03_Binary_Search/05_153_Find_Minimum_In_Rotated_Sorted_Array.md) · [力扣](https://leetcode.cn/problems/find-minimum-in-rotated-sorted-array/)（中等）
- [ ] [4. 寻找两个正序数组的中位数](03_Binary_Search/06_4_Median_Of_Two_Sorted_Arrays.md) · [力扣](https://leetcode.cn/problems/median-of-two-sorted-arrays/)（困难）

### 04_Hash_Tables（哈希 · 3 题）
- [ ] [1. 两数之和](04_Hash_Tables/01_1_Two_Sum.md) · [力扣](https://leetcode.cn/problems/two-sum/)（简单）
- [ ] [49. 字母异位词分组](04_Hash_Tables/02_49_Group_Anagrams.md) · [力扣](https://leetcode.cn/problems/group-anagrams/)（中等）
- [ ] [128. 最长连续序列](04_Hash_Tables/03_128_Longest_Consecutive_Sequence.md) · [力扣](https://leetcode.cn/problems/longest-consecutive-sequence/)（中等）

### 05_Two_Pointers（双指针 · 4 题）
- [ ] [283. 移动零](05_Two_Pointers/01_283_Move_Zeroes.md) · [力扣](https://leetcode.cn/problems/move-zeroes/)（简单）
- [ ] [11. 盛最多水的容器](05_Two_Pointers/02_11_Container_With_Most_Water.md) · [力扣](https://leetcode.cn/problems/container-with-most-water/)（中等）
- [ ] [15. 三数之和](05_Two_Pointers/03_15_3Sum.md) · [力扣](https://leetcode.cn/problems/3sum/)（中等）
- [ ] [42. 接雨水](05_Two_Pointers/04_42_Trapping_Rain_Water.md) · [力扣](https://leetcode.cn/problems/trapping-rain-water/)（困难） *(学完 `09_Stacks` 后可回头对照单调栈解法)*

### 06_Sliding_Window（滑动窗口 · 2 题）
- [ ] [3. 无重复字符的最长子串](06_Sliding_Window/01_3_Longest_Substring_Without_Repeating_Characters.md) · [力扣](https://leetcode.cn/problems/longest-substring-without-repeating-characters/)（中等）
- [ ] [438. 找到字符串中所有字母异位词](06_Sliding_Window/02_438_Find_All_Anagrams_In_A_String.md) · [力扣](https://leetcode.cn/problems/find-all-anagrams-in-a-string/)（中等）

### 07_Substrings（子串 · 3 题）
- [ ] [560. 和为 K 的子数组](07_Substrings/01_560_Subarray_Sum_Equals_K.md) · [力扣](https://leetcode.cn/problems/subarray-sum-equals-k/)（中等）
- [ ] [239. 滑动窗口最大值](07_Substrings/02_239_Sliding_Window_Maximum.md) · [力扣](https://leetcode.cn/problems/sliding-window-maximum/)（困难） *(单调队列，一刷可先跳过，学完 `09_Stacks` 再补)*
- [ ] [76. 最小覆盖子串](07_Substrings/03_76_Minimum_Window_Substring.md) · [力扣](https://leetcode.cn/problems/minimum-window-substring/)（困难）

### 08_Linked_Lists（链表 · 14 题）
- [ ] [160. 相交链表](08_Linked_Lists/01_160_Intersection_Of_Two_Linked_Lists.md) · [力扣](https://leetcode.cn/problems/intersection-of-two-linked-lists/)（简单）
- [ ] [206. 反转链表](08_Linked_Lists/02_206_Reverse_Linked_List.md) · [力扣](https://leetcode.cn/problems/reverse-linked-list/)（简单）
- [ ] [234. 回文链表](08_Linked_Lists/03_234_Palindrome_Linked_List.md) · [力扣](https://leetcode.cn/problems/palindrome-linked-list/)（简单）
- [ ] [141. 环形链表](08_Linked_Lists/04_141_Linked_List_Cycle.md) · [力扣](https://leetcode.cn/problems/linked-list-cycle/)（简单）
- [ ] [142. 环形链表 II](08_Linked_Lists/05_142_Linked_List_Cycle_II.md) · [力扣](https://leetcode.cn/problems/linked-list-cycle-ii/)（中等）
- [ ] [21. 合并两个有序链表](08_Linked_Lists/06_21_Merge_Two_Sorted_Lists.md) · [力扣](https://leetcode.cn/problems/merge-two-sorted-lists/)（简单）
- [ ] [2. 两数相加](08_Linked_Lists/07_2_Add_Two_Numbers.md) · [力扣](https://leetcode.cn/problems/add-two-numbers/)（中等）
- [ ] [19. 删除链表的倒数第 N 个结点](08_Linked_Lists/08_19_Remove_Nth_Node_From_End_Of_List.md) · [力扣](https://leetcode.cn/problems/remove-nth-node-from-end-of-list/)（中等）
- [ ] [24. 两两交换链表中的节点](08_Linked_Lists/09_24_Swap_Nodes_In_Pairs.md) · [力扣](https://leetcode.cn/problems/swap-nodes-in-pairs/)（中等）
- [ ] [25. K 个一组翻转链表](08_Linked_Lists/10_25_Reverse_Nodes_In_K_Group.md) · [力扣](https://leetcode.cn/problems/reverse-nodes-in-k-group/)（困难）
- [ ] [138. 随机链表的复制](08_Linked_Lists/11_138_Copy_List_With_Random_Pointer.md) · [力扣](https://leetcode.cn/problems/copy-list-with-random-pointer/)（中等）
- [ ] [148. 排序链表](08_Linked_Lists/12_148_Sort_List.md) · [力扣](https://leetcode.cn/problems/sort-list/)（中等）
- [ ] [23. 合并 K 个升序链表](08_Linked_Lists/13_23_Merge_K_Sorted_Lists.md) · [力扣](https://leetcode.cn/problems/merge-k-sorted-lists/)（困难） *(可用分治，学完 `10_Heaps` 后再对照优先队列解法)*
- [ ] [146. LRU 缓存](08_Linked_Lists/14_146_LRU_Cache.md) · [力扣](https://leetcode.cn/problems/lru-cache/)（中等）

### 09_Stacks（栈 · 5 题）
- [ ] [20. 有效的括号](09_Stacks/01_20_Valid_Parentheses.md) · [力扣](https://leetcode.cn/problems/valid-parentheses/)（简单）
- [ ] [155. 最小栈](09_Stacks/02_155_Min_Stack.md) · [力扣](https://leetcode.cn/problems/min-stack/)（中等）
- [ ] [394. 字符串解码](09_Stacks/03_394_Decode_String.md) · [力扣](https://leetcode.cn/problems/decode-string/)（中等）
- [ ] [739. 每日温度](09_Stacks/04_739_Daily_Temperatures.md) · [力扣](https://leetcode.cn/problems/daily-temperatures/)（中等）
- [ ] [84. 柱状图中最大的矩形](09_Stacks/05_84_Largest_Rectangle_In_Histogram.md) · [力扣](https://leetcode.cn/problems/largest-rectangle-in-histogram/)（困难）

### 10_Heaps（堆 · 3 题）
- [ ] [215. 数组中的第 K 个最大元素](10_Heaps/01_215_Kth_Largest_Element_In_An_Array.md) · [力扣](https://leetcode.cn/problems/kth-largest-element-in-an-array/)（中等）
- [ ] [347. 前 K 个高频元素](10_Heaps/02_347_Top_K_Frequent_Elements.md) · [力扣](https://leetcode.cn/problems/top-k-frequent-elements/)（中等）
- [ ] [295. 数据流的中位数](10_Heaps/03_295_Find_Median_From_Data_Stream.md) · [力扣](https://leetcode.cn/problems/find-median-from-data-stream/)（困难）

### 11_Binary_Trees（二叉树 · 15 题）
- [ ] [94. 二叉树的中序遍历](11_Binary_Trees/01_94_Binary_Tree_Inorder_Traversal.md) · [力扣](https://leetcode.cn/problems/binary-tree-inorder-traversal/)（简单）
- [ ] [104. 二叉树的最大深度](11_Binary_Trees/02_104_Maximum_Depth_Of_Binary_Tree.md) · [力扣](https://leetcode.cn/problems/maximum-depth-of-binary-tree/)（简单）
- [ ] [226. 翻转二叉树](11_Binary_Trees/03_226_Invert_Binary_Tree.md) · [力扣](https://leetcode.cn/problems/invert-binary-tree/)（简单）
- [ ] [101. 对称二叉树](11_Binary_Trees/04_101_Symmetric_Tree.md) · [力扣](https://leetcode.cn/problems/symmetric-tree/)（简单）
- [ ] [543. 二叉树的直径](11_Binary_Trees/05_543_Diameter_Of_Binary_Tree.md) · [力扣](https://leetcode.cn/problems/diameter-of-binary-tree/)（简单）
- [ ] [102. 二叉树的层序遍历](11_Binary_Trees/06_102_Binary_Tree_Level_Order_Traversal.md) · [力扣](https://leetcode.cn/problems/binary-tree-level-order-traversal/)（中等）
- [ ] [108. 将有序数组转换为二叉搜索树](11_Binary_Trees/07_108_Convert_Sorted_Array_To_Binary_Search_Tree.md) · [力扣](https://leetcode.cn/problems/convert-sorted-array-to-binary-search-tree/)（简单）
- [ ] [98. 验证二叉搜索树](11_Binary_Trees/08_98_Validate_Binary_Search_Tree.md) · [力扣](https://leetcode.cn/problems/validate-binary-search-tree/)（中等）
- [ ] [230. 二叉搜索树中第 K 小的元素](11_Binary_Trees/09_230_Kth_Smallest_Element_In_A_BST.md) · [力扣](https://leetcode.cn/problems/kth-smallest-element-in-a-bst/)（中等）
- [ ] [199. 二叉树的右视图](11_Binary_Trees/10_199_Binary_Tree_Right_Side_View.md) · [力扣](https://leetcode.cn/problems/binary-tree-right-side-view/)（中等）
- [ ] [114. 二叉树展开为链表](11_Binary_Trees/11_114_Flatten_Binary_Tree_To_Linked_List.md) · [力扣](https://leetcode.cn/problems/flatten-binary-tree-to-linked-list/)（中等）
- [ ] [105. 从前序与中序遍历序列构造二叉树](11_Binary_Trees/12_105_Construct_Binary_Tree_From_Preorder_And_Inorder_Traversal.md) · [力扣](https://leetcode.cn/problems/construct-binary-tree-from-preorder-and-inorder-traversal/)（中等）
- [ ] [437. 路径总和 III](11_Binary_Trees/13_437_Path_Sum_III.md) · [力扣](https://leetcode.cn/problems/path-sum-iii/)（中等）
- [ ] [236. 二叉树的最近公共祖先](11_Binary_Trees/14_236_Lowest_Common_Ancestor_Of_A_Binary_Tree.md) · [力扣](https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-tree/)（中等）
- [ ] [124. 二叉树中的最大路径和](11_Binary_Trees/15_124_Binary_Tree_Maximum_Path_Sum.md) · [力扣](https://leetcode.cn/problems/binary-tree-maximum-path-sum/)（困难）

### 12_Graphs（图论 · 4 题）
- [ ] [200. 岛屿数量](12_Graphs/01_200_Number_Of_Islands.md) · [力扣](https://leetcode.cn/problems/number-of-islands/)（中等）
- [ ] [994. 腐烂的橘子](12_Graphs/02_994_Rotting_Oranges.md) · [力扣](https://leetcode.cn/problems/rotting-oranges/)（中等）
- [ ] [207. 课程表](12_Graphs/03_207_Course_Schedule.md) · [力扣](https://leetcode.cn/problems/course-schedule/)（中等）
- [ ] [208. 实现 Trie (前缀树)](12_Graphs/04_208_Implement_Trie_Prefix_Tree.md) · [力扣](https://leetcode.cn/problems/implement-trie-prefix-tree/)（中等）

### 13_Backtracking（回溯 · 8 题）
- [ ] [46. 全排列](13_Backtracking/01_46_Permutations.md) · [力扣](https://leetcode.cn/problems/permutations/)（中等）
- [ ] [78. 子集](13_Backtracking/02_78_Subsets.md) · [力扣](https://leetcode.cn/problems/subsets/)（中等）
- [ ] [17. 电话号码的字母组合](13_Backtracking/03_17_Letter_Combinations_Of_A_Phone_Number.md) · [力扣](https://leetcode.cn/problems/letter-combinations-of-a-phone-number/)（中等）
- [ ] [39. 组合总和](13_Backtracking/04_39_Combination_Sum.md) · [力扣](https://leetcode.cn/problems/combination-sum/)（中等）
- [ ] [22. 括号生成](13_Backtracking/05_22_Generate_Parentheses.md) · [力扣](https://leetcode.cn/problems/generate-parentheses/)（中等）
- [ ] [79. 单词搜索](13_Backtracking/06_79_Word_Search.md) · [力扣](https://leetcode.cn/problems/word-search/)（中等）
- [ ] [131. 分割回文串](13_Backtracking/07_131_Palindrome_Partitioning.md) · [力扣](https://leetcode.cn/problems/palindrome-partitioning/)（中等）
- [ ] [51. N 皇后](13_Backtracking/08_51_N_Queens.md) · [力扣](https://leetcode.cn/problems/n-queens/)（困难）

### 14_Greedy（贪心算法 · 4 题）
- [ ] [121. 买卖股票的最佳时机](14_Greedy/01_121_Best_Time_To_Buy_And_Sell_Stock.md) · [力扣](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock/)（简单）
- [ ] [55. 跳跃游戏](14_Greedy/02_55_Jump_Game.md) · [力扣](https://leetcode.cn/problems/jump-game/)（中等）
- [ ] [45. 跳跃游戏 II](14_Greedy/03_45_Jump_Game_II.md) · [力扣](https://leetcode.cn/problems/jump-game-ii/)（中等）
- [ ] [763. 划分字母区间](14_Greedy/04_763_Partition_Labels.md) · [力扣](https://leetcode.cn/problems/partition-labels/)（中等）

### 15_Dynamic_Programming（动态规划 · 10 题）
- [ ] [70. 爬楼梯](15_Dynamic_Programming/01_70_Climbing_Stairs.md) · [力扣](https://leetcode.cn/problems/climbing-stairs/)（简单）
- [ ] [118. 杨辉三角](15_Dynamic_Programming/02_118_Pascals_Triangle.md) · [力扣](https://leetcode.cn/problems/pascals-triangle/)（简单）
- [ ] [198. 打家劫舍](15_Dynamic_Programming/03_198_House_Robber.md) · [力扣](https://leetcode.cn/problems/house-robber/)（中等）
- [ ] [279. 完全平方数](15_Dynamic_Programming/04_279_Perfect_Squares.md) · [力扣](https://leetcode.cn/problems/perfect-squares/)（中等）
- [ ] [322. 零钱兑换](15_Dynamic_Programming/05_322_Coin_Change.md) · [力扣](https://leetcode.cn/problems/coin-change/)（中等）
- [ ] [139. 单词拆分](15_Dynamic_Programming/06_139_Word_Break.md) · [力扣](https://leetcode.cn/problems/word-break/)（中等）
- [ ] [300. 最长递增子序列](15_Dynamic_Programming/07_300_Longest_Increasing_Subsequence.md) · [力扣](https://leetcode.cn/problems/longest-increasing-subsequence/)（中等）
- [ ] [152. 乘积最大子数组](15_Dynamic_Programming/08_152_Maximum_Product_Subarray.md) · [力扣](https://leetcode.cn/problems/maximum-product-subarray/)（中等）
- [ ] [416. 分割等和子集](15_Dynamic_Programming/09_416_Partition_Equal_Subset_Sum.md) · [力扣](https://leetcode.cn/problems/partition-equal-subset-sum/)（中等）
- [ ] [32. 最长有效括号](15_Dynamic_Programming/10_32_Longest_Valid_Parentheses.md) · [力扣](https://leetcode.cn/problems/longest-valid-parentheses/)（困难）

### 16_Multidimensional_DP（多维动态规划 · 5 题）
- [ ] [62. 不同路径](16_Multidimensional_DP/01_62_Unique_Paths.md) · [力扣](https://leetcode.cn/problems/unique-paths/)（中等）
- [ ] [64. 最小路径和](16_Multidimensional_DP/02_64_Minimum_Path_Sum.md) · [力扣](https://leetcode.cn/problems/minimum-path-sum/)（中等）
- [ ] [5. 最长回文子串](16_Multidimensional_DP/03_5_Longest_Palindromic_Substring.md) · [力扣](https://leetcode.cn/problems/longest-palindromic-substring/)（中等）
- [ ] [1143. 最长公共子序列](16_Multidimensional_DP/04_1143_Longest_Common_Subsequence.md) · [力扣](https://leetcode.cn/problems/longest-common-subsequence/)（中等）
- [ ] [72. 编辑距离](16_Multidimensional_DP/05_72_Edit_Distance.md) · [力扣](https://leetcode.cn/problems/edit-distance/)（中等）

### 17_Tricks（技巧 · 5 题）
- [ ] [136. 只出现一次的数字](17_Tricks/01_136_Single_Number.md) · [力扣](https://leetcode.cn/problems/single-number/)（简单）
- [ ] [169. 多数元素](17_Tricks/02_169_Majority_Element.md) · [力扣](https://leetcode.cn/problems/majority-element/)（简单）
- [ ] [75. 颜色分类](17_Tricks/03_75_Sort_Colors.md) · [力扣](https://leetcode.cn/problems/sort-colors/)（中等）
- [ ] [31. 下一个排列](17_Tricks/04_31_Next_Permutation.md) · [力扣](https://leetcode.cn/problems/next-permutation/)（中等）
- [ ] [287. 寻找重复数](17_Tricks/05_287_Find_The_Duplicate_Number.md) · [力扣](https://leetcode.cn/problems/find-the-duplicate-number/)（中等）
