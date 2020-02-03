# Dynamic Programming
**Dynamic Programming** is a method for solving a complex problem by breaking it down into a collection of simpler subproblems, solving each of those subproblems just once, and storing their solutions using a memory-based data structure (array, map, etc). Each of the subproblem solutions is indexed in some way, typically based on the values of its input parameters, so as to facilitate its lookup. So the next time the same subproblem occurs, instead of recomputing its solution, one simply looks up the previously computed solution, thereby saving computation time. This technique of storing solutions to subproblems instead of recomputing them is called memoization.

[How should I explain dynamic programming to a 4-year-old?](https://www.quora.com/How-should-I-explain-dynamic-programming-to-a-4-year-old/answer/Jonathan-Paulson)
## e.g. [Triangle](https://www.lintcode.com/problem/triangle/description)
> Given a triangle, find the minimum path sum from top to bottom. Each step you may move to adjacent numbers on the row below.

> Input the following triangle:  
[  
     [2],  
    [3,4],  
   [6,5,7],  
  [4,1,8,3]  
]  
Output: 11  
Explanation: The minimum path sum from top to bottom is 11 (i.e., 2 + 3 + 5 + 1 = 11).

```python
class Solution:
    """
    @param triangle: a list of lists of integers
    @return: An integer, minimum path sum
    """
    # traverse
    def minimumTotal(self, triangle):
        self.minimum = float("inf")
        self.traverse(triangle, 0, 0, 0)
        return self.minimum 
    def traverse(self, triangle, x, y, path_sum):
        if x == len(triangle):
            self.minimum = min(path_sum, self.minimum)
            return
        self.traverse(triangle, x + 1, y, path_sum + triangle[x][y])
        self.traverse(triangle, x + 1, y + 1, path_sum + triangle[x][y])
```
```python
class Solution:
    """
    @param triangle: a list of lists of integers
    @return: An integer, minimum path sum
    """
    # divide conquer
    def minimumTotal(self, triangle):
        return self.divide_conquer(triangle, 0, 0)
    def divide_conquer(self, triangle, x, y):
        if x == len(triangle):
            return 0
        left = self.divide_conquer(triangle, x + 1, y)
        right = self.divide_conquer(triangle, x + 1, y + 1)
        return min(left, right) + triangle[x][y]
```
This triangle looks like a binary tree, and we can also use similar methods such as  **traverse** and **divide conquer** to solve it. However, the time complexity is totally different. For binary tree, it is `O(n)` if `n` is the number of leaf nodes or the number of paths. For **triangle**, it is `O(2^n)` if `n` is the number of leaf nodes or the number of the depth of the triangle, and the number of paths is `2^n`. 

From this problem, we find there is recomputation in triangle and not in binary tree if we use these two methods. The difference between **DP** and **DC** is recomputation, so we can use **memoization** to optimize the solution. (**memoization** is an implementation of DP)
```python
class Solution:
    def minimumTotal(self, triangle):
        return self.divide_conquer(triangle, 0, 0, {})
    def divide_conquer(self, triangle, x, y, memo):
        if x == len(triangle):
            return 0
        if (x, y) in memo:
            return memo[(x, y)]
        left = self.divide_conquer(triangle, x + 1, y, memo)
        right = self.divide_conquer(triangle, x + 1, y + 1, memo)
        memo[(x, y)] = min(left, right) + triangle[x][y]
        return memo[(x, y)]
``` 
Now, the time complexity is `O(n^2)`, because memoization search try to find all nodes instead of all paths.

What kind of functions can use **memoization**?  
1. The function should **return** something
1. The function should be a **pure function**

**Memoization** is like **cache** is system design. **Memoization** is good at turning a **NP** to **P**.

Three situations for using **DP**:
1. To find minima or maxima (min/max)
1. To find the number of possible ways (sum)
1. To find availability, true of false (or)

Three situations for not using **DP**:
1. To find all specific ways (DFS)
1. When the input is unordered
1. The time complexity of brute force is already a polynomial  
## e.g. [Wildcard Matching](https://www.lintcode.com/problem/wildcard-matching/)
>Implement wildcard pattern matching with support for `'?'` and `'*'`.  
>* `'?'` Matches any single character.
>* `'*'` Matches any sequence of characters (including the empty sequence).  
>The matching should cover the entire input string (not partial).

> Input:  
"ab"  
"?\*"  
Output: true  
Explanation: '?' -> 'a' '\*' -> 'b'
```python
class Solution:
    """
    @param s: A string 
    @param p: A string includes "?" and "*"
    @return: is Match?
    """
    def isMatch(self, s, p):
        return self.helper(s, 0, p, 0, {})
    def helper(self, s, i, p, j, memo):
        if (i, j) in memo:
            return memo[(i, j)]
        if len(s) == i:
            for index in range(j, len(p)):
                if p[index] != '*':
                    return False 
            return True 
        if len(p) == j:
            return False
        if p[j] == '*':
            match = self.helper(s, i, p, j + 1, memo) or self.helper(s, i + 1, p, j, memo)
        else:
            match = self.isCharMatch(s[i], p[j]) and self.helper(s, i + 1, p, j + 1, memo)
        memo[(i, j)] = match 
        return memo[(i, j)]
    def isCharMatch(self, a, b):
        return a == b or b == '?'
```
This problem belongs to **two arrays DP** and it asks to find availability.
## e.g. [Regular Expression Matching](http://www.lintcode.com/problem/regular-expression-matching/description)
> Implement regular expression matching with support for '.' and '*'.  
>* '.' Matches any single character.  
>* '*' Matches zero or more of the preceding element.  
>The matching should cover the entire input string (not partial).  
The function prototype should be:  
bool isMatch(string s, string p)  

>Input："aa"，"a*"  
Output：true  
Explanation：  
'*' can repeat a
```python
class Solution:
    """
    @param s: A string 
    @param p: A string includes "." and "*"
    @return: A boolean
    """
    def isMatch(self, s, p):
        return self.helper(s, 0, p, 0, {})
    def helper(self, s, i, p, j, memo):
        if (i, j) in memo:
            return memo[(i, j)]
        if len(s) == i:
            return self.isEmpty(p[j:])
        if len(p) == j:
            return False
        if j + 1 < len(p) and p[j + 1] == '*':
            match = self.helper(s, i, p, j + 2, memo) or (self.helper(s, i + 1, p, j, memo) and self.isCharMatch(s[i], p[j]))
        else:
            match = self.isCharMatch(s[i], p[j]) and self.helper(s, i + 1, p, j + 1, memo)
        memo[(i, j)] = match 
        return memo[(i, j)]
    def isCharMatch(self, a, b):
        return a == b or b == '.'
    def isEmpty(self, p):
        if len(p) % 2 == 1:
            return False 
        for i in range(len(p) // 2):
            if p[2 * i + 1] != '*':
                return False 
        return True
```
## e.g.[Word Break](https://www.lintcode.com/problem/word-break/)
>Given a string s and a dictionary of words dict, determine if s can be broken into a space-separated sequence of one or more dictionary words.

>Input:  "lintcode", ["lint", "code"]  
	Output:  true
```python
This problem asks availability, so **DP** can be used.
class Solution:
    """
    @param: s: A string
    @param: dict: A dictionary of words dict
    @return: A boolean
    """
    def wordBreak(self, s, dict):
        if not dict:
            return not s 
        max_length = max(len(word) for word in dict)
        return self.helper(s, dict, {}, max_length)
    def helper(self, s, dict, memo, max_length):
        if s in memo:
            return memo[s]
        if not s:
            return True
        for i in range(1, max_length + 1):
            word = s[:i]
            if word in dict and self.helper(s[i:], dict, memo, max_length):
                memo[s] = True
                return memo[s] 
        memo[s] = False
        return memo[s]
```
This method uses **memoization** and recursion, so it may cause **StackOverflow** if `len(s)` is too big and the recursion depth is too high. We can use iteration method to solve this.
```python
class Solution:
    """
    @param: s: A string
    @param: dict: A dictionary of words dict
    @return: A boolean
    """
    def wordBreak(self, s, dict):
        if not dict:
            return not s 
        max_length = max(len(word) for word in dict)
        dp = [False] * (len(s) + 1) # dp[i] means if s[:i] can be divided
        dp[0] = True # s[:0] is ""
        for i in range(1, len(s) + 1):
            for j in range(min(i, max_length) + 1):
                if dp[i - j] and s[i - j:i] in dict:
                    dp[i] = True 
                    break 
        return dp[-1]
```
**Memoization Search** is the **recursive** dynamic programming. **Multiple loops** is the **iterative** dynamic programming.

None|Memoization search|Multiple loops
-|------------------|----------------
pros|Comes from recursion (DC), easy to achieve|No StackOverflow, can optimize space
cons|easy to StackOverflow|Iteration condition and order are difficult

What's more, all parts of **Multiple loops** correspond to the parts of **recursion**.

DP|Recursion
--|---------
**State**, using dp[i] or dp[i][j] to represent the answer of some subproblem under some specific conditions.|**Definition**, the function signature contains input arguments and output
**Function**, dp[i][j]=some smaller states to do max/min/sum/or operations.|**拆解**, how big problem can be divided into some small problems
**Initialize**, such as dp[i][0], dp[0][0].|**Exit**, when recursive function terminate
**Answer**, f[n][m] or max(f[n])|**调用**, recursive function called first time

For problem **Triangle**
```python
# multiple loops, top down
class Solution:
    """
    @param triangle: a list of lists of integers
    @return: An integer, minimum path sum
    """
    def minimumTotal(self, triangle):
        dp = [[0] * (i + 1) for i in range(len(triangle))]
        dp[0][0] = triangle[0][0]
        for i in range(1, len(triangle)):
            dp[i][0] = dp[i - 1][0] + triangle[i][0]
            dp[i][i] = dp[i - 1][i - 1] + triangle[i][i]
        for i in range(2, len(triangle)):
            for j in range(1, i):
                dp[i][j] = min(dp[i - 1][j - 1], dp[i - 1][j]) + triangle[i][j]
        return min(dp[-1])
```
```python
# multiple loops, bottom multiple
class Solution:
    """
    @param triangle: a list of lists of integers
    @return: An integer, minimum path sum
    """
    def minimumTotal(self, triangle):
        n = len(triangle)
        dp = [[0] * (i + 1) for i in range(n)]
        for i in range(n):
            dp[-1][i] = triangle[-1][i]
        for i in range(n - 2, -1, -1):
            for j in range(i + 1):
                dp[i][j] = min(dp[i + 1][j], dp[i + 1][j + 1]) + triangle[i][j]
        return dp[0][0]
```


## e.g.[Word Break III](https://www.lintcode.com/problem/word-break-iii/description)
>Give a dictionary of words and a sentence with all whitespace removed, return the number of sentences you can form by inserting whitespaces to the sentence so that each word can be found in the dictionary.

>Input:  
"CatMat"  
["Cat", "Mat", "Ca", "tM", "at", "C", "Dog", "og", "Do"]  
Output: 3  
Explanation:  
we can form 3 sentences, as follows:  
"CatMat" = "Cat" + "Mat"  
"CatMat" = "Ca" + "tM" + "at"  
"CatMat" = "C" + "at" + "Mat"  
This problem asks the number of possible ways, so *DP* can be used.
```python
class Solution:
    """
    @param: : A string
    @param: : A set of word
    @return: the number of possible sentences.
    """

    def wordBreak3(self, s, dict):
        max_length = 0
        lower_dict = set()
        for word in dict:
            max_length = max(max_length, len(word))
            lower_dict.add(word.lower())
        return self.helper(s.lower(), lower_dict, {}, max_length)
    def helper(self, s, dict, memo, max_length):
        if s in memo:
            return memo[s]
        if len(s) == 0:
            return 1
        memo[s] = 0
        for i in range(1, max_length + 1):
            if i > len(s):
                break
            word = s[:i]
            if word not in dict:
                continue
            memo[s] += self.helper(s[i:], dict, memo, max_length)
        return memo[s]
```
```python
class Solution:
    """
    @param: : A string
    @param: : A set of word
    @return: the number of possible sentences.
    """

    def wordBreak3(self, s, dict):
        if not s or not dict:
            return 0
        lower_dict = set()
        for word in dict:
            lower_dict.add(word.lower())
        s = s.lower()
        dp = [0] * (len(s) + 1) # dp[i] means the possible way of dividing of s[:i]
        dp[0] = 1 
        for i in range(1, len(s) + 1):
            for j in range(i + 1):
                if s[i - j:i] in lower_dict:
                    dp[i] += dp[i - j]
        return dp[-1]
```
## e.g.[Stone Game](https://www.lintcode.com/problem/stone-game/)
>There is a stone game.At the beginning of the game the player picks n piles of stones in a line.  
The goal is to merge the stones in one pile observing the following rules:  
>1. At each step of the game,the player can merge two adjacent piles to a new pile.
>1. The score is the number of stones in the new pile.  
You are to determine the minimum of the total score.

>Input: [4, 1, 1, 4]  
Output: 18  
Explanation:  
>1. Merge second and third piles => [4, 2, 4], score = 2  
>1. Merge the first two piles => [6, 4]，score = 8  
>1. Merge the last two piles => [10], score = 18  
```python
class Solution:
    """
    @param A: An integer array
    @return: An integer
    """
    def stoneGame(self, A):
        return self.helper(0, len(A) - 1, A, {})
    def helper(self, start, end, A, memo):
        if (start, end) in memo:
            return memo[(start, end)]
        if start >= end:
            return 0 
        minimum= float("inf")
        cost = sum(A[start:end+1])
        for mid in range(start, end):
            left = self.helper(start, mid, A, memo)
            right = self.helper(mid + 1, end, A, memo)
            minimum = min(minimum, left + right + cost)
        memo[(start, end)] = minimum
        return memo[(start, end)]
```
```python
class Solution:
    """
    @param A: An integer array
    @return: An integer
    """
    def stoneGame(self, A):
        if not A:
            return 0
        dp = [[0] * (len(A)) for _ in range(len(A))]
        # dp[i][j] = min(dp[i][mid] + dp[mid + 1][j]) + sum(A[i:j+1])
        prefix_sum = [0] * (len(A) + 1)
        for i in range(len(A)):
            prefix_sum[i + 1] = prefix_sum[i] + A[i]
        for i in range(len(A) - 1, -1, -1):
            for j in range(i + 1, len(A)):
                dp[i][j] = float("inf")
                for mid in range(i, j):
                    dp[i][j] = min(dp[i][j], dp[i][mid] + dp[mid + 1][j] + prefix_sum[j + 1] - prefix_sum[i])
        return dp[0][len(A) - 1]
```
## e.g.[Knight Shortest Path II](https://www.lintcode.com/problem/knight-shortest-path-ii/description)
>Given a knight in a chessboard `n * m` (a binary matrix with 0 as empty and 1 as barrier). the knight initialize position is `(0, 0)` and he wants to reach position `(n - 1, m - 1)`, Knight can only be from left to right. Find the shortest path to the destination position, return the length of the route. Return `-1` if knight can not reached. If the knight is at (x, y), he can get to the following positions in one step:  
>* (x + 1, y + 2)
>* (x - 1, y + 2)
>* (x + 2, y + 1)
>* (x - 2, y + 1)

>Input:  
[0,0,0,0],[0,0,0,0],[0,0,0,0]]  
Output:  
3  
Explanation:  
[0,0]->[2,1]->[0,2]->[2,3]  
```python
class Solution:
    """
    @param grid: a chessboard included 0 and 1
    @return: the shortest path
    """
    
    def shortestPath2(self, grid):
        if not grid or not grid[0]:
            return -1
        DIRECTIONS = [(-1, -2), (1, -2), (-2, -1), (2, -1)]
        rows, cols = len(grid), len(grid[0])
        dp = [[float("inf")] * cols for _ in range(rows)]
        dp[0][0] = 0
        for j in range(cols):
            for i in range(rows):
                if grid[i][j]:
                    continue
                for dx,dy in DIRECTIONS:
                    i_ = i + dx
                    j_ = j + dy
                    if self.is_valid(grid, i_, j_):
                        dp[i][j] = min(dp[i][j], dp[i_][j_] + 1)
        if dp[-1][-1] == float("inf"):
            return -1
        return dp[-1][-1]
    def is_valid(self, grid, i, j):
        return 0 <= i < len(grid) and 0 <= j < len(grid[0])
```
This problem can use **DP** because it does not have **cycle dependency**. It also can use BFS, and BFS is better.
## e.g.[Longest Continuous Increasing Subsequence II](https://www.lintcode.com/problem/longest-continuous-increasing-subsequence-ii/description)
>Given an integer matrix. Find the longest increasing continuous subsequence in this matrix and return the length of it. The longest increasing continuous subsequence here can start at any position and go up/down/left/right.

>Input:   
    [  
      [1, 2, 3, 4, 5],  
      [16,17,24,23,6],  
      [15,18,25,22,7],  
      [14,19,20,21,8],  
      [13,12,11,10,9]  
    ]  
Output: 25  
Explanation: 1 -> 2 -> 3 -> 4 -> 5 -> ... -> 25 (Spiral from outside to inside.)  
```python
class Solution:
    """
    @param matrix: A 2D-array of integers
    @return: an integer
    """
    def longestContinuousIncreasingSubsequence2(self, matrix):
        if not matrix or not matrix[0]:
            return 0
        DIRECTIONS = [(0, 1), (0, -1), (1, 0), (-1, 0)]
        rows, cols = len(matrix), len(matrix[0])
        dp = [[1] * cols for _ in range(rows)]
        res = 1
        indice = self.getIndex(matrix)
        for val, i, j in indice:
            for dx, dy in DIRECTIONS:
                i_, j_ = i + dx, j + dy 
                if 0 <= i_ < rows and 0 <= j_ < cols and matrix[i_][j_] < matrix[i][j]:
                    dp[i][j] = max(dp[i][j], dp[i_][j_] + 1)
                    res = max(res, dp[i][j])
        return res
        
    def getIndex(self, matrix):
        indice = []
        for i in range(len(matrix)):
            for j in range(len(matrix[0])):
                indice.append((matrix[i][j], i, j))
        indice.sort()
        return indice
```
In this problem, the position can go up/down/left/right but the path is based on the specific rule (from small to big number), so there dose not exist **cycle dependency**.  
## e.g.[Longest Increasing Subsequence](https://www.lintcode.com/problem/longest-increasing-subsequence/description)
>Given a sequence of integers, find the longest increasing subsequence (LIS). You code should return the length of the LIS.

>Example 1:  
	Input:  [5,4,1,2,3]  
	Output:  3  
	Explanation: LIS is [1,2,3]  
```python
class Solution:
    """
    @param nums: An integer array
    @return: The length of LIS (longest increasing subsequence)
    """
    def longestIncreasingSubsequence(self, nums):
        if not nums:
            return 0
        dp = [1] * len(nums)
        for i, val in enumerate(nums):
            for j in range(i):
                if nums[j] < val:
                    dp[i] = max(dp[i], dp[j] + 1)
        return max(dp)
```
For this problem, there is a direction (from left to right), so there is not **cycle dependency**.
## e.g.[Russian Doll Envelopes](https://www.lintcode.com/problem/russian-doll-envelopes/description)
>Give a number of envelopes with widths and heights given as a pair of integers `(w, h)`. One envelope can fit into another if and only if both the width and height of one envelope is greater than the width and height of the other envelope. Find the maximum number of nested layers of envelopes.

>Input：[[5,4],[6,4],[6,7],[2,3]]  
Output：3  
Explanation：  
the maximum number of envelopes you can Russian doll is 3 ([2,3] => [5,4] => [6,7]).  
```python
class Solution:
    """
    @param: envelopes: a number of envelopes with widths and heights
    @return: the maximum number of envelopes
    """
    def maxEnvelopes(self, envelopes):
        # write your code here
        heights = [e[1] for e in sorted(envelopes, key = lambda x: (x[0], -x[1]))]
        dp = [1] * len(heights)
        res = 0
        for cur, val in enumerate(heights):
            for pre in range(cur):
                if heights[pre] < val:
                    dp[cur] = max(dp[cur], dp[pre] + 1)
        return max(dp)
```
After sorting, it becomes a **LIS**. **LIS** can also be solved by **binary search** whose time complexity is `O(nlogn)`.
## e.g.[Largest Divisible Subset](https://www.lintcode.com/problem/largest-divisible-subset/description)
>Given a set of distinct positive integers, find the largest subset such that every pair `(Si, Sj)` of elements in this subset satisfies: `Si % Sj = 0` or `Sj % Si = 0`.

>Input: nums =  [1,2,3],   
Output: [1,2] or [1,3]  
```python
class Solution:
    """
    @param: nums: a set of distinct positive integers
    @return: the largest subset 
    """
    def largestDivisibleSubset(self, nums):
        nums.sort()
        res_len = 0
        index = -1
        dp = [1] * len(nums)
        pre = [-1] * len(nums)
        for i in range(len(nums)):
            for j in range(i):
                if nums[i] % nums[j] == 0 and dp[j] + 1 > dp[i]:
                    dp[i] = dp[j] + 1 
                    pre[i] = j 
            if dp[i] >= res_len:
                res_len = dp[i]
                index = i
        res = []
        for _ in range(res_len):
            res.append(nums[index])
            index = pre[index]
        return res
```
We are asked to get one possible answer, so we keep `pre` array to track the last element.

