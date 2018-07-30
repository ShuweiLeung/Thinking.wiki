### 该页笔记始于"2018.7.30"，结于“2018.X.XX”，使用Java语言

***

**1.（784:Easy）Letter Case Permutation**
* 该题就是一个简单的DFS/Backtracking的简单应用

**2.（401:Easy）（非常经典题）Binary Watch**
* 该题相当于从hour数组和minute数组两个数组中随机的选取num个数组成一个时间表示。为了使用backtracking/DFS，这里将两个数组合并成一个数组进行处理，**为了区分hour和minute，将小时的数字在原来基础上全加上100，即8->108与分钟minute作区分**。
* 此外该题中要求，对于任何一个时间，都用最少的指示灯来表示，所以，如果用多个指示灯来表示小时"12"或者分钟"60"，则为多余的时间表示，因为时间中"12=0"，"60=0"，因此**对于hour>=12或minute>=60的时间枚举结果直接跳过**。
* 该题的**主要思路**是：任意取num个数，那么对于hour和minute的合并数组，对每一个时间值都有"取"或"不取"两种表示，据此展开递归搜索

**3.（526:Medium）（经典题）Beautiful Arrangement**
* 该题的**递归点在于：选取一个未使用过的且合适的数字放在当前的位置上**。该题一开始同时记录了未使用的数字和搜索路径，非常复杂且耗时。其实只需要用一个长度为N+1的数组来记录数字的使用情况即可，当数组元素的值为0时代表未使用，1代表已使用。当使用当前的数字传入下一层递归时，待递归函数返回将该数字恢复成"未使用状态"，再尝试之后的数字即可，表述较抽象，参考下面的局部代码。
```
if (used[i] == 0 && (i % pos == 0 || pos % i == 0)) { //未使用且要满足beautiful的条件
      used[i] = 1;  //将其标记为已使用，并传给下一层
      helper(N, pos + 1, used); //递归函数
      used[i] = 0;//等下一层遍历结束再将该数字恢复为"未使用"
}
```

**4.（46:Medium）（非常非常经典题）Permutations**
* 该题是一道非常非常非常经典的题目，之前在做Array类的与Permutations相关的题目时，参考答案是从后往前找第一个值减小的数字的方法，但这次做该题时，采用的是**更一般化的思路**。类似于第3题（526），我们对输入的Permutations的每一个数字都尝试放在当前位置上，参考代码如下：
```
public List<List<Integer>> permute(int[] nums) {
	List<List<Integer>> list = new ArrayList<>();
	// Arrays.sort(nums); // not necessary ，因为不存在重复数字
	backtrack(list, new ArrayList<>(), nums);
	return list;
}

private void backtrack(List<List<Integer>> list, List<Integer> tempList, int [] nums){
	if(tempList.size() == nums.length){
	     list.add(new ArrayList<>(tempList));
	} else{
	     for(int i = 0; i < nums.length; i++){  //遍历每一个数字，都尝试将其放在当前位置
	         if(tempList.contains(nums[i])) continue; // element already exists, skip
	         tempList.add(nums[i]); //将该数字放在当前位置
	         backtrack(list, tempList, nums);
	         tempList.remove(tempList.size() - 1); //再将该数字恢复
	     }
        }
} 
```
* **参考链接**：[general approach to backtracking questions in Java (Subsets, Permutations, Combination Sum, Palindrome Partioning)](https://leetcode.com/problems/permutations/discuss/18239/A-general-approach-to-backtracking-questions-in-Java-(Subsets-Permutations-Combination-Sum-Palindrome-Partioning))

`下次复习一定要看上面的参考链接！！！`

**5.（47:Medium）（非常非常经典题）Permutations II**
* 该题是第4题（46）的变种，对于输入的序列，可能存在重复的元素。在上题的基础上，我们首先要将输入的数组**排序**，保证相同元素的位置相邻，这样便于之后的处理。此外，还需要设立一个**used数组**，used[i]代表输入数组nums[i]是否有使用过。之后，相同的思路，我们遍历每一个数字，都尝试将其放在当前位置。但区别是，因为重复元素的存在，为了避免相同结果的出现，需要作出如下定义：**对于多个出现的相同数字，如"22"，必须第一个2被使用过后，才能使用第二个2，从而避免重复。类似于排列组合中，将相同值的元素看成一组，然后一组内再内部排序**。而排序后使相同元素集中在一起，就是方便此处的处理。**具体的代码参考如下**：
```
        public List<List<Integer>> permuteUnique(int[] nums) {
	   List<List<Integer>> list = new ArrayList<>();
	   Arrays.sort(nums); //因为存在重复数字，所以要将相同的数字全部排列在一起
	   boolean[] used = new boolean[nums.length];
	   backtrack(list, new ArrayList<>(), nums, used);
	   return list;
	}

	private void backtrack(List<List<Integer>> list, List<Integer> tempList, int [] nums, boolean[] used){
	   if(tempList.size() == nums.length){
	      list.add(new ArrayList<>(tempList));
	   } else{
	      for(int i = 0; i <  nums.length; i++){  //遍历每一个数字，都尝试将其放在当前位置
	    	  	//对于多个出现的相同数字，如"22"，必须第一个2被使用过后，才能使用第二个2，从而避免重复。类似于排列组合中，将相同值的元素看成一组，然后一组内再内部排序
	    	  	 if(used[i] == true || i>0 && used[i] == false && used[i-1] == false && nums[i] == nums[i-1])		
	    	  		 continue;
	         used[i] = true;
	         tempList.add(nums[i]); //将该数字放在当前位置
	         backtrack(list, tempList, nums, used);
	         //恢复该数字
	         used[i] = false; 
	         tempList.remove(tempList.size() - 1);
	      }
	   }
	} 
```