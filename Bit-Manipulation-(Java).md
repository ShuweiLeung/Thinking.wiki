### 该页笔记始于"2018.7.31"，结于“2018.xx.xx”，使用Java语言

***

**1.（461:Easy）Hamming Distance**
* 汉明距离是一个概念，它表示两个（相同长度）字对应位不同的数量。对两个字符串进行异或运算，并统计结果为1的个数，那么这个数就是汉明距离。
* **Integer.bitCount()函数**返回指定 int 值的二进制补码表示形式的 1 位的数量。因为x^y是正数，正数的补码即是其原码，故可以用该函数求解。
* **更普遍的方法**如下，通过"与运算"和"位移"进行bit 1的统计：
```
public int hammingDistance(int x, int y) {
	int res = x ^ y;
	int count = 0;
	for (int i = 0; i < 32; i++) {
		if ((res & 1) != 0) //与1求逻辑与判断个位数是否为1
			count++;
		res >>= 1; //将res数字右移一位
	}
	return count;
}
```

**2.（476:Easy）Number Complement**
* 