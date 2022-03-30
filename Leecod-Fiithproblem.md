编写一个函数来查找字符串数组中的最长公共前缀。

如果不存在公共前缀，返回空字符串 ""。

 

示例 1：

输入：strs = ["flower","flow","flight"]
输出："fl"
示例 2：

输入：strs = ["dog","racecar","car"]
输出：""
解释：输入不存在公共前缀。

来源：力扣（LeetCode）
链接：https://leetcode-cn.com/problems/longest-common-prefix
著作权归领扣网络所有。商业转载请联系官方授权，非商业转载请注明出处。

class Solution {
    public String longestCommonPrefix(String[] strs) {
        String temp=strs[0];
        for(int i=1;i<strs.length;i++){
            temp=sel(temp,strs[i]);            
        }
        return temp;
    }

    public String sel(String s1,String s2){        
        int i;
        for(i=0;i<Math.min(s1.length(),s2.length());i++){
            if(s1.charAt(i)!=s2.charAt(i))break;            
        }
        return s1.substring(0,i);
    }
}