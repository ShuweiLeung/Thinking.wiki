### 该页笔记始于"2018.6.1"，结于“2018.XXXX”，使用Java语言

***

**1.（682:Easy）Baseball Game**
* 该题就是简单的对堆顶前几个元素的操作，严格按照题意实现即可。

**2.（496:Easy）（非常经典题）Next Greater Element I**
* 该题用最暴力的解法应该可以通过OJ，但效率不高，且没有用到stack思想。
* 该题正确的高效解法是：我们用一个堆栈维护一个递减的序列，如`[5, 4, 3, 2, 1, 6]`，那么6就是该元素前的所有数字的next greater element，那么我用堆栈维护一个递减序列，当stack.peek()大于等于当前数组中的元素x时，将x压栈，否则将stack堆顶处所有元素出栈，那么这些被弹出元素的next greater element都是x。如堆栈中首先为`[9, 8, 7, 3, 2, 1]`，当我们遍历到数字6时，将3、2、1出栈，这三个元素的next greater element就是6，更新后的堆栈是`[9,8,7,6]`。按照该思路，我们先遍历nums2数组，用map存储每个元素的next greater element，之后再看nums1数组需要找出哪些元素的next greater element即可。具体思路看代码。

**3.（232:Easy）Implement Queue using Stacks**
* 该题只能使用堆最基本的操作来模拟队列的实现，对于peek操作及pop操作，我们需要一个辅助堆，**将原来堆中的元素全部倒序装入辅助堆中即可获得或者删除堆底元素**。