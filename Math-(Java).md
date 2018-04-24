### 该页笔记始于"2018.4.22"，结于“2018.x.x”，使用Java语言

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