将两个升序链表合并为一个新的 升序 链表并返回。新链表是通过拼接给定的两个链表的所有节点组成的。 

示例 1：
![image](https://user-images.githubusercontent.com/82630782/157894735-459339d1-4ce3-490b-860f-8ebfa72cb2f8.png)

输入：l1 = [1,2,4], l2 = [1,3,4]
输出：[1,1,2,3,4,4]
示例 2：

输入：l1 = [], l2 = []
输出：[]
示例 3：

输入：l1 = [], l2 = [0]
输出：[0]

来源：力扣（LeetCode）
链接：https://leetcode-cn.com/problems/merge-two-sorted-lists
著作权归领扣网络所有。商业转载请联系官方授权，非商业转载请注明出处。

class Solution {
    public ListNode mergeTwoLists(ListNode list1, ListNode list2) {
        ListNode newList = new ListNode(0);
        ListNode newList1 = newList;
        while(list1 != null && list2 != null){
            if(list1.val < list2.val){
                newList1.next = list1;
                newList1 = newList1.next;
                list1 = list1.next;
            }else{
                newList1.next = list2;
                newList1 = newList1.next;
                list2 = list2.next;
            }
        }
        if(list1 == null){
            newList1.next = list2;
        }else{
            newList1.next = list1;
        }

        return newList.next;
    }
}