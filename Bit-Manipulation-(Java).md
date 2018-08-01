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
* 5的二进制是101，我们的构造的掩码为mask=111，两者异或则为010，即是所要的结果。所以首先求出输入数字的二进制位数长度，进而用掩码与其进行异或操作，具体代码如下：
```
public int findComplement(int num) {
	int mask = 1, temp = num;
	while(temp > 0) {
		mask = mask << 1;
		temp = temp >> 1;
	}
	//假如此时mask为10000，减1后变为1111
	return num^(mask - 1);
}
```

**3.（693:Easy）Binary Number with Alternating Bits**
* **用1与输入的数字n进行逻辑与运算，所得的结果可以判断当前数字n的最低位是1还是0**，同时用pre记录上一位的情况，每次逻辑与后进行比较，并将n右移一位。