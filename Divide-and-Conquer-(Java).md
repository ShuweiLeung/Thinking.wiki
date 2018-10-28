### 该页笔记始于"2018.10.27"，结于“2018.xx.xx”，使用Java语言

***

**1.（282:Hard）（非常非常经典题）Expression Add Operators**
* This problem has a lot of edge cases to be considered:
1. overflow: we use a long type once it is larger than Integer.MAX_VALUE or minimum, we get over it.
2. 0 sequence: because we can't have numbers with multiple digits started with zero, we have to deal with it too.
3. a little trick is that we should save the value that is to be multiplied in the next recursion.
* 需要明确的几点，只能在字符串中间插入操作符。我们在每次递归时，都将该层递归添加的值传入到下一层，这样为了避免在某一层以为添加2，但实际要添加2*3，此时需要在之前的基础上减去2，而且要再添加2*3。
* 该题思路请参看代码实现，有备注很清楚
