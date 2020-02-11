# [377	Combination Sum IV](https://leetcode.com/problems/combination-sum-iv/)	2/6/2020	DP
>Given an integer array with all positive numbers and no duplicates, find the number of possible combinations that add up to a positive integer target.

>nums = [1, 2, 3]  
target = 4  
The possible combination ways are:  
(1, 1, 1, 1)  
(1, 1, 2)  
(1, 2, 1)  
(1, 3)  
(2, 1, 1)  
(2, 2)  
(3, 1)  
Note that different sequences are counted as different combinations.  
Therefore the output is 7.  

```python
class Solution:
    def backPackVI(self, nums, target):
        memo = {}
        self.dfs(nums, target, memo)
        return memo[target]
    def dfs(self, nums, target, memo):
        if target in memo:
            return memo[target]
        if target < 0:
            return 0
        if target == 0:
            return 1 
        count = 0
        for num in nums:
            count += self.dfs(nums, target - num, memo)
        memo[target] = count 
        return count
```
```python
class Solution:
    def backPackVI(self, nums, target):
        # dp[i] means the number of combinaitons to sum to i, dp[i] = sum(dp[j) if i - num == j 
        dp = [0] * (target + 1)
        dp[0] = 1 
        for i in range(1, target + 1):
            for num in nums:
                if i >= num:
                    dp[i] += dp[i - num]
        return dp[-1]
```

