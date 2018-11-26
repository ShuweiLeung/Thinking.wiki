**1.（146:Hard）（非常非常经典题）LRU Cache**
* The problem can be solved with a hashtable that keeps track of the keys and its values in the double linked list. **One interesting property about double linked list is that the node can remove itself without other reference(从而可以保证在O(1)时间复杂度内完成结点的删除，可以直接得到当前结点的前一个结点引用)**. In addition, it takes constant time to add and remove nodes from the head or tail.
* One particularity about the double linked list that I implemented is that I create **a pseudo head and tail to mark the boundary, so that we don't need to check the NULL node during the update**. This makes the code more concise and clean, and also it is good for the performance as well.
* 总结起来，用一个Map来存储key和对应的value结点引用（从而在get的时候直接获取结点的引用进行O(1)时间复杂度的操作），用一个自己构建的双向链表存储所有的结点。注意，**每次操作完一个结点以后，都应该将其move至head双向链表的头部，因为它是最近使用的**。

**2.（432:Hard）（非常非常经典题）All O`one Data Structure**
* 这道题让我们实现一个全是O(1)复杂度的数据结构，包括了增加key，减少key，获取最大key，获取最小key，这几个函数。由于需要常数级的时间复杂度，我们首先第一反应就是要用哈希表来做，不仅如此，我们肯定还需要用list来保存所有的key，那么哈希表就是建立key和list中位置迭代器之间的映射，这不由得令人想到了之前那道LRU Cache，也是用了类似的方法来解，但是感觉此题还要更加复杂一些。由于每个key还要对应一个次数，所以list中不能只放key，而且相同的次数可能会对应多个key值，所以我们用set来保存次数相同的所有key值，我们建立在Java中使用两个Map（map和vals）来分别保存key及次数val，和保存value值的及对应key值的元素集合。解题思路主要是，我们建立一个次数分层的结构，次数多的在顶层，每一层放相同次数的key值，例如下面这个例子：

`"A": 4, "B": 4, "C": 2, "D": 1`

那么用我们设计的结构保存出来就是：

```
row0: val = 4, keys = {"A", "B"}
row1: val = 2, keys = {"C"}
row2: val = 1, keys = {"D"}
```

好，我们现在来分析如何实现**inc函数**，我们来想，如果我们插入一个新的key，跟我们插入一个已经存在的key，情况是完全不一样的，那么我们就需要分情况来讨论:

- 如果我们插入一个新的key，那么由于该key没有出现过，所以加入后次数一定为1，那么就有两种情况了，如果map中没有val为1的这一行，那么我们需要插入该行，如果已经有了val为1的这行，我们直接将key加入集合vals中即可。

- 如果我们插入了一个已存在的key，那么由于个数增加了1个，所以该key值肯定不能在当前行继续待下去了，要往上升职啊，那么这里就有两种情况了，如果该key要升职到的那行不存在，我们需要手动添加那一行；如果那一行存在，我们之间将key加入集合vals中，记得都要将原来行中的key值删掉。

下面我们再来看**dec函数**如何实现，其实理解了上面的inc函数，那么dec函数也就没什么难度了：

- 如果我们要删除的key不存在，那么直接返回即可。

- 如果我们要删除的key存在，那么我们看其val值是否为1，如果为1的话，那么直接在vals中删除该key即可，然后还需要判断如果该key是集合中的唯一一个，那么该行也需要删除。如果key的次数val不为1的话，我们要考虑降级问题，跟之前的升职很类似，如果要降级的行不存在，我们手动添加上，如果存在，则直接将key值添加到vals集合中即可。

* 当我们搞懂了inc和dec的实现方法，那么getMaxKey()和getMinKey()简直就是福利啊，不要太简单啊，直接返回首层和尾层的key值即可。**在自己的Java实现版本中，maxKey和minKey都是随着increase key和decrease key函数进行更新的。在每次increase或decrease key之后，都要检查maxKey,minKey,max,min值是否需要更新，并且删除一些空行**。

**3.（622:Medium）（非常非常经典题）Design Circular Queue**
```
class MyCircularQueue {
    final int[] a;
    int front, rear = -1, len = 0;
    /** Initialize your data structure here. Set the size of the queue to be k. */
    public MyCircularQueue(int k) {
        a = new int[k];
    }
    
    /** Insert an element into the circular queue. Return true if the operation is successful. */
    public boolean enQueue(int value) {
        if (!isFull()) {
            rear = (rear + 1) % a.length;
            a[rear] = value;
            len++;
            return true;
        } else return false;
    }
    
    /** Delete an element from the circular queue. Return true if the operation is successful. */
    public boolean deQueue() {
        if (!isEmpty()) {
            front = (front + 1) % a.length;
            len--;
            return true;
        } else return false;
    }
    
    /** Get the front item from the queue. */
    public int Front() {
        return isEmpty() ? -1 : a[front];
    }
    
    /** Get the last item from the queue. */
    public int Rear() {
        return isEmpty() ? -1 : a[rear];
    }
    
    /** Checks whether the circular queue is empty or not. */
    public boolean isEmpty() {
        return len == 0;
    }
    
    /** Checks whether the circular queue is full or not. */
    public boolean isFull() {
        return len == a.length;
    }
}
```

**4.（641:Medium）（非常非常经典题）Design Circular Deque**
* 在Leetcode 622题的基础上进行修改，代码如下：
```
class MyCircularDeque {
    int[] arr;
    int front = 0, rear = -1, len = 0, size;
    /** Initialize your data structure here. Set the size of the deque to be k. */
    public MyCircularDeque(int k) {
        arr = new int[k];
        size = k;  
    }
    
    /** Adds an item at the front of Deque. Return true if the operation is successful. */
    public boolean insertFront(int value) {
        if(isFull()){
            return false;
        }else{
            front = (front - 1) % size;
            if(front < 0){
                front += size;
            }
            arr[front] = value;
            len++;
            //  Corner case： add Front -> get Rear
            //  This kind of case which can be handled in: Add rear -> get front
            //  In which rear has a initial of -1
            if(len == 1){
                rear = front;
            }
            return true;
        }
    }
    
    /** Adds an item at the rear of Deque. Return true if the operation is successful. */
    public boolean insertLast(int value) {
        if(isFull()){
            return false;
        }else{
            rear = (rear + 1) % size;
            arr[rear] = value;
            len++;
            return true;
        }
    }
    
    /** Deletes an item from the front of Deque. Return true if the operation is successful. */
    public boolean deleteFront() {
        if(isEmpty()){
            return false;
        }else{
            front = (front + 1) % size;
            len--;
            return true;
        }
    }
    
    /** Deletes an item from the rear of Deque. Return true if the operation is successful. */
    public boolean deleteLast() {
        if(isEmpty()){
            return false;
        }else{
            rear = (rear - 1) % size;
            if(rear < 0){
                rear += size;
            }
            len--;
            return true;
        }
    }
    
    /** Get the front item from the deque. */
    public int getFront() {
        if(isEmpty()){
            return -1;
        }else{
            return arr[front];
        }
    }
    
    /** Get the last item from the deque. */
    public int getRear() {
        if(isEmpty()){
            return -1;
        }else{
            return arr[rear];
        }
    }
    
    /** Checks whether the circular deque is empty or not. */
    public boolean isEmpty() {
        return len == 0;
    }
    
    /** Checks whether the circular deque is full or not. */
    public boolean isFull() {
        return len == size;
    }
}
```

**5.（431:Hard）（非常非常经典题）Encode N-ary Tree to Binary Tree**
* 直接参看代码及注释
```
class Codec {
    // Encodes an n-ary tree to a binary tree.
    // Encode的时候，对于一个当前的根节点，转换后二叉树的左子树是原来N叉树的孩子结点，右子树是原来N叉树的兄弟结点
    public TreeNode encode(Node root) {
        if (root == null) {
            return null;
        }
        TreeNode result = new TreeNode(root.val);
        if (root.children.size() > 0) {
            result.left = encode(root.children.get(0));
        }
        TreeNode cur = result.left;
        for (int i = 1; i < root.children.size(); i++) {
            cur.right = encode(root.children.get(i));
            cur = cur.right;
        }
        return result;
    }

    // Decodes your binary tree to an n-ary tree.
    public Node decode(TreeNode root) {
        if (root == null) {
            return null;
        }
        Node result = new Node(root.val, new LinkedList<>());
        TreeNode cur = root.left;
        while (cur != null) {
            result.children.add(decode(cur)); //添加的是cur及其子树结点
            cur = cur.right;
        }
        return result;
    }
}
```