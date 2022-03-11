给你一个链表，两两交换其中相邻的节点，并返回交换后链表的头节点。你必须在不修改节点内部的值的情况下完成本题（即，只能进行节点交换）。

 

示例 1：

![image](https://user-images.githubusercontent.com/82630782/157602849-620592f4-db53-4730-bebc-deb5969ee5d6.png)
class Solution {
    public ListNode swapPairs(ListNode head) {
        if(head == null || head.next == null){
            return head;
        }
        ListNode next = head.next;//第二节点
        head.next = next.next;//指向第三个节点
        next.next = head;//第二个指向第一1个

        head.next = swapPairs(head.next);//用 head 表示原始链表的头节点，新的链表的第二个节点，用 newHead 表示新的链表的头节点，原始链表的第二个节点，则原始链表中的其余节点的头节点是 Head.next。令 head.next = swapPairs(Head.next)，表示将其余节点进行两两交换，交换后的新的头节点为 head 的下一个节点。然后令 newHead.next = head，即完成了所有节点的交换。最后返回新的链表的头节点 newHead。

        return next;

    }
}
j-=5那行就是没讲清楚,那是为了比较前面的数字,因为最后一组的时候可能一次排序交换解决不了,还要回去继续交换,相当于回溯了
JavaSE --> MySQL--> JDBC --> JavaWeb --> Spring5 --> SpringMVC --> MyBatis --> Maven --> Ssm框架整合案例 --> Git/GitHub --> Redis6 --> MySQL高级优化 --> MyBatisPlus --> Spring注解驱动开发 -->  ZooKeeper --> Dubbo --> 消息中间件ActiveMQ --> RabbitMQ -->RocketMQ-->SpringBoot2 -->  SpringCloud --> 尚筹网项目 --> 在线教育项目 --> 谷粒商城项目 --> 尚医通项目 --> 尚融宝项目--> 高频面试题第一季 --> 大厂面试题第二季 --> 大厂面试题第三季  作者：尚硅谷 https://www.bilibili.com/read/cv5216534 出处：bilibili