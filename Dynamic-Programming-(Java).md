### 该页笔记始于"2018.6.22"，结于“2018.XX.XX”，使用Java语言

**Divide-and-conquer algorithms** partition the problem into **disjoint subproblems**, solve the subproblems recursively, and then combine their solutions to solve the original problem. In contrast, **dynamic programming** applies when the **subproblems overlap**—that is, when subproblems share subsubproblems.In this context, a divide-and-conquer algorithm does more work than necessary, repeatedly solving the common subsubproblems. A dynamic-programming algorithm solves each subsubproblem just once and then saves its answer in a table, thereby avoiding the work of recomputing the answer every time it solves each subsubproblem.

We typically apply dynamic programming to _**optimization**_ problems. Such problems can have many possible solutions. Each solution has a value, and we wish to find a solution with the optimal (minimum or maximum) value. We call such a solution _**an**_ optimal solution to the problem, as opposed to _**the**_ optimal solution, since there may be several solutions that achieve the optimal value.

***

**1.（70:Easy）Climbing Stairs**