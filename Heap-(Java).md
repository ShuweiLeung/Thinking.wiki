### 该页笔记始于"2018.6.6"，结于“2018.6.xx”，使用Java语言

***

**1.（378:Medium）（非常经典题）Kth Smallest Element in a Sorted Matrix**
* **Heap其实就是借助PriorityQueue来实现的**，此外，为了保证我们便于判断当前元素是否应该插入堆中，我们需要**自定义一个比较器，将heap变为一个最大堆**，于是堆顶元素就是最大的元素，当当前的堆中元素个数达到k时，只有比堆顶元素小的值才被插入，同时删除堆顶元素。（beat 46%）

`上面的思路并有使用到题目中给出的每行及每列元素均升序的性质，下次复习时应参看discuss中更高效答案`

**2.（215:Medium）（非常经典题）Kth Largest Element in an Array**
* 该题思路和上面第1题（378）相同，只不过建立一个最小堆即可，当堆的大小等于k后，只有比堆顶大的元素才加入堆，同时删去原来堆顶的元素。（beat 72%）

`该题当然还有其他方法，如divide and conquer，下次复习时可以再参考`

**3.（659:Medium）Split Array into Consecutive Subsequences**
* 