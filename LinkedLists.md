[Reference for Linked List Problems](https://hackernoon.com/top-20-linked-list-coding-problems-from-programming-job-interviews-756d4a2bf652)

1. How do you find the middle element of a singly linked list in one pass? (solution)tail of the list, the 
```
1. Use two pointers, slow and fast.
2. Slow pointer increments one step
3. Fast pointer increments two steps
4. When fast pointer hits the slow pointer is at the mid of the list

Time complexity = O(n)
```
2. How do you check if a given linked list contains a cycle? How do you find the starting node of the cycle? (solution)
```
Assumption: All nodes are unique.
1. Use two pointers, slow and fast.
2. Slow pointer increments one step
3. Fast pointer increments two steps
4. If fast reaches the tail, it is not a circular list.
5. If fast = tail then link is circular

Time complexity = O(n)
```
3. How do you reverse a linked list? (solution) 
4. How do you reverse a singly linked list without recursion? (solution)
```
1. Traverse the list. 
2. Point each node to the previous node, from head to tail.

Time complexity = O(n)
```
5. How are duplicate nodes removed in an unsorted linked list? (solution)
```
1. Use hashmap to record the nodes on the linked list
2. If the node is found, then delete that node
Time complexity = O(n)
```
6. How do you find the length of a singly linked list? (solution)
```
1. Traverse the list till the end. Increment the counter with each iteration.
```
7. How do you find the third node from the end in a singly linked list? (solution)
```
1. Use two pointers: fast and slow.
2. The slow pointer starts when the fast pointer is at the third node
3. When fast pointer is at the tail of the list, the slow pointer is at the third node from the end
```
8. How do you find the sum of two linked lists using Stack? (solution)
```

```
9. How do you reverse a linked list in place? (solution)
```
```
10. How to add an element at the middle of the linked list? (solution)
```
```
11. How do you sort a linked list in Java? (solution)
```
```
12. What is the difference between array and linked list? (answer)
```
```
13. How to remove Nth Node from the end of a linked list? (solution)
```
```
14. How to merge two sorted linked list? (solution)How to convert a sorted list to a binary search tree? (solution)
```
```
15. Given a linked list and a value x, partition it such that all nodes less than x come before nodes greater than or equal to x. (solution)
```
```
16. How to remove duplicates from a sorted linked list? (solution)
```
```
17 How to find the node at which the intersection of two singly linked lists begins. (solution)
```
```
18 How to check if a given linked list is a palindrome? (solution)
```
```
19. How to remove all elements from a linked list of integers which matches with given value? (solution)
```
```
