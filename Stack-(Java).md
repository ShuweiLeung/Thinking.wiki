### 该页笔记始于"2018.6.1"，结于“2018.XXXX”，使用Java语言

### 堆栈中数据是"后进先出"的，所以在处理"最大最小值问题"时，需要注意该性质（如第5题(155)）。

***

**1.（682:Easy）Baseball Game**
* 该题就是简单的对堆顶前几个元素的操作，严格按照题意实现即可。

**2.（496:Easy）（非常经典题）Next Greater Element I**
* 该题用最暴力的解法应该可以通过OJ，但效率不高，且没有用到stack思想。
* 该题正确的高效解法是：我们用一个**堆栈维护一个递减的序列**，如`[5, 4, 3, 2, 1, 6]`，那么6就是该元素前的所有数字的next greater element，那么我用堆栈维护一个递减序列，当stack.peek()大于等于当前数组中的元素x时，将x压栈，否则将stack堆顶处所有元素出栈，那么这些被弹出元素的next greater element都是x。如堆栈中首先为`[9, 8, 7, 3, 2, 1]`，当我们遍历到数字6时，将3、2、1出栈，这三个元素的next greater element就是6，更新后的堆栈是`[9,8,7,6]`。按照该思路，我们先遍历nums2数组，**用map存储每个元素的next greater element**，之后再看nums1数组需要找出哪些元素的next greater element即可。具体思路看代码。

**3.（232:Easy）Implement Queue using Stacks**
* 该题只能使用堆最基本的操作来模拟队列的实现，对于peek操作及pop操作，我们需要一个辅助堆，**将原来堆中的元素全部倒序装入辅助堆中即可获得或者删除堆底元素**。

**4.（225:Easy）Implement Stack using Queues**
* 该题和上面第3题（232）思路一样，也需要一个临时队列作为中转。

**5.（155:Easy）（非常非常经典题）Min Stack**
* 该题一开始想到的就是**优先队列Priority Queue**，它能实现最小值的O(1)时间存取，但需要借用remove(Object)方法来删除，stack.pop()出的元素，严格来说不符合题目要求。
* 正常的**思考过程**是，我们用一个min变量在push时保存当前stack中最小的数值，但当pop时，若出栈数字等于min，那么我们需要更新min值，但此时我们没有之前比较的历史记录，因此，需要设立一个minStack来保存之前的历史最小值记录。**具体思路**是，用minStack保存到当前元素的最小值集合，在push时，只有x比minStack栈顶元素小时，才将x同时push进minStack，**minStack维护的是一个"递减"数列**。在出栈时，若stack.pop() != minStack.peek()，那么不对minStack进行处理，否则应同时将minStack出栈（stack.pop() = minStack.peek()）。
* 那么我们可能就会想到，**如果stack.pop()的元素比minStack栈顶元素大,却比minStack栈底元素小,那么在pop出minStack的栈顶元素后,当前最小元素是否应为之前stack出栈的元素,这样便发生错误呢**?其实不然，假如依次`5，4，6，2，3`入stack栈，minStack为`5，4，2`。在pop时，直接将3出栈，因为3 > 2，所以不对minStack进行操作。但我们会发现，此时并不会出现开始提到的问题，因为元素3是后入栈的，所以在它出栈时，并不会对之前已入栈元素的大小关系造成影响。具体实现参看代码。

**6.（503:Medium）（非常经典题）Next Greater Element II**
* 该题和第2题（496）的思路相近，都**需要用到map和stack集合**，**区别**在于：1. 该题nums数组中可能会出现**重复元素**，所以map的key应为nums中的下标索引，value为该位置的next greater element的值。 2. 该题nums数组是circular的，为一个环，因此我们应该循环遍历两遍nums数组，求解所有的next greater element。具体思路看代码。**该思路优化：不用map集合，而改用长度为nums的数组作为map功能，应该更高效**。（beat 22%）

`该题应该还有其他更高效的方法，下次复习时参看discuss`

**7.（636:Medium）（非常经典题）Exclusive Time of Functions**
* 根据题目中给的例子，我们可以看出来，当一个函数start了之后，并不需要必须有end，可以直接被另一个程序start的时候强行关闭。而且，在某个时间点上调用end时，也不需要前面非得调用start，可以直接在某个时间点来个end，这样也算执行了1秒，得+1秒（end是指在某一秒的末尾结束，那一秒也算该程序运行的时间）。且end与堆顶的function id一定是相等的，类似于括号匹配。具体实现看代码。

**8.（341:Medium）（经典题）Flatten Nested List Iterator**
* 该题**给了NestedInteger的接口，不是让我们继承该接口来进行方法的重写实现，而是像一个"目录"一样，告诉我们该类有哪些方法我们可以直接调用**。
* 该题主要是在构造方法初始化时，将传入的list进行递归的搜索，按搜索顺序存入一个全局的list成员变量中，之后设立一个全局成员指针i，当i<list.size()时，hasNext()返回true；调用next()方法，返回list.get(i)，并将i指针加1即可。