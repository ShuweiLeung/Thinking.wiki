**1.（855:Hard）（非常非常经典题）Exam Room**
* 在编写代码前，需要先理解几个点：
1. Need to measure the distance between seated students: O(n) is trivial, but not as fast. **Use PriorityQueue to store the potential candidate as interval, and also calculate the candidate's mid-distance to both side**.
2. `seat()`: `pq.poll()` to **find interval of largest distance**. **Split and add new intervals back to queue**.
3. `leave(x)`: one seat will be in 2 intervals(一个interval的head，一个interval的tail): **remove both from pq, and merge to a new interval**.
4. Trick（小技巧）: there is no interval when adding for first student, so we need to create boundary/fake seats `[-1, N]`（可以简化后面边界条件的处理）, which simplifies the edge case a lot. (I spent hours on edge case, and finally saw a smart abstraction using boundary seats).
* 具体思路请看代码，参考链接：[PriorityQueue 解决方法](https://leetcode.com/problems/exam-room/discuss/148595/Java-PriorityQueue-with-customized-object.-seat:-O(logn)-leave-O(n)-with-explanation)