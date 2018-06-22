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

**1.（70:Easy）Climbing Stairs**
* 该题与之前Dynamic Programming类第746题Min Cost Climbing Stairs思路很相似。该题要求我们找出到达第n个阶梯的所有走法数量，我们可以想到，ways[n] = ways[n-1] + ways[n-2]，即到达第n个阶梯可以从第n-1个阶梯走一步或n-2个阶梯走两步到达，这便得到了最优子结构及递推关系式，初始变量为ways[0] = ways[1] = 1。