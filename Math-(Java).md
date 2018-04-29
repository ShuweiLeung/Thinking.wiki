### 该页笔记始于"2018.4.22"，结于“2018.x.x”，使用Java语言

***
### 当我们求一个数的所有因子时，We only need to consider factors up to √n because, if n is divisible by some number p, then n = p × q and since p ≤ q, we could derive that p ≤ √n.

Let's write down all of 12's factors:
```
2 × 6 = 12
3 × 4 = 12
4 × 3 = 12
6 × 2 = 12
```
As you can see, calculations of 4 × 3 and 6 × 2 are not necessary.

***

**1.（9:Easy）Palindrome Number**
* 很简单，考察回文序列的定义，可以把int转成String，然后将其倒置reverse后，比较其与原数是否相等，相等返回true，否则返回false。

**2.（728:Easy）Self Dividing Numbers**
* 只需要让区间内的数字分别除以它的各个digits即可，注意若某一位为0则直接跳过该数。

**3.（812:Easy）Largest Triangle Area**
* 用三个for循环，在最内层算出三个点构成的三角形的边，然后根据面积公式求解即可。

**4.（258:Easy）Add Digits**
* 该题只需要将int数转化为char数组，然后返回求和直到结果为个位数即可。
* 该题还有O(1)的解法，具体解释和实现参看链接：[O(1)-time O(1)-space 1 Solution](https://leetcode.com/problems/add-digits/discuss/68580/Accepted-C++-O(1)-time-O(1)-space-1-Line-Solution-with-Detail-Explanations)

**5.（171:Easy）（经典题）Excel Sheet Column Number**
* 该题类似于26进制数转化为10进制数，需要用到幂函数。

**6.（168:Easy）（经典题）Excel Sheet Column Title**
* 本质是10进制数转为26进制数，注意：由于下标从1开始而不是从0开始，因此要减一操作。

`10进制数向其他进制数的转化还不熟悉，需要强化练习`

**7.（598:Easy）（经典题）Range Addition II**
* 一开始按照题目**创建一个全0的M矩阵**，然后对其进行操作，虽然思路正确，但其实没有理解问题的本质，当矩阵大小为最大时**超时**。
* 其实我们可以发现，**值最大的元素个数，其实就是所有操作所包含的最小面积的矩形大小**，因为所有操作的元素增加范围都是从0开始的。因此我们只需要求这个最小矩形的边界即可（实现过程参考代码）。

**8.（453:Easy）（经典题+）Minimum Moves to Equal Array Elements**
* 该题用了一个**逻辑反转**的技巧，我们将n-1个数字加一，相当于将剩余的那个数减一。因此，最优的方法是将n-1个数都减至n个数中的最小值。

**9.（415:Easy）Add Strings**
* 该题和String类Medium难度43题multiply strings的思路一样，维护一个进位即可

**10.（202:Easy）Happy Number**
* 循环对每个digit求平方后取和，直到和为1时返回true。对于非happy number，我们需要建立一个set集合，存储每一个digit平方和的结果，若某结果重复出现则说明有循环，返回false。

**11.（326:Easy）（公式转换）Power of Three**
* 利用log函数，以log以10为底来模拟log以3为底：**log10(n)/log10(3) = log3(n)**，若结果为整数说明n是3的幂次。

`该类型题最快的方法是利用位运算，下次复习时再研究学习`

**12.（231:Easy）Power of Two**
* 思路同第11题（326）。

**13.（263:Easy）Ugly Number**
* 只需要重复测试当前的n值是否能被2、3、5其中之一除尽，若某一刻2、3、5都不能除尽则返回false，若最终的n值=1则返回true。

**14.（645:Easy）（经典题）Set Mismatch**
* 该题与Array类中Medium类第43题（565）非常相似，因为数组中的元素值在[1,n]之间，所以对于长度为n的数组，对应的数组下标在[0,n-1]之间。从左至右遍历数组，当nums[abs(nums[i])-1]为正数时，将其置为对应的相反数；若为负数，则说明之前有相同的元素值abs(nums[x])=abs(nums[i])已将其置为负，那么此时该负数的下标索引+1就是重复数字。之后再次遍历数组，剩余唯一的正数对应的下标+1就是缺失的证书。

**15.（367:Easy）（经典题）Valid Perfect Square**
* 该题的解法有很多，第一种当然是最容易想到的**brute force暴力解法**，可惜**超时**。
* 第二种解法利用一条**数学性质**：完全平方数是一系列奇数之和，时间复杂度为O(sqrt(n))。例如：

1 = 1

4 = 1 + 3

9 = 1 + 3 + 5

16 = 1 + 3 + 5 + 7

25 = 1 + 3 + 5 + 7 + 9

36 = 1 + 3 + 5 + 7 + 9 + 11

....

1+3+...+(2n-1) = (2n-1 + 1)n/2 = n*n
* 第三种解法是**二分查找**，时间复杂度为O(logN)，在这里直接贴上代码：
>     public boolean isPerfectSquare(int num) {
>        long left = 0, right = num;
>        while (left <= right) {
>            long mid = left + (right - left) / 2, t = mid * mid;
>            if (t == num) return true;
>            else if (t < num) left = mid + 1;
>            else right = mid - 1;
>        }
>        return false;
>     }

**16.（172:Easy）（经典题）Factorial Trailing Zeroes**
* 0总是由2*5产生的，而2的个数总是多于5的个数，因为从1到n，至少有n/2个偶数，但是5的倍数的数却很少，因此我们只需要统计5的个数。那么如何在log数量级时间复杂度内计算出5的个数呢？我们需参考以下例子推算：

**例1**

`n=15`。那么在`15!` 中 有`3`个`5`(来自其中的`5`, `10`, `15`)， 所以计算`n/5`就可以。

**例2**

`n=50`。与例1相同，计算`n/5`，可以得到`10`个`5`，分别来自其中的`5`, `10`, `15`, `20`, `25`, `30`, `35`, `40`, `45`, `50`，但是在`25=5*5`中其实是包含`2`个`5`的，如果只做`50/5`的计算，我们忽略了`25`提供的另外一个`5`，这一点需要注意。因此，我们还需求`50/25`，得到由`25`, `50`的因子`25`提供的额外的一个`5`（此处除以25的结果是2不是4，是因为一个25因子提供的其中一个5已经在n/5的过程中考虑在内）。

所以除了计算n/5， 还要计算n/5/5, n/5/5/5, n/5/5/5/5, ..., n/5/5/5,,,/5直到商为0，然后就和，就是最后的结果。

`这里5的计算规律还需在下次复习时与同学进行讨论`

**17.（441:Easy）（经典题）Arranging Coins**
* 该题的本质是：1+2+3+4+...+m = (m+1)m/2，求最大的m值，使(m+1)m/2恰好小于等于n。因为m*m可能大于int的最大表示范围，所以我们用long来进行计算，最后返回时只需要强制转换一下类型即可。**若从m=1开始尝试，则会“超时”**，所以我在这里采用**二分查找**的思路，当low=high时，判断(low+1)*low/2是否大于n，若大于n则返回low-1，否则返回low。

`discuss中也有brute force的解答，但我自己尝试不能通过测试例，不知道为什么`

**18.（507:Easy）Perfect Number**
* 一种方法是求出num的所有因子，但不能使用brute force的暴力方法，会超时。为了避免time out，我们需要让i从1开始测试到num/2，若num%i=0，那么与i对应的另外一个因子是num/i，当num/i >= i时说明因子还不会出现重复，所以可以向因子集合中持续添加，但若num/i < i，说明因子开始与之前结果对称出现，即之前i是3，num/i是4；现在i是4，num/i是3，此刻应退出循环，已找齐num的所有因子。（其实i*i < num的i值才可能是num的因子）

`上面的方法只beat 9%，下次复习时需要参看discuss学习更高效的解法`

**19.（633:Easy）（经典题）Sum of Square Numbers**
* 思路同第18题（507）类似，i从0开始增大，当i * i < num时才进入循环，然后计算sqrt(num - i * i)，得到的值若为一个整数则返回true，否则i+1进行下一次循环。当sqrt(num - i * i) < i时，退出循环返回false，道理同第18题（507）中所述一样。（beat 41%）
* 该题也可用**双指针法**进行求解，更高效beat 90%+，初始值low = 0，high = sqrt(num)，cur = left * left + right * right，当cur < num, left++；若cur > num，right--；若cur = num，返回true。代码如下：
>     public boolean judgeSquareSum(int c) {
>       if (c < 0) {
>           return false;
>       }
>       int left = 0, right = (int)Math.sqrt(c);
>       while (left <= right) {
>           int cur = left * left + right * right;
>           if (cur < c) {
>               left++;
>           } else if (cur > c) {
>               right--;
>           } else {
>               return true;
>           }
>       }
>       return false;
>     }

**20.（400:Easy）（经典题）Nth Digit**
* 先判断第n位是在几位整数上，然后判断这个几位整数具体是哪个整数，然后返回对应整数的对应位，思路直接参考下面的代码：（beat 99%）
>     public int findNthDigit(int n) {
>           int len = 1;        //从个位数开始尝试
>     	    long count = 9;     //从1-9开始算起
>           int start = 1;      //个位数的起始值是1
>     
>     	    while (n > len * count) {
>     		    n -= len * count;
>     		    len += 1;       //尝试2位数、3位数...
>     		    count *= 10;    //尝试10-99（90个数），100-999（900个数）...
>     		    start *= 10;    //2位数的起始值是10，3位数的起始值是100...
>     	    }
>     
>     	    start += (n - 1) / len;     //定位第n位是在哪一个整数上
>     	    String s = Integer.toString(start);     
>     	    return Character.getNumericValue(s.charAt((n - 1) % len));      //返回对应整数上的对应位
>     }

**21.（69:Easy）（经典题）Sqrt(x)**
* 该题和第15题（367）的第三种解法**“二分查找”**的思路相同，只需要一直比较mid*mid与x的值即可。需要**注意**，为了**避免平方值越过int的上界，这里我们将low、high、mid都设为long型**。

**22.（204:Easy）（非常经典题）Count Primes**
* 该题最直观的方法，就是暴力尝试从2到n-1的每一个数，查看是否能被n除尽，显然该法是**超时**的。
* 第二种方法运用了小的技巧，我们知道，一个数的因子，我们只需要遍历从i=1到i=sqrt(n)，即可全部得出，对大于sqrt(n)的因子，可通过其对应的另一半因子得到n/i(i < sqrt(n))。基于此，我们尝试从i=2到i=sqrt(n)的每一个数，若存在某个i能被n整除则n为非质数，否则n为质数。虽然时间复杂度为O(sqrt(n))，但也**超时**。
* 正确的高效的解法是**埃拉托斯特尼筛法Sieve of Eratosthenes**。这个算法的过程如下图所示，我们从2开始遍历到根号n，先找到第一个质数2，然后将其所有的倍数全部标记出来，然后到下一个质数3，标记其所有倍数，一次类推，直到根号n，此时数组中未被标记的数字就是质数。（时间复杂度为O(nloglogn)，空间复杂度为O(n)，beat 82%）

![](https://upload.wikimedia.org/wikipedia/commons/b/b9/Sieve_of_Eratosthenes_animation.gif)

**23.（7:Easy）Reverse Integer**
* 该题比较简单，通过将其转化为字符串然后进行反转即可。需要注意：1. x若为负数则需要注意**“负号”** 2. 当数字反转的结果超过int的表示上下界时，用Java的**异常机制**进行捕捉判断。

**24.（413:Medium）Arithmetic Slices**
* 该题一开始考虑用滑动窗口的思路去求解，但仔细分析后发现其实没有那么复杂。我们只需要用指针i从左到右遍历数组，**把每一个位置都当作slice (P, Q)的起点P**，然后先进行长度为3的sequence试探，判断是否为arithmetic slice，若是，记录当前相邻元素的差值diff，继续进行长度为4、5...的sequence试探直到不满足条件为止，然后i+1，进行下一个位置P的尝试。（beat 100%）

**25.（462:Medium）Minimum Moves to Equal Array Elements II**
* 该题与Minimum Moves to Equal Array Elements I有一些区别，II中可以一次增加1个元素的值，但I中只能一次增加n-1个元素的值。因此我们不能采取与I相同的策略，而应该寻找nums中的中位数，即离所有数最近的一个数作为变化标准

**26.（535:Medium）Encode and Decode TinyURL**
* 该天是一个设计类题目，想Accepted很容易，关键是借助HashMap如何做好key:longUrl到value:shortUrl的映射。这里个人认为最好是使用hash函数，那么如何设计hash函数，**设计一个合理的不重复的hash函数就是关键**。

**27.（319:Medium）（经典题）Bulb Switcher**
* 一开始尝试用**哈希表（HashSet）**来做，表中存储的只有亮着的灯泡，但**超时**。当然实例化一个数组进行求解也是可行的，但是当输入的n很大时，初始化数组的开销一定很大，所以不必尝试一定是超时的。
* 正确的解法是**从数学或规律的角度来解决**：当一个灯泡被执行偶数次switch操作时（包括0次）它是关着的，当被执行奇数次switch操作时它是开着的，那么这题就是要找出哪些编号的灯泡会被执行奇数次操作。
* 现在假如我们执行第i次操作，即从编号i开始对编号每次+i进行switch操作，对于这些灯来说，如果其编号j（j=1,2,3,⋯,n）能够整除i，则编号j的灯需要执行switch操作。具备这样性质的i是成对出现的，比如：j=12时，编号为12的灯，在第1次，第12次；第2次，第6次；第3次，第4次一定会被执行Switch操作，这样的话，编号为12的等肯定为灭。即，**j的所有因子都会被执行操作选中，而所有因子是不重复且是成对出现的**。
* 但是当**完全平方数**36就不一样了，因为他有一个特殊的因数6，这样当i=6时，只能被执行**一次**Switch操作（完全平方数两个因子相同，只被执行一次，6=6），这样推出，完全平方数一定是亮着的，所以`本题的关键在于找完全平方数的个数 sqrt(n)`。

**28.（672:Medium）Bulb Switcher II**
* 纯数学题。
如果我们使用了 button 1 和 2, 其效果等同于使用 button 3 。类似的..

`1 + 2 --> 3`, `1 + 3 --> 2`, `2 + 3 --> 1`

所以，只有 `8` 种情形。

`All_on`, `1`, `2`, `3`, `4`, `1+4`, `2+4`, `3+4`

即有 8 种独立的按钮操作（假设原来的状态是 on, on, on, on） :

1                                             (off, off, off, off)

2                                             (on, off, on, off)

3                                             (off, on, off, on)

4                                             (off, on, on, off)

1 + 4                                         (on, off, off, on)

2 + 4                                         (off, off, on, on)

3 + 4                                         (on, on, off, off)

1 + 2 + 3 == 3 + 3                            (on, on, on, on)

`该题下次复习时还需和其他同学讨论，感觉考察的知识有点偏`

**29.（781:Medium）（经典题）Rabbits in Forest**
* 感觉该题有点像找规律的题，首先是受到题目中样例的启发。我们举个例子就能说明**该问题的本质**：假如answers = [3,3]，那么我们可以认为有一个大小为4的兔子群体，回答的都是该同一群体中的兔子；当answers = [3,3,3,3]时，该大小为4的群体均已参与了回答；当answers = [3,3,3,3,3]，我们首先可以拿前面的规律进行化简，首先将前4个回答的兔子归为一个群体，那么剩余的最后一个兔子只能是另外一个大小为4的群体中的兔子，这样，兔子的总数最少就为4+4=8。
* 基于上例，我们需要用一个**HashMap统计各个回答与对应的回答数**，当“回答+1”大于等于回答的兔子数时，我们可以将其同一归为大小为“回答+1”的兔子群体，当“回答+1”小于回答的兔子数时，我们就需要迭代的将回答的兔子数减去“回答+1”的大小值，同时在总兔子数上加“回答+1”的大小值，直到回答的兔子数小于等于0。

**30.（789:Medium）Escape The Ghosts**
* 该题看似复杂，其实并不难，**题目中有两个关键点**：1. 幽灵可以在我们移动的同时也进行移动，当然，**幽灵也可以选择不动** 2. 当幽灵和我们同时到达target时，也被视为游戏失败
* 基于上述分析，只要幽灵可以先一步或同时到达target位置并且保持不变，游戏一定是失败的。所以，只要存在一个幽灵的位置比源点(0,0)位置距target近，那么游戏一定失败。这里需要**注意**：**距离的衡量方式并不是直线距离（sqrt((a1-a2)^2+(b1-b2)^2)），而是曼哈顿距离(abs(a1-a2)+abs(b1-b2))**。因为，每次移动均是水平或纵向的移动，而不能沿对角线直接移动，所以用直线距离衡量并不准确。

**31.（343:Medium）（非常经典题）Integer Break**
* 该题有两种方法，一种是**dp动态规划思想**，另一种是**数学推导**的方法。
* **动态规划思想**：我们维护一个dp数组，dp[i]表示数字i分解后数字乘积的最大值。对每一个数字i，我们将其从j=1开始分解为j与i-j，并求得分解后数值乘积，取其中的最大值。递推公式为**dp[i] = Math.max(dp[i], (Math.max(j,dp[j])) * (Math.max(i - j, dp[i - j])))**，可以这样理解：**i被分为j与i-j，而j又可以被分为多个数的和，它们的积为dp[j]；同样i-j也可以被分为多个数的和，它们的积为dp[i-j]；所以Math.max(j,dp[j])是选取较大的j，Math.max(i - j, dp[i - j])是选取较大的i-j**。
* **数学推导思想**：这道题给了我们一个正整数n，让我们拆分成至少两个正整数之和，使其乘积最大，题目提示中让我们用O(n)来解题，而且告诉我们找7到10之间的规律，那么我们一点一点的来分析：

正整数从1开始，但是1不能拆分成两个正整数之和，所以不能当输出。

那么2只能拆成1+1，所以乘积也为1。

数字3可以拆分成2+1或1+1+1，显然第一种拆分方法乘积大为2。

数字4拆成2+2，乘积最大，为4。

数字5拆成3+2，乘积最大，为6。

数字6拆成3+3，乘积最大，为9。

数字7拆为3+4，乘积最大，为12。

数字8拆为3+3+2，乘积最大，为18。

数字9拆为3+3+3，乘积最大，为27。

数字10拆为3+3+4，乘积最大，为36。

....

* 那么通过观察上面的规律，我们可以看出**从5开始，数字都需要先拆出所有的3，一直拆到剩下一个数为2或者4，因为剩4就不用再拆了，拆成两个2和不拆没有意义，而且4不能拆出一个3剩一个1，这样会比拆成2+2的乘积小**。那么这样我们就可以写代码了，先预处理n为2和3的情况，然后先将结果res初始化为1，然后当n大于4开始循环，我们结果自乘3，n自减3，根据之前的分析，当跳出循环时，n只能是2或者4，再乘以res返回即可。

**32.（357:Medium）（非常经典题）Count Numbers with Unique Digits**
* 该题有两种方法，一种是**类似于DP动态规划**的解法（其实可以不使用DP），另一种是**DFS深度搜索**的解法。
* **类DP解法**：该方法较易理解，简单来说就是从最高位开始算起，因为n位数的最高位不能是0，所以有1-9共9个数字可以选择，而次高位除去最高位数字，加上0的话有9个数字可供选择安放，同理次次高位有8个数字...而11位数必定有两位数字出现重复，因为单个位的数字只有0-9共10个数字。具体的推导见下：

This is a **digit combination problem**. Can be solved in at most 10 loops.

When n == 0, return 1. I got this answer from the test case.
	
When n == 1, _ can put 10 digit in the only position. [0, ... , 10]. Answer is 10.
	
When n == 2, _ _ first digit has 9 choices [1, ..., 9], second one has 9 choices excluding the already chosen one. So totally 9 * 9 = 81. answer should be 10 + 81 = 91

When n == 3, _ _ _ total choice is 9 * 9 * 8 = 684. answer is 10 + 81 + 648 = 739
	
When n == 4, _ _ _ _ total choice is 9 * 9 * 8 * 7.
	
...
	
When n == 10, _ _ _ _ _ _ _ _ _ _ total choice is 9 * 9 * 8 * 7 * 6 * 5 * 4 * 3 * 2 * 1
	
When n == 11, _ _ _ _ _ _ _ _ _ _ _ total choice is 9 * 9 * 8 * 7 * 6 * 5 * 4 * 3 * 2 * 1 * 0 = 0。当某数字有11位的时候必定重复

* **DFS深度搜索**：DFS其实一开始并不容易想到，为了使用DFS，我们需要维护一个**长度为10的布尔数组used，它的数组下标为0-9代表某一位上可以安放的数字**，当当前位要放置i的时候，used[i]置为true，代表已经使用过，那么当再往深层搜索时，我们只能在下一位上放置之前没有出现过的数字（used[i]为false的数字i)，而在计数时，我们**用count变量保存当前层的数字"ab"和以"ab"为前缀的其他位数不重复的数字"abXYZ..."**。因为搜索同时是横向进行的，当我们在某一层置used[i]=true并调用递归函数后，需要再将used[i]置为false，因为在下一次"循环"(注意不是"递归"),我们要置used[i+1]为true从而保持搜索深度相同。（具体实现请参看代码实现及注释）

**33.（592:Medium）Fraction Addition and Subtraction**
* 该题其实难度并不大，关键就是**将分数从字符串中分离出来**。我在这里是用两个ArrayList容器分别存储分子和分母，相同位置i的分子和分母组成对应的分数。同时，减一个分数看作加上一个负的分数，那么运算可以大大化简。我们只需要将所有分母相乘后计算所有对应倍数的分子的和，然后利用辗转相除法找到最大公因数化简后即可得到答案。

**34.（423:Medium）（经典题）Reconstruct Original Digits from English**
* 该题需要用到一个**小技巧**：

`zero`: Only digit with `z`

`two`: Only digit with `w`

`four`: Only digit with `u`

`six`: Only digit with `x`

`eight`: Only digit with `g`

对于`one`, `three`, `five`, `seven`, `nine`，The odd ones for easy looking, each one's letters all also appear in other digit words.因此我们需要先将偶数digit算出来，然后再依次算奇数digit。
* so we only need to count the unique letter of each word, because the input is always valid.（具体思路可以参看代码实现）

**35.（593:Medium）（经典题）Valid Square**
* 该题需要借用**向量的性质**：对于vector1 = (x1,y1) vector2 = (x2,y2)  若**两向量平行**：x1 * y2 = x2 * y1； 若**两向量垂直**：x1 * x2 + y1 * y2 = 0。
* 因此我们首先确定四边形的四边相等后，利用上述向量的性质进行进一步判断。
* **注意**，若以p1点作为基准，我们需要将p4替换为p1的对点，即p1p4边是四边形的最长对角线。（beat 92%）

**36.（640:Medium）Solve the Equation**
* 该题思路比较清晰，只需要根据'='将输入的等式划分为两部分，分别统计各部分的x系数和实数值，最后分别进行对比即可。（beat 90%）
* **注意**：当x的系数为1时，i=j，应显式设置数字为1，而不是通过截取子串的方式获得系数。

**37.（264:Medium）（非常非常经典题）Ugly Number II**
* 从题目例子中我们可以发现，已给出的前10个ugly numbers均是质数2、3、5的倍数，于是我们可以推断，ugly numbers可以分为三个序列的结合：

(1) **1**×2, **2**×2, **3**×2, **4**×2, **5**×2, …
	   
(2) **1**×3, **2**×3, **3**×3, **4**×3, **5**×3, …
	   
(3) **1**×5, **2**×5, **3**×5, **4**×5, **5**×5, …

 We can find that **every subsequence is the ugly-sequence itself (1, 2, 3, 4, 5, …) multiply 2, 3, 5**.
* 像**merge-sort**一样，我们**每次选取三个序列中最小的数放到ugly number的第i个位置上**，最终返回第n个位置的数即是答案。
* 需要**注意**：**上面序列中2、3、5质数乘以的因子并不是连续递增的**，即7、11、13等因子不能与2、3、5相乘，因为会引入除2、3、5以外的其他因子，从而导致乘积的结果不是ugly number。因此，质数2、3、5只能与之前已经求出的ugly数字（相当于上面序列的乘积因子）相乘，这样才能同时保证ugly number是递增的，而且每次选取的ugly number也是当前最小的。

`个人认为该题非常好，具体的实现细节请参看代码及其注释`

**38.（313:Medium）（非常经典题）Super Ugly Number**
* 该题与第37题（264）Ugly Number II的思路基本一抹一眼，只是各序列指向ugly数组的指针从变量改为数组，具体细节请参看第37题（264）的笔记及该题代码。

**39.（279:Medium）（非常经典题）Perfect Squares**
* 该题使用**动态规划**进行求解，关键是找到递推式，对待求的n，可以分为n-i*i和i*i两个数，而n-i*i可以由dp[n-i*i]个平方数求得，而i*i可以由1个平方数即i求得，而dp[n]初始化为n（即当作由n个1组成），可得递推公式为dp[n]=min(dp[n],dp[n-i*i]+1)（对所有的i*i<=n中的i进行尝试）。（beat 37%）

`该题除了动态规划外，还可以用“四平方和定理”进行求解，且除了该动态规划思路外，还有其他的可能更高效动态规划思路，下次复习时需要研究学习`

## 这里谈一谈动态规划的“递推式”
### 显然动态规划在如今已做过的题目中出现频率相当高，而动态规划的核心在于寻找“递推式”。通过该题，我们发现动态规划问题中，某一状态的值“并不一定”是一次性就能决定的，可能也存在多次循环尝试比较的过程。而且，动态规划的“核心”就是借助之前的状态值来推算现有状态值，所以我们在寻找递推式时可以尽量往这个思路上靠拢。
### 此外需“格外注意”：1. DP思想中，对i=0..n，当我们求出dp[i]后，计算以后的dp[i+1]、dp[i+2]...是不能修改之前已经计算好的dp值的(dp[i])。但允许在计算dp[i]的循环中，多次更新dp[i]的值，但一结束该次循环，就不能再进行更改。 2. dp[i]不一定总指“前i个数”怎么怎么样，也可能“只是指”“第i个数”怎么怎么样（如第41题（368））。但是，虽然dp[i]不总是指"前i个数"的情况，但dp求解的前提却是：当我们求解dp[i]时，默认考虑的只有0..i的情况，对i+1..n的情况我们当前时刻不作分析考虑。

**40.（372:Medium）（经典题）Super Pow**
* 该题需要用到一个**数学性质**：`(a*b) % k = (a%k)(b%k)%k` => `a^1234567 % k = (a^1234560 % k) * (a^7 % k) % k = (a^123456 % k)^10 % k * (a^7 % k) % k`
* 上面的式子看起来有点复杂，用f(a, b) 表示 a^b % k，那么上面的式子可以简化为 `f(a,1234567) = f(a, 1234560) * f(a, 7) % k = f(f(a, 123456),10) * f(a,7)%k`。那么我们可以**递归的调用**f函数，直到f(a,b)可以返回一个可计算的常数为止。

**41.（368:Medium）（非常非常经典题）Largest Divisible Subset**
* 该题使用的是**DP动态规划思想**，需要**注意上边的总结感想中提到的DP注意事项：某个状态的dp值一旦确定不能更改**。且**该题中dp数组是count[]**，count[i]代表nums[i]在可能的largest subset中出现的位次。**为了说明该题的解决原理，我们以下例作为说明**（beat 71.2%）：

nums =&nbsp;[1, 2, 4, 6, 8]

count=&nbsp;&nbsp;1&nbsp;&nbsp;2&nbsp;&nbsp;3&nbsp;&nbsp;3&nbsp;&nbsp;4&nbsp;&nbsp;这里6其实是在1、2、6这个subset中，而8是在1、2、4、8这个subset中

pre&nbsp;&nbsp;=&nbsp;&nbsp;-1&nbsp;&nbsp;0&nbsp;&nbsp;1&nbsp;&nbsp;1&nbsp;&nbsp;2 &nbsp;&nbsp;这里pre数组其实是为了维护subset的一个次序，相当于将subset前后元素用一根线串起来

count[i]的值实际上是nums[i]对nums数组中“**所有**”小于nums[i]的值进行整除尝试得出的，并随着除数nums[j](j<i)的增大，从而更新count[i]的值，即若nums[i]%nums[j]=0，则count[i]=max(count[i],count[j]+1)（等号右边的count[i]是“**之前**”算出的nums[i]所在集合,count[j]+1是“**当前**”算出的nums[i]所在集合）

而**pre数组存在的意义实际上是为后面返回ArrayList数组提供了方便**。pre=-1，作为nums[i]是当前集合中第一个元素的标志。

此外，为了在一次遍历后直接取得count[]数组中最大的值，我们需要维护两个变量maxCount（largest divisible subset的大小）和对应的数字下标索引index（最大整除集合中最后一个数字的位置）。

* 为了按上面的思路进行求解，我们需要将nums数组进行升序排序，以便对所有的j<i，nums[j]<nums[i]。

**42.（223:Medium）（非常经典题）Rectangle Area**
* 该题直观上就知道答案应该是“**两矩形的面积和-重叠矩形面积**”。但第一个想法就是**根据两个矩形的相对位置进行分类讨论**，对不同情况的位置由两个对角坐标进行表示并进行面积的求解，当然该方法是**暴力求解**，虽然也能通过OJ，分类讨论的情况很多，非常易出错（具体分类情况请参看代码实现）。
* 高效的思路是**根据重叠矩形四边的位置关系确定其面积**。如下图，重叠矩形的四边位置坐标分别为：left = max(A, E)、right = Math.min(C, G)、top = min(D, H)、bottom = max(B, F)。从而重叠矩形的面积overlap = (right - left) * (top - bottom)。

![](https://leetcode.com/static/images/problemset/rectangle_area.png)