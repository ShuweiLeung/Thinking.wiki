### 该页笔记始于"2018.5.5"，结于“2018.XXX”，使用Java语言

### 因为树结构的特殊性，往往DFS或BFS是解决问题需要用到的方法

***

**1.（617:Easy）Merge Two Binary Trees**
* 该题是一个非常典型的遍历树结构的题目，使用**递归调用**，维护一个**pre指针**指向当前处理结点的父节点。以t1树作为主要参照物来cover t2树，当t1为null时，直接让pre的左右子树指针指向t2结点及其子树；若t2树为null，则直接返回即可，因为pre指向的就是t1树。若t1、t2均不为null，则更新t1当前结点的val值，然后更新pre指针，继续递归遍历t1、t2的左右子树即可。

**2.（669:Easy）（非常经典题）Trim a Binary Search Tree**
* 题目关键点**binary search tree（二叉排序树）**，即**若它的左子树不空，则左子树上所有结点的值均小于它的根结点的值； 若它的右子树不空，则右子树上所有结点的值均大于它的根结点的值； 它的左、右子树也分别为二叉排序树**。 
* 所以，若当前节点的值小于L时，那么父节点应指向当前结点的右子树；若当前结点的值大于R时，父节点应指向当前结点的左子树；若当前结点的值在L和R之间，则当前结点作为它左右子树的父节点进行左右子树的递归搜索。

**3.（637:Easy）（非常经典题）Average of Levels in Binary Tree**
* 该题除了广度优先搜索遍历。我们在遍历每层的结点时，还可以向递归搜索函数传入一个**level层数参数**来标记将遍历的结点所在层数，用**HashMap**保存某一层结点的各个值(key为层数，**value是一个ArrayList列表**，存储key层的结点的值)。最后按照key的大小再遍历一遍hashmap取出每层结点的值求得结果即可。
* 当然上面的思路并没有直接使用**广度优先搜索**的效率BFS高。我们每次将当前层的结点的子结点加入队列时，都会先读取当前队列的长度，即当前层的结点总数，然后用for循环遍历时，控制i<n即前n个结点，从而保证每次循环处理的都是同一层的结点。

**4.（104:Easy）（非常经典题）Maximum Depth of Binary Tree**
* 该题使用**BFS广度优先搜索遍历**即可获得最大深度，初始化最大深度变量maxDepth=0，每当队列不为空，说明当前层有结点，则将maxDepth加1。
* 该题也可以进行递归搜索，即**DFS深度优先搜索遍历**，取左子树和右子树深度的最大值，然后加1（算上该层）返回上一层，该思路效率会更高。

**5.（226:Easy）（经典题）Invert Binary Tree**
* 该题和交换两个变量的值的思路类似，只不过需要递归处理左右子树而已。需要用一个临时变量存储左子树，然后使当前结点的左指针指向右子树，而右指针指向临时变量。然后递归的处理当前结点的左右子树即可。

**6.（653:Easy）（非常经典题）Two Sum IV - Input is a BST**
* 该题只需要设立一个Hash表存储目标需要元素值即可，即target = 10，当前node结点的val值为3，则在hash表中存入10 - 3 = 7，那么当某一个结点的val值为7时，说明树中存在某一个结点可以与当前结点配对，返回true。

**7.（538:Easy）（非常经典题）Convert BST to Greater Tree**
* 该题一种方法是，先遍历所有的结点并将每个结点的val值保存到list中并升序排序，然后第二次遍历树，用indexOf()在list中找到当前结点的值，并将当前结点的val值更新为greater node。
* 此外，因为是**二叉排序树**，所以所有比当前结点的val值大的结点都在右子树上，为了遍历更新所有的结点，我们采用**逆中序遍历**的顺序，先遍历所有右子树，得到右子树的所有结点值之和，也是所有比当前结点的val值大的结点值之和，然后再遍历左子树。我们**用sum值存储所有比当前结点值大的其他所有结点的val值之和**，包括当前结点的右子树结点，和当前结点的上层父结点和曾祖父结点以及它们的右子树等等。

**8.（100:Easy）（非常经典题）Same Tree**
* 一种方法是根据第一个树使用中序遍历存储到list中，然后再依照完成的中序遍历list顺序对比第二个树。这里可以每验证完一个结点，就从list中将当前头结点删除来确保同步。
* 另一种方法是按照相同的搜索顺序**同时进行递归搜索DFS**对比，代码很简洁，思路如下：
>     public boolean isSameTree(TreeNode p, TreeNode q) {
>          if(p == null && q == null) return true;
>          if(p == null || q == null) return false;
>          if(p.val == q.val)
>              return isSameTree(p.left, q.left) && isSameTree(p.right, q.right);
>          return false;
>     }

**9.（404:Easy）Sum of Left Leaves**
* 该题只需求和左子树的左叶子节点值即可，可以用一个方向参数来指示当前递归的是否是左子树。
* **注意**：求和的一定是**叶子**，而不能是中间节点！

**10.（563:Easy）（非常经典题，尤其笔记第二点）Binary Tree Tilt**
* 该题要理解题意：**absolute difference** between the sum of **all left subtree node values** and the sum of **all right subtree node values**。注意这里的当前搜索到的根节点也要算进去，它也算父节点的子树中的节点。
* Java中，我们可以**通过一个成员变量实现值的共享同步**，类似于ArrayList中，以该题的代码为例来理解：
>     public class _563_BinaryTreeTilt {
>         int result = 0;		//通过一个成员变量实现值的共享同步
>         
>         public int findTilt(TreeNode root) {
>             postOrder(root);
>             return result;
>         }
>         
>         private int postOrder(TreeNode root) {
>             if (root == null) return 0;
>             
>             int left = postOrder(root.left);
>             int right = postOrder(root.right);
>             
>             result += Math.abs(left - right);
>             
>             return left + right + root.val;
>         }
>     }

**11.（108:Easy）（经典题）Convert Sorted Array to Binary Search Tree**
* 该题要求每个树和子树都是一个平衡树，所以我们需要递归的找中点，即先在nums数组中找到中点，然后再以nums数组的中点为分界线找左半部分数组的中点和右半部分数组的中点，然后递归的去建立。**找中点的公式可以为：(start + end) / 2，start和end是当前数组开始和结束索引**。

**12.（543:Easy）（非常经典题）Diameter of Binary Tree**
* **该题需要比较每一个子树左右深度之和，而不能只比较根节点的左右子树深度之和**，因为有一个test case的答案最长路径存在于根节点的右子树中，而不是以根节点为根的树中。
* 此外，吸取第10题（563）的经验，我们**用一个成员变量maxDepth来进行全局同步**，比较**递归过程中**每一个子树的左右深度之和并**取最大**值。

**13.（107:Easy）Binary Tree Level Order Traversal II**
* 该题只需**借用HashMap**，key为深度，value为该深度下的结点val值集合，dfs建立好HashMap后，根据key值逆序建立返回列表即可。

**14.（671:Easy）Second Minimum Node In a Binary Tree**
* 该题**只需要设立两个变量分别代表“最小值”和“次小值”即可**，在dfs递归搜索的过程中依次与这两个值比较。当搜索的当前结点val值小于等于“最小值”时，才有必要递归搜索它的左右子树，因为虽然左右子树比该结点val值大，但可能比当前的“次小值”小；而当当前的结点val值大于“最小值”，无论它是否比“次小值”小，都没必要继续搜索它的左右子树，因为该结点的左右子树结点值一定大于等于该结点值，所以一定是第三小、第四小...的数，不必再递归搜索。

**15.（257:Easy）Binary Tree Paths**
* 该题只是一个简单的**DFS深度优先搜索遍历**。此外只需要注意，寻找的是一条**从根到叶子结点的路径**，叶子结点的左右子树均为null。

**16.（101:Easy）（经典题）Symmetric Tree**
* 该题只用**中序遍历**树即可，但要在遍历的同时也要对空节点作标记。而且，我们还要记录每一个结点的深度，为了保证是同一深度的结点对称，否则无法通过所有测试例。具体的实现思路可以参看代码实现。

**17.（572:Easy）（经典题）Subtree of Another Tree**
* 该题s树是参照物，我们**递归搜索s树，查找s树中与t树的根节点匹配的结点，然后比较他们的子树是否匹配**。**若s树中当前结点与t树根节点不匹配，则查看s树当前节点的左右子树中是否有与t树根节点匹配的结点**。
* 具体思路看代码实现，beat 91%。

**18.（110:Easy）Balanced Binary Tree**
* 该题只需要**记录每个结点左右子树的深度，然后作差比较**即可。用一个**成员变量作为全局变量，来表示目前遍历的所有子树是否均是平衡二叉树**。

**19.（112:Easy）Path Sum**
* 该题比较简单，只需要在递归到叶子结点时比较当前的搜索路径的val值之和是否等于sum即可。

### Tree类问题一定要注意test case中root=null的情况，此外，还要注意当整个树只由一个根节点构成时，要注意该情况的特殊处理。

**20.（437:Easy）（非常经典题）Path Sum III**
* 该题的**难度在于"如何变换路径搜索的起点且保持路径上结点值之和同步"**。我们可以**递归的调用"主函数"，并且传入当前结点的左右孩子来更改路径的起点位置**。然后就可以按照Path Sum一中的递归传值来判断是否路径val和为sum。参考的代码如下：
>     public int pathSum(TreeNode root, int sum) {
>         if(root == null)
>             return 0;
>         return findPath(root, sum) + pathSum(root.left, sum) + pathSum(root.right, sum);	//注意pathSum是变换路径的起点，findPath是以传入结点为起点进行搜索
>     }
>      
>     public int findPath(TreeNode root, int sum){		//以root为起点的向下搜索路径，sum值与主函数中的sum值不同，是剩余结点和应等于的sum值
>         int res = 0;
>         if(root == null)
>             return res;
>         if(sum == root.val)
>             res++;
>         res += findPath(root.left, sum - root.val);	//剩余结点值的和应为sum-root.val
>         res += findPath(root.right, sum - root.val);
>         return res;
>     }

`该题好像还有利用prefix来求解的方法，更高效，下次复习时参考discuss学习`

**21.（235:Easy）（非常经典题）Lowest Common Ancestor of a Binary Search Tree**
* 该题一定要注意到**题目中的关键字"Binary Search Tree"（二叉排序树）**，所以我们可以直接根据二叉排序树的性质求得答案。**假设p、q结点的值为p<q，当当前遍历的结点node.val < p时，那么Lowest Common Ancestor一定在node的右子树中；当node.val > q时，那么Lowest Common Ancestor一定在node的左子树中，当p < node.val < q时，当前结点node就是Lowest Common Ancestor**。（见代码实现1）
* 对于更一般的没有特殊性质的二叉树，我们可以递归搜索整个树，统计以某个结点为起点的路径上是否包含p、q结点，若均包含，则在LCA指针为null的情况下当前结点就是Lowest Common Ancestor，否则Lowest Common Ancestor一定在深度更低的下层某个结点上；若只包含其一或者一个都不包含，则Lowest Common Ancestor一定在上层结点上，最糟糕的情况是整个树的根节点。（见代码实现2）

**22.（501:Easy）（经典题）Find Mode in Binary Search Tree**
* 该题我是用了HashMap来统计每一个结点val值的频率，最后取频率最高的val值加入返回数组中。

`上面的方法只beat33%，discuss中应还有更高效的方法，不借助额外空间，下次复习时应该再研究`

**23.（111:Easy）Minimum Depth of Binary Tree**
* 该题只是一个简单的DFS问题，当遍历的结点是叶子时返回当前叶子的深度，否则取左右子树中深度较小值返回即可，具体思路可参看代码实现。

**24.（687:Easy）（非常非常经典题）Longest Univalue Path**
* 该题其实有点像第20题（437），但实现方法并不完全相同。该题关键点是需要分为**三种情况**来考虑（beat 97.86），示意图分别如下：
```
第一种情况：
该情况比较容易想到，一条相同值的路径就是一条由上通往下层的路径。
   2
   |
   2	
  / \
 2   3
```

```
第二种情况：
该连续路径是一条折线段，所以我们需要比较分叉点左右两侧相同路径的长度，并把左右的长度加起来。
该情况需要注意：
1、交叉点为pathLen = 1的中间结点，我们在比较它左右两侧的值时，需要让交叉点左右两侧返回的leftLen和rightLen减去当前的pathLen（1），
因为折现段并不包含第一个pathLen = 0的树根节点
2、交叉点在向上层返回值的时候，应取leftLen和rightLen中的较大值
   2    pathLen = 0
   |
   2	pathLen = 1
  / \
 2   2  pathLen = 2
      \
       2  pathLen = 3
```

```
第三种情况：并不是针对路径长度，而是针对返回值
对于pathLen = 2的val值为1的中间节点，它向上层返回时，应返回0，但由于pre结点（pathLen = 1的结点）在比较折线段长度时会减去它的
pathLen（1），所以并不影响；当前层的pathLen-1（1）与上一层的pathLen（1）相等，所以也不影响返回值（Max(leftLen, rightLen)）。
   2    pathLen = 0
   |
   2	pathLen = 1
  / \
 2   1  pathLen = 2
      \
       1  pathLen = 1
```

**25.（814:Medium）Binary Tree Pruning**
* 该题很简单，只需要递归的判断左右子树是否不含1即可。具体思路参看代码实现。

**26.（654:Medium）Maximum Binary Tree**
* 该题很简单，维护一个max最大值变量和index最大值索引即可。递归建树，具体思路参看代码实现。

**27.（513:Medium）Find Bottom Left Tree Value**
* 维护两个全局变量leftmostVal和leftmostLayer，分别存储最左侧结点值和对应的深度，当我们便利到当前的左侧结点值时，若它比之前的左侧结点还深，则更新对应的leftmostVal和leftmostLayer变量。

**28.（515:Medium）（经典题）Find Largest Value in Each Tree Row**
* 该题是一个非常典型的**BFS广度优先搜索**题目。需要注意的是，test case中会存在负数，且最后一个test case测试例是int型的最小值-2147483648，所以需要关注更新策略，将`val > max` 改为 `val >= max`。

**29.（508:Medium）（经典题）Most Frequent Subtree Sum**
* 题目中文翻译：给出一个树的根节点，要求你找到出现最频繁的子树和。一个节点的子树和是指其所有子节点以及子节点的子节点的值之和（包含节点本身）。所以最频繁的子树和是什么？如果有并列的，返回所有最高频率的值，顺序不限。
* 首先在确保已经理解题意的基础上，我们要求得所有子树的结点值之和，且用一个HashMap统计他们出现的频率（key为subtree sum，value为对应出现的频率），最后取频率最高的subtree sum返回即可。

**30.（94:Medium）（非常经典题）Binary Tree Inorder Traversal**
* 该题是对树遍历的最简单的一个应用，通常用**递归**的方法解决比较简单易理解，且在该题的test case中用递归求解可beat 90%+。
* 此外，也可以使用**迭代循环**的解法，用stack来保存之前访问过的路径即可，具体可以参看代码实现，但该思路只beat 44%。

`需要掌握循环迭代解法，下次复习时要再温习`

**31.（655:Medium）（非常经典题）Print Binary Tree**
* 该题首先要明确题意，每一层的树根结点均在它那一数组部分的中间位置。此外，我们可以用递归方法求解出树的高度，而对于返回数组每一行的长度，我们通过examples可以发现，对于高度为h的树，数组每一行的长度为**2^h-1**。
* 在明确以上几点内容后，我们可以用递归的方法在返回数组中填充整个树，具体思路可以参看代码实现。（beat 98%）

参考视频：[中文视频教程](https://www.youtube.com/watch?v=ipIL1qVAazk)

**32.（144:Medium）（非常经典题）Binary Tree Preorder Traversal**
* 该题和第30题（94）一样，可以用递归和循环迭代两种方法，但是递归的效率会更高一些（beat 98%），且更易懂。

`需要掌握循环迭代解法，下次复习时要再温习`

**33.（623:Medium）Add One Row to Tree**
* 该题还是**BFS广度优先搜索遍历**的一个简单应用，当找到d-1层以后，便可以按题目要求来新增一层子结点，具体实现请参考代码实现，思路简单清晰。

**34.（230:Medium）（非常非常经典题）Kth Smallest Element in a BST**
* 该题是一道非常好的题目，一种方法当然是忽略二叉排序树的性质，**暴力求解**，用一个ArrayList列表来维护最小的k个元素值，然后不断更新它，最后返回这个列表的首元素，但该思路效率极低（因为没有用二叉排序树的性质），只beat 4%。
* 第二种方法是灵活**运用二叉排序树的性质**求解，因为**中序遍历的顺序是先左子树、根节点、右子树，正好在二叉排序树中是值递增的顺序**，所以我们只需要从整个树的最左叶子开始，用中序遍历不断回溯递归，当计数器的值为k时，当前结点值就是答案，具体实现思路见代码。

`该题第二种思路除了上面的一种思考方式外，还有其他实现解法，下次复习时应该参看学习`

**<35>.（337:Medium）（非常非常非常经典题）House Robber III**
* 该题其实是**动态规划题目**，需要维护两个状态变量，偷这个叶子结点房子和不偷这个叶子结点房子。**如果偷当前结点房子，则相邻房子不能偷；如果不偷当前房子，则相邻房子可以偷也可以不偷，因为要获取最多偷的钱，所以取相邻房子偷或不偷的最大值**。整个实现思路是bottom-up的，即由下到上的。

**非常非常好的参考视频教程**：[House I/II/III动态规划问题全解析](https://www.youtube.com/watch?v=-i2BFAU25Zk)

## “动态规划DP问题”的四个关键点
### 在上面的视频教程中提到DP问题的四个关键点：
### 1.state：确定动态规划推导过程中的状态，对于某一位置i，可能有1个或多个状态 
### 2.init：dp数组或变量初始化的值是什么 
### 3.func：确定转移方程，i状态的值只能与之前状态的值有关
### 4.result：函数最终返回的结果应该是什么，直接返回dp[n]还是需要取某几个dp状态的最大值

**36.（684:Medium）（非常非常经典题）Redundant Connection**
* 该题其实**本质是判断给定的两个结点是否在同一个连通分量中**，如果不在同一个连通分量中，则将两节点所在集合合并为一个集合（连通分量）；否则，连接当前两个结点的边就是多余的。
* 处理上述图论连通分量的问题通常使用**Union-Find方法**，用一个roots数组保存每个结点的父结点，下标索引代表结点值。当下标索引i和roots数组对应位置上的roots[i]相等时，该结点值为i的结点就是它所在连通分量的根。那么**Find操作**就是给定一个结点x，向上回溯寻找某个结点i，满足roots[i]=i，该结点i就是x的根节点。对于**Union操作**，给定两个结点x和y，它们的根节点分别为i1和i2，那么union就是执行roots[i1]=i2的操作，使i1和i2代表的两个连通分量合并。

`感觉该题是图论graph题，而不是一个tree题`