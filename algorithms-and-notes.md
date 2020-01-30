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
"?*"  
Output: true  
Explanation: '?' -> 'a' '*' -> 'b'




