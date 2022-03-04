给你一个整数数组 nums ，请你找出一个具有最大和的连续子数组（子数组最少包含一个元素），返回其最大和。

子数组 是数组中的一个连续部分。
示例 1：

输入：nums = [-2,1,-3,4,-1,2,1,-5,4]
输出：6
解释：连续子数组 [4,-1,2,1] 的和最大，为 6 。

解: class Solution {
    public int maxSubArray(int[] nums) {
        if(nums.length == 0){
            return 0;
        }

        int[] max = new int[nums.length];//先定义一个数组与输入数组长度一样，用来保存每次循环后的最大值
        int res = nums[0];

        for(int i = 1 ;i<nums.length;i++){//由于0下标值已经赋予了res，所以循环从1开始，也是为了max[i-1]更方便；
            max[i] = Math.max(max[i-1]+nums[i],nums[i]);//赋予max最大值，如果之前最大值加上当前数组值小于当前值，那就将最大值换为当前数组值，其实就是将负数剔除
            res = res>max[i] ? res : max[i];
        }
        return res;
    }
}