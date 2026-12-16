# Week 01：JVM 内存模型与垃圾回收

## 学习内容

- JVM 运行时内存结构：程序计数器、虚拟机栈、本地方法栈、堆、方法区 / 元空间
- 对象分配过程：TLAB、Eden、Survivor
- 垃圾回收算法与 G1、ZGC 等收集器
- 类加载过程与双亲委派模型
- LeetCode 链表和数组练习

## 本周产出

- [详细笔记](notes/week1_notes.md)
- [周总结](summary/summary.md)
- [算法练习代码](code/)

## 算法练习

| 文件 | 题目 | 核心思路 |
| --- | --- | --- |
| `twosum1.java` | 两数之和 | 哈希表 |
| `hasCycle1.java` | 环形链表 | 快慢指针 |
| `ReverseLinkedList.java` | 反转链表 | 迭代与递归 |
| `MergeTwoLists1.java` | 合并两个有序链表 | 双指针与虚拟头节点 |
| `RemoveNthFromEnd.java` | 删除链表的倒数第 N 个节点 | 快慢指针 |

## 复盘

- 能画出 JVM 内存结构并说明对象分配过程
- 理解常见 GC 算法和收集器的适用场景
- 通过自定义 ClassLoader 练习双亲委派机制
- 继续加强链表指针操作与边界条件处理
