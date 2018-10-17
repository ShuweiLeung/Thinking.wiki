**1.（146:Hard）（非常非常经典题）LRU Cache**
* The problem can be solved with a hashtable that keeps track of the keys and its values in the double linked list. **One interesting property about double linked list is that the node can remove itself without other reference(从而可以保证在O(1)时间复杂度内完成结点的删除，可以直接得到当前结点的前一个结点引用)**. In addition, it takes constant time to add and remove nodes from the head or tail.
* One particularity about the double linked list that I implemented is that I create **a pseudo head and tail to mark the boundary, so that we don't need to check the NULL node during the update**. This makes the code more concise and clean, and also it is good for the performance as well.
* 总结起来，用一个Map来存储key和对应的value结点引用（从而在get的时候直接获取结点的引用进行O(1)时间复杂度的操作），用一个自己构建的双向链表存储所有的结点。注意，**每次操作完一个结点以后，都应该将其move至head双向链表的头部，因为它是最近使用的**。

