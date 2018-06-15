### 该页笔记始于"2018.6.13"，结于“2018.6.XX”，使用Java语言

### 贪心算法的原理等知识建议参看《算法导论》学习

***

**1.（455:Easy）Assign Cookies**
* 该题是一道非常简单的贪心算法题目，为了保证分到曲奇饼的小孩个数足够多，我们尽量用较小的曲奇饼满足greedy factor较小的小孩，而将较大size的曲奇饼分给较大greedy factor的小孩。

**2.（406:Medium）（非常非常经典题）Queue Reconstruction by Height**
* 其实该题**很难辨别清楚：在局部条件下，最好的选择究竟是什么？**根据思考和提示，我们可以在**直观**上这样认为，排序应该整体上是按高度排序，但又需要同时考虑到该位置前有多少个比他高或与他相等的人数，但所谓的局部最优个人感觉在该题中体现并不清晰。
* 其实解决该题还是需要运用一个技巧，那就是题目中的`k`的束缚。**如果我们从高到低进行从无到有的排序,先排个子高的人,那么假如接下来排与他同高或比他低的人时,之前排过的人数一定会被算入`k`中,但后排序的人数不会对之前已排序的人的`k`值产生影响**。因此，一个排序的过程可以理解为：**从高到底、k值从小到大的顺序，将当前的人people[i]插入到之前已排序序列的people[i][1]位置上**。

**3.（392:Medium）（经典题）Is Subsequence**
* 该题说实话是很简单的，正如之前我们在String类题目中碰到的子序列匹配问题，当判断一个字符串是否包含某个子序列的时候，我们以子序列为基准，不断向后移动指向字符串的指针进行比较即可。

`该题也有动态规划的解法，可能是t的前j个字符是否包含s的前i个字符的思路，下次复习时可以仔细研究一下。同时follow up下次复习时也需要搞懂`

**4.（452:Medium）（非常经典题）Minimum Number of Arrows to Burst Balloons**
* 这道题属于Greedy题目，所以直接从直觉上进行判断，如何才能以最少的箭射穿尽量多的气球。当然**要寻找一个公共的区间，它可以尽量多的包含气球，最后我们找到的最少区间数就是射箭的个数**。换句话说，我们从头开始遍历points数组，当已经求得的区间与当前遍历的区间有重合时，我们更新该已求得的区间为两者的交集，否则另开一个新的区间，该新区间就是当前遍历的未重叠区间。但该方法需要借助ArrayList来存储区间集合，效率并不高，beat 15%。
* 为了方便处理，类似于动态规划中的任务调度问题，我们根据区间的起始坐标进行排序，这样每次遍历区间时只需要与之前已求得区间集合的最后一个区间进行比较即可。
* 第二种方法是discuss的高票答案：我们**以气球的结束位置排序，并尽可能在当前气球的结尾位置射箭来射穿该气球及范围包含该结尾位置的气球**。代码思路如下：
```
public int findMinArrowShots(int[][] points) {
        if (points.length == 0) {
            return 0;
        }
        Arrays.sort(points, (a, b) -> a[1] - b[1]);
        int arrowPos = points[0][1];
        int arrowCnt = 1;
        for (int i = 1; i < points.length; i++) {
            if (arrowPos >= points[i][0]) {
                continue;
            }
            arrowCnt++;
            arrowPos = points[i][1];
        }
        return arrowCnt;
}
```
* 其实以上两种方法本质上思想是相同的

**5.（435:Medium）（非常经典题）Non-overlapping Intervals**
* 直观上感觉：**我们应该删除区间范围大的元素，而留下区间范围小的元素**。为了方便处理，做到区间范围的合理处理，应该先将数组进行**排序**。在排序时，可以根据区间的起点进行排序，也可以根据区间的结点进行排序。我在处理时，是**根据起点进行排序**，用preStart和preEnd记录之前一个区间的范围，如果当前区间与之前区间有重叠，则需要删除其中一个区间。在删除时，我们需要考虑，preEnd若比当前区间的结点值还大，则需要更新preStart和preEnd为当前的区间范围，删除之前的区间，因为我们要**保证之前区间对之后区间的影响尽量小**；否则我们删除当前区间。若当前区间与之前区间范围不重叠，则更新preStart和preEnd为当前区间值即可。
* 从Leetcode的提交结果上来看，**根据区间结点值进行排序，处理起来会更简单，效率会更高**。因为**按结点值进行升序排列，我们每次若进行删除时，一定删除的是结点值在后的区间，因为之前的区间对之后区间的影响肯定相对会更小**。实现参看代码。
* **注意**：区间的start、end可能为负数。

**6.（738:Medium）（非常经典题）Monotone Increasing Digits**
* **分两种情况**：如12345这样**本身各位数字就是单调递增的数字，则直接返回原数即可**。而**对于本身非单调递增的数字，则再细分为两种情况**。
* 非单调递增的数字：1.**如123421这样的数字**，在i=4时出现递减，则再[0,2]范围内保留原数即可，i=3的数字要进行减1，而i>3的数字全部填充为9。2.**如345521这样的数字**，在出现递减趋势i=4时，i=2和i=3的数字相同，此时我们应从i=2处就进行预处理，将i=2的数字进行减1，而i>2的数字应全部填充为9。因为如果要将i=3的数字减1，则最后结果为345499，仍然不是单调递增的。（beat 50%）

**7.（649:Medium）（非常经典题）Dota2 Senate**
* 该题是贪心算法题，**为了争取利益的最大化，R党派参议员一定优先禁止相邻最近的下一个D党派参议员的权利，同样D党派也是优先禁止相邻下一个最近的R党派参议员权利**。为了便于做出上述决策，我们**分别用两个队列保存两个党派参议员的下标索引，同时取队列头进行比较**，索引低的参议员会禁止另一个其他党派索引高的参议员，然后**将该索引小的参议员的索引加n再次插入队尾，代表该参议员可以进入下一轮的投票过程**。

**8.（376:Medium）（非常非常经典题）Wiggle Subsequence**
* 该题用贪心算法思想非常经典，非常奇妙。我们可以发现，如果要使数字序列相邻两数的difference上下摆动，要做到：小->大->小->大->...，而**应用贪心算法思想，若要使该符合条件的子序列长度尽量长，应使小的数尽量小，大的数尽量大，这样才能找到一个最长子序列**。我们可以参考下面的示例进行理解：

Now for explanation, we take example series:`2,1,4,5,6,3,3,4,8,4`

`First we check if the series is starting as (big, small) or (small, big). So as 2,1 is big, small. So we will start the loop as we need small number first that is 1 as 2 is already there.`

`Step 1: First we check our requirement is to get small number. As 1<2 so the series will be 2,1`

`Step 2: Now we need big number that is  greater than 1. As 4>1 so series  will be 2,1,4`

`Step 3: Now we need small number. But 5>4 so 4 will be replaced by 5. So the series will become 2,1,5`

`Step 4:  We need small number. But 6>5. Series will be 2,1,6`

`Step 5: Require small number. 3<6. Series will be 2,1,6,3`

`Step 6: Require big number. 3=3. No change in series 2,1,6,3`

`Step 7: Require big number. 4>3. Series will become 2,1,6,3,4`

`Step 8:  Require small number. 8>4. 8 will  replace 4 and series will become 2,1,6,3,8`

`Step 9: Require small number. 4<8. So final series will  be 2,1,6,3,8,4`

Answer is 6.

`该题可能也可以用DP动态规划求解，下次复习时再研究`

**9.（842:Medium）（非常经典题）Split Array into Fibonacci Sequence**
* **做该题前参考Leetcode 第306题Additive Number**。306题是要返回True和False，这个是要求返回具体的一个例子。
* 该题discuss中的参考答案是利用backtracking回溯，类似于暴力求解来做的，它对于所有的切分都进行一次尝试，最后找到合适的切分，然后进行更深层次的递归。具体思路可以参看代码实现及注释。

**10.（134:Medium）（非常非常经典题）Gas Station**
* 感觉该题并不是一个典型的贪心算法题目。
* 非常经典的一道题。可以转换成求最大连续和做，但是有更简单的方法。**基于一个数学定理**：

>     如果一个数组的总和非负，那么一定可以找到一个起始位置，从他开始绕数组一圈，累加和一直都是非负的

（证明貌似不难，以后有时间再补）

有了这个定理，判断到底是否存在这样的解非常容易，只需要把全部的油耗情况计算出来看看是否大于等于0即可。

那么如何求开始位置在哪？

注意到这样一个**现象**：

1. 假如从位置i开始，i+1，i+2...，一路开过来一路油箱都没有空。说明什么？说明从i到i+1，i+2，...肯定是**正积累**。
2. 现在突然发现开往位置j时油箱空了。这说明什么？说明从位置i开始没法走完全程(废话)。那么，我们要从位置i+1开始重新尝试吗？不需要！为什么？**因为前面已经知道，位置i肯定是正积累，那么，如果从位置i+1开始走更加没法走完全程了，因为没有位置i的正积累了**。同理，也不用从i+2，i+3，...开始尝试。所以我们可以放心地从位置j+1开始尝试。
* **参考链接**：[中文博客](https://www.cnblogs.com/boring09/p/4248482.html)