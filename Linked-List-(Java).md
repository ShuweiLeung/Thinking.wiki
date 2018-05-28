### 该页笔记始于"2018.5.27"，结于“2018.xxxx”，使用Java语言

## 关于链表问题中pre指针的初始化
### 链表处理的过程中常涉及到"cur和pre指针的互操作"，当cur为头结点时，它没有前一个结点，此时我们常把pre设为null。当cur不为头结点，pre一般情况下就是当前cur的前一个结点。

***

**1.（237:Easy）（非常经典题）Delete Node in a Linked List**
* 该题主要对链表存储的考察。**在一般情况下，要删除链表的一个节点，需要知道当前节点的前驱节点。该题没有给出前驱节点，所以就需要将当前节点的后继节点的值复制到当前节点，然后删除后继节点即可**。

**2.（206:Easy）（非常经典题）Reverse Linked List**
* **iterative 解法**：总结就是得到下一个节点，更改当前节点指向，将指针往下移动，直到过完整个linkedlist.
* **recursive 解法**：总结是传给helper method两个节点，cur和pre（最开始是head和null), 先用n1存当前节点的next，然后把当前节点的next指向pre，然后一直recursively call help method直到过完整个linkedlist.
* 具体思路参看代码实现。

**参考链接**：[迭代和递归解法](https://segmentfault.com/a/1190000004708243)

`该题用dfs不知道为什么会内存溢出，下次复习时与同学请教讨论`

**3.（21:Easy）（经典题）Merge Two Sorted Lists**
* 设立两个指针cur1和cur2分别指向l1和l2，然后设立pre指向合并后的链表，比较cur1和cur2的结点值，将较小的节点插入新链表，并将pre指针后移。

**4.（83:Easy）Remove Duplicates from Sorted List**
* 设立一个pre指针，设立一个cur指针指向pre之后的结点，当pre的结点值和cur的结点值相同的时候，cur后移直到第一个与pre结点值不相同的结点，然后更新pre指针位置和cur指针，重复上述操作。

**5.（141:Easy）（非常非常经典题）Linked List Cycle**
* 首先需要**注意**：**链表中的环不一定是首尾相连，也可能是链表中间某个结点和尾结点相连接**。
* 正如Array类中的一题相似，我们需要**设立两个快慢指针，若有环，这两个指针一定会相遇**。

**6.（203:Easy）Remove Linked List Elements**
* 只需要遍历链表寻找节点值与给定值相等的结点，然后将其删去就可以了

**7.（234:Easy）（非常非常经典题）Palindrome Linked List**
* 使用**快慢指针**和**链表倒置**进行判断。
* This can be solved by reversing the 2nd half and compare the two halves. Let's start with an example `[1, 1, 2, 1]`.
* In the beginning, set two pointers `fast` and `slow` starting at the head.

1 -> 1 -> 2 -> 1 -> _null_ 

sf

(1) **Move**: `fast` pointer goes to the end, and `slow` goes to the middle.

```
1 -> 1 -> 2 -> 1 -> _null_ 
          s          f
```

(2) **Reverse**: the right half is reversed, and `slow` pointer becomes the 2nd head.

```
1 -> 1    null <- 2 <- 1      
h                      s
```

(3) **Compare**: run the two pointers `head` and `slow` together and compare.

```
1 -> 1    null <- 2 <- 1             
     h            s
```

**8.（160:Easy）（非常非常经典题）Intersection of Two Linked Lists**
* 一开始尝试**使用set集合**存储listA的链表结点，之后再遍历listB的结点，并判断listB当前结点是否在set集合中，但该方法**超时**。
* 其实，该题的关键是，**使listA和listB的遍历起点是在同一起跑线上的，在这里我们使用一个小的技巧，当listA遍历到结尾后，跳转到listB的起点继续遍历。同理，当listB遍历到结尾后，跳转到listA的起点继续遍历**。示意图如下：
```
listA: A1-A2-A3-A4-C1-C2-C3
listB: B1-B2-C1-C2-C3
我们将listA与listB连起来，那么遍历路径将变为
A: A1-A2-A3-A4-C1-C2-C3-B1-B2-C1-C2-C3
	 	        *     ^
B: B1-B2-C1-C2-C3-A1-A2-A3-A4-C1-C2-C3
		        *     ^
```
* 我们可以发现经过两个链表头尾的连接，从*号位置开始两个链表指针从相同起点开始进行遍历，在^处发现相交点。具体实现请参看代码。
* **参考链接**：[中文思路视频讲解](https://www.youtube.com/watch?v=boL6SCyQqSk)