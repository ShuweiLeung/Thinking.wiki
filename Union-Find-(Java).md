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
* **更高效的解法**：我们总是看成一个石头被分配了(i,j)两个index，但我们可以转换一下看问题的角度，i、j两个index是独立的两个index，被stone所连接，因而他们可以被union在一起。我们的输入是所有的石头，每个石头都固定连接两个元素，**一个石头把它所在行列坐标连在了一起**。

`上面的实现方法需要嵌套遍历两次stones数组O(n^2)的时间复杂度，比较耗时，discuss里还有其他更高效的方法，可以只需要遍历一次数组O(n)时间复杂度解决问题，但没有看懂，好像用到了补码`

**3.（803:Hard）（非常非常经典题）Bricks Falling When Hit**
* 该题需要用到连通分量的知识，可以具体参看下面的代码及注释
```
int[] dirs = new int[]{0, -1, 0, 1, 0};
int m;
int n;
int[][] g;
int seq;
int count;
	  
public int[] hitBricks(int[][] grid, int[][] hits) {
    this.g = grid;
    this.m = grid.length;
    this.n = grid[0].length;
    this.seq = 1;
	    
    int[] ans = new int[hits.length];
	    
    for (int i = 0; i < hits.length; ++i)
        ans[i] = hit(hits[i][1], hits[i][0]);   //hit函数返回击落对应celling后掉落砖块的数量
	    
    return ans;
}
	  
private int hit(int x, int y) {
    if (x < 0 || x >= n || y < 0 || y >= m || g[y][x] == 0) return 0;
    g[y][x] = 0;
    int ans = 0;  //击碎(x,y)引起的砖块掉落的数量
    for (int i = 0; i < 4; ++i) { //遍历与(x,y)相连的其他方向的砖块，判断是否会掉落
        ++seq;  //把同一连通分量全都标记为seq
	count = 0;
	if (!fall(x + dirs[i], y + dirs[i + 1], false)) continue;  //如果不掉落的话就continue，判断下一个方向的砖块  
	    ans += count;
	    ++seq; //注意此处seq++，从而不会与之前的seq重复，用于清除掉落的砖块
	    fall(x + dirs[i], y + dirs[i + 1], true);  //将要掉落的砖块清零
	}
    return ans;
}
	  
/*
 * Set all nodes in this CC(Connected Component) as seq_ or 0 if clear.
 * count: the # of nodes in this CC.
 */
private boolean fall(int x, int y, boolean clear) {
    if (x < 0 || x >= n || y < 0 || y >= m) return true;
    if (g[y][x] == seq || g[y][x] == 0) return true; //g[y][x]==seq代表之前已经遍历过，已经判断为掉落
    if (y == 0) return false;  //该砖块在第一层，不会掉落
    g[y][x] = clear ? 0 : seq; //变量clear用在hit第二次调用fall函数用来清除掉落砖块时使用
    ++count; //从目前的情况看该砖块是要掉落的，然而一旦在下面的fall函数调用过程中，有一个相连的砖块不掉落，会返回false，从而hit函数中不会添加该次遍历统计得到的count
    for (int i = 0; i < 4; ++i)
        if (!fall(x + dirs[i], y + dirs[i + 1], clear)) return false; //与其相连的一个砖块不掉落，则整个连通分量不掉落，返回false
    return true;
}
```
* **参考链接**：[花花视频讲解](https://www.youtube.com/watch?v=UrMZrAyyliw)