### 该页笔记始于"2018.6.22"，结于“2018.XX.XX”，使用Java语言

## What is DP?

**Divide-and-conquer algorithms** partition the problem into **disjoint subproblems**, solve the subproblems recursively, and then combine their solutions to solve the original problem. In contrast, **dynamic programming** applies when the **subproblems overlap**—that is, when subproblems share subsubproblems.In this context, a divide-and-conquer algorithm does more work than necessary, repeatedly solving the common subsubproblems. A dynamic-programming algorithm solves each subsubproblem just once and then saves its answer in a table, thereby avoiding the work of recomputing the answer every time it solves each subsubproblem.

We typically apply dynamic programming to **optimization** problems. Such problems can have many possible solutions. Each solution has a value, and we wish to find a solution with the optimal (minimum or maximum) value. We call such a solution **an** optimal solution to the problem, as opposed to **the** optimal solution, since there may be several solutions that achieve the optimal value.

***

## The difference between DP and Greedy

In particular, problems to which greedy algorithms apply have optimal substructure. One major difference between greedy algorithms and dynamic programming is that instead of first finding optimal solutions to subproblems and then making an informed choice, greedy algorithms first make a “greedy” choice—the choice that looks best at the time—and then solve a resulting subproblem, without bothering to solve all possible related smaller subproblems.

***

## The difference between DP and Divide-and-Conquer

A problem for which a **divide-and-conquer approach** is suitable usually **generates brand-new problems at each step of the recursion**. **Dynamic-programming algorithms** typically take advantage of **overlapping subproblems by solving each subproblem once** and then **storing the solution in a table** where it can be looked up when needed, using constant time per lookup.

***

## DP问题求解步骤（白话文表示，更精确的表述请参考《算法导论》）

1. 找出最优子结构，用自然语言描述出来
2. 根据自然语言表示出数值之间的等式关系（递推式）
3. 根据数值之间的等式关系自底向上或从上到下编写程序
4. 在程序实现过程中，记录最优的答案（可选）

***

**1.（70:Easy）（经典题）Climbing Stairs**
* 该题与之前Dynamic Programming类第746题Min Cost Climbing Stairs思路很相似。该题要求我们找出到达第n个阶梯的所有走法数量，我们可以想到，ways[n] = ways[n-1] + ways[n-2]，即**到达第n个阶梯可以从第n-1个阶梯走一步或n-2个阶梯走两步到达**，这便得到了最优子结构及递推关系式，初始变量为ways[0] = ways[1] = 1。

**2.（198:Easy）（非常非常经典题）House Robber**
* 该题有两种解法，思路一样，只是一个化简一个没化简，可参考如下：
* 我们设立两个数组yes和no分别代表抢第i个房子和不抢第i个房子，那么**最优子结构**就是：我们如果要抢第i个房子，则第i-1个房子肯定不能抢，那么yes[i]的值就应该是"抢或不抢第i-2个房子的最大值+第i个房子的价值"；如果不抢第i个房子，则小偷经过第i个房子所能获得的最大价值no[i]是抢或不抢第i-1个房子的最大价值。这样便可得到**递推式**：yes[i] = Math.max(yes[i-2] + nums[i], no[i-2] + nums[i])和no[i] = Math.max(yes[i-1], no[i-1])。最终返回的是偷第n个房子或者不偷第n个房子的最大值。（beat 2%）
* 上面的思路其实可以进行**化简**，我们会发现，如果**只设立一个rob数组来存储偷到第i个房子的最大价值**，那么rob[i] = max(rob[i-2]+money[i],rob[i-1])，从而将空间复杂度从O(n)降为O(1)。