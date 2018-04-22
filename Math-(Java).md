### 该页笔记始于"2018.4.22"，结于“2018.x.x”，使用Java语言

***
**1.（9:Easy）Palindrome Number**
* 很简单，考察回文序列的定义，可以把int转成String，然后将其倒置reverse后，比较其与原数是否相等，相等返回true，否则返回false。

**2.（728:Easy）Self Dividing Numbers**
* 只需要让区间内的数字分别除以它的各个digits即可，注意若某一位为0则直接跳过该数。