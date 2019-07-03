### 该页笔记始于"2018.10.27"，结于“2018.xx.xx”，使用Java语言

***

**1.（282:Hard）（非常非常经典题）Expression Add Operators**
* This problem has a lot of edge cases to be considered:
1. overflow: we use a long type once it is larger than Integer.MAX_VALUE or minimum, we get over it.
2. 0 sequence: because we can't have numbers with multiple digits started with zero, we have to deal with it too.
3. a little trick is that we should save the value that is to be multiplied in the next recursion.
* 需要明确的几点，只能在字符串中间插入操作符。我们在每次递归时，都将该层递归添加的值传入到下一层，这样为了避免在某一层以为添加2，但实际要添加2*3，此时需要在之前的基础上减去2，而且要再添加2*3。
* 该题思路请参看代码实现，有备注很清楚

**2.（315:Hard）（非常非常经典题）Count of Smaller Numbers After Self**
* **可以使用用二分搜索法，思路是将给定数组从最后一个开始，用二分法插入到一个新的数组，这样新数组就是有序的，那么此时该数字在新数组中的坐标就是原数组中其右边所有较小数字的个数**。
```
    public List<Integer> countSmaller(int[] nums) {
        Integer[] ans = new Integer[nums.length];
        List<Integer> sorted = new ArrayList<Integer>();
        for (int i = nums.length - 1; i >= 0; i--) {
            int index = findIndex(sorted, nums[i]);
            ans[i] = index;
            sorted.add(index, nums[i]);
        }
        return Arrays.asList(ans);
    }
    private int findIndex(List<Integer> sorted, int target) {
        if (sorted.size() == 0) return 0;
        int start = 0;
        int end = sorted.size() - 1;
        if (sorted.get(end) < target) return end + 1;
        if (sorted.get(start) >= target) return 0;
        while (start + 1 < end) {
            int mid = start + (end - start) / 2;
            if (sorted.get(mid) < target) {
                start = mid + 1;
            } else {
                end = mid;
            }
        }
        if (sorted.get(start) >= target) return start;
        return end;
    }
```

**3.（241:Hard）（非常非常经典题）Different Ways to Add Parentheses**
* 其实是用recursive的方法，以操作符作为分界点，将字符串分为两部分，最后将两部分返回的所有可能结果进行合并计算，参考代码如下：
```
public List<Integer> diffWaysToCompute(String input) {
    List<Integer> ret = new LinkedList<Integer>();
    for (int i=0; i<input.length(); i++) {
        if (input.charAt(i) == '-' ||
            input.charAt(i) == '*' ||
            input.charAt(i) == '+' ) {
            String part1 = input.substring(0, i);
            String part2 = input.substring(i+1);
            List<Integer> part1Ret = diffWaysToCompute(part1);
            List<Integer> part2Ret = diffWaysToCompute(part2);
            for (Integer p1 :   part1Ret) {
                for (Integer p2 :   part2Ret) {
                    int c = 0;
                    switch (input.charAt(i)) {
                        case '+': c = p1+p2;
                            break;
                        case '-': c = p1-p2;
                            break;
                        case '*': c = p1*p2;
                            break;
                    }
                    ret.add(c);
                }
            }
        }
    }
    if (ret.size() == 0) { //说明传入的字符串没有操作符，只是单纯的数字
        ret.add(Integer.valueOf(input));
    }
    return ret;
}
```