**1.（721:Medium）（非常非常经典题）Accounts Merge**
* 该题使用**Union Find**去求解

1. The key task here is to connect those emails, and this is a perfect use case for union find.
2. to group these emails, each group need to have a representative, or parent.
3. At the beginning, set each email as its own representative.
4. Emails in each account naturally belong to a same group, and should be joined by assigning to the same parent (let's use the parent of first email in that list);

```
a b c // now b, c have parent a
d e f // now e, f have parent d
g a d // now abc, def all merged to group g
```

parents populated after parsing 1st account: `a b c`
```
a->a
b->a
c->a
```

parents populated after parsing 2nd account: `d e f`
```
d->d
e->d
f->d
```

parents populated after parsing 3rd account: `g a d`
```
g->g
a->g
d->g
```
* 我们在union后，以根节点作为代表将以它为根的所有元素都存入一个相同的集合里，这里使用TreeSet，即可以过滤重复，又可以自动排序。在归并过程中，注意以下问题：

What if the emails of accounts are like:
```
a m n
b m r
c r q
```

then the parent for 1st account is:
```
a -> a
m -> a
n -> a
```

the parent for the 2nd account is:
```
b -> b
m -> b
r -> b
```

and the parent for the 3rd account is:
```
c -> c
r -> c
q -> c
```

How are the emails linked in such case?

**when you try to link m to b, you are not linking m, you are linking m's parent which is a to b. so in the end, all of these will be linked to c, you can check Union Find data structure.**

所以，要注意**在归并过程中是将一个元素的根节点归并到另一个元素的根节点上**。而不是仅局限于两个元素之间的操作。

* 具体思路请参看代码实现及注释。该题还有BFS的解法，可以参看。

**2.（947:Medium）（非常非常经典题）Most Stones Removed with Same Row or Column**
* **如果两个石头在同行或者同列，两个石头就是连接的。连在一起的石头，可以组成一个连通图。每一个连通图至少会剩下1个石头。所以我们希望存在一种思路，每个连通图都只剩下1个石头。这样这题就转化成了数岛屿的问题**。所以我们用一个字符串"stone[0]+' ' + stone[1]"来表示一个石头，当两个石头的行index或列index相同时，就将其union。

`上面的实现方法需要嵌套遍历两次stones数组O(n^2)的时间复杂度，比较耗时，discuss里还有其他更高效的方法，可以只需要遍历一次数组O(n)时间复杂度解决问题，但没有看懂，好像用到了补码`