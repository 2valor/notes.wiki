# Breadth first search
**BFS** is a an algorithm for traversing or searching tree or graph (or matrix) data structures. It starts at some node of a tree or graph, and explores all of the neighbor nodes at the present depth before moving on to the nodes at the next depth level.
## When to use BFS?
1. Traversal in Graph
* Level Order Traversal (需要知道具体第几层）
* Connected Component （无需知道具体第几层) 
* Topological Sorting (dependecy)
1. Shortest path in Simple Graph (weighted using Dijkstra, SPFA, Floyd. Longest using DP(分层),DFS)
1. Iteration solution for all possible results (非递归找所有方案)
## e.g. [Binary Tree Level Order Traversal](https://www.lintcode.com/problem/binary-tree-level-order-traversal/description)
>Given a binary tree, return the level order traversal of its nodes' values. (ie, from left to right, level by level).

>Input：{1,2,3}  
Output：`[[1],[2,3]]`
Explanation：  
  1  
 / \  
2   3  
it will be serialized {1,2,3}  
```python
class Solution:
    """
    @param root: A Tree
    @return: Level order a list of lists of integer
    """
    def levelOrder(self, root):
        # write your code here
        if not root:
            return []
        res = []
        a, b = [root],[]
        while a:
            res.append([node.val for node in a])
            for node in a:
                if node.left:
                    b.append(node.left)
                if node.right:
                    b.append(node.right)
            a.clear()
            a,b = b,a
        return res
```
Using two list can solve the problem, but if we want to use only one list, then it should satisfy:
1. delete element from head (left)
1. append element to tail (right)

This data structure is **queue**.
```python
class Solution:
    """
    @param root: A Tree
    @return: Level order a list of lists of integer
    """
    def levelOrder(self, root):
        # write your code here
        if not root:
            return []
        res = []
        queue = collections.deque([root])
        while queue:
            sub = []
            length = len(queue)
            for _ in range(length):
                head = queue.popleft()
                sub.append(head.val)
                if head.left:
                    queue.append(head.left)
                if head.right:
                    queue.append(head.right)
            res.append(sub)
        return res
```
 **BFS** uses queue, Python implements `Deque` using doubly linked list, so `popleft()` and `append()` is `O(1)`. 
## e.g. [Clone Graph](https://www.lintcode.com/problem/clone-graph/description)
>Clone an undirected graph. Each node in the graph contains a `label` and a list of its `neighbors`. Nodes are labeled uniquely. You need to return a deep copied graph, which has the same structure as the original graph, and any changes to the new graph will not have any effect on the original graph.

```python
"""
class UndirectedGraphNode:
     def __init__(self, x):
         self.label = x
         self.neighbors = []
"""

class Solution:
    """
    @param node: A undirected graph node
    @return: A undirected graph node
    """
    def cloneGraph(self, node):
        # write your code here
        if not node:
            return node
        nodes = self.bfs(node)
        old_new = {}
        for n in nodes:
            old_new[n] = UndirectedGraphNode(n.label)
        for n in nodes:
            new = old_new[n]
            for neighbor in n.neighbors:
                new.neighbors.append(old_new[neighbor])
        return old_new[node]
    def bfs(self,node):
        queue = collections.deque([node])
        visited = set([node])
        while queue:
            node = queue.popleft()
            for n in node.neighbors:
                if n not in visited:
                    queue.append(n)
                    visited.add(n)
        return visited
```
## e.g.[The Maze](https://leetcode.com/problems/the-maze/)
>There is a ball in a maze with empty spaces and walls. The ball can go through empty spaces by rolling up, down, left or right, but it won't stop rolling until hitting a wall. When the ball stops, it could choose the next direction.

>Given the ball's start position, the destination and the maze, determine whether the ball could stop at the destination.

>The maze is represented by a binary 2D array. 1 means the wall and 0 means the empty space. You may assume that the borders of the maze are all walls. The start and destination coordinates are represented by row and column indexes.
```python
class Solution:
    def hasPath(self, maze: List[List[int]], start: List[int], destination: List[int]) -> bool:
        start = tuple(start)
        destination = tuple(destination)
        queue = collections.deque([start])
        visited = set([start])
        while queue:
            cur = queue.popleft()
            if cur == destination:
                return True
            for next in self.get_next(cur, maze):
                if next not in visited:
                    queue.append(next)
                    visited.add(next)      
        return False
    def get_next(self, cur, maze):
        nexts = []
        for dx,dy in [(1,0),(-1,0),(0,1),(0,-1)]:
            x,y = cur
            while 0<=x+dx<len(maze) and 0<=y+dy<len(maze[0]) and maze[x+dx][y+dy]==0:
                x+=dx
                y+=dy
            if (x,y) != cur:
                nexts.append((x,y))
        return nexts
```