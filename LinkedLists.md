### Always check the test harness before writing the code
* Is the data structure : node: {val,next} ???
```
function mergeTwoLists(l1, l2) {
  console.log("---------------------TEST-----------------");
  while (l2) {
    console.log(l2.val);
    l2 = l2.next;
  }
}
``` 
### Consider starting with dummy head
```
  const dummyHead = { next: null};
```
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
* Leetcode #2:  Assumptions: 
```
1.There are two numbers 
2. both stored in reverse order
3. each digit is a node in the list
```
* Solution
```
1. Create a node as head for the new list
2. Traverse both lists together: sum the values for both nodes if values exist.
3. Carry forward any number more than 10
4. Load result to a node of the new list 
5. Create a new node for each step of the iteration for the new list
```
9. How do you reverse a linked list in place? (solution)
```
1. Traverse the list from head to tail
2. Set the next node to the previous node
```
10. How to add an element at the middle of the linked list? (solution)
```
1. Create a node
2. Set the next node of the new node to the next node on the list
3. Point the middle node to the new node
```
11. How do you sort a linked list in Java? (solution)
```
Merge Sort 
```
12. What is the difference between array and linked list? (answer)
```
Array (linked list)
1. Fixed size (Can grow)
2. Continuous memory (Flexible Memory)
3. Array less space (More space)
4. Performance to search an item O(1) vs O(n)
5. Multi-dimension (One dimension) 
```
13. How to remove Nth Node from the end of a linked list? (solution)
```
```
14. How to merge two sorted linked list? (solution)
```
Skipped: recursion and linked list - out of scope
```
15. How to convert a sorted list to a binary search tree? (solution)
```
Skipped: recursion and binary tree - out of scope
```
16. Given a linked list and a value x, partition it such that all nodes less than x come before nodes greater than or e8ual to x. (solution)
```
1. Create two heads: headLeft and headRight
2. Traverse the list: if less than x then link to headLeft, else link to headRIght
3. Link the tail of headLeft to the headRight
```
17. How to remove duplicates from a sorted linked list? (solution)
```
1. Traverse the list.
2. If the next node is the same as the current node, then remove that node (next for current = next for the next node)
```
18 How to find the node at which the intersection of two singly linked lists begins. (solution)
```
* Assumptions: per leetcode: both lists are sorted
1. Brute force: For each node in list A, traverse list B until found. O(m x n). Space complexity = O(1)
2. Hash Table: Traverse list A: set up hash table, Traverse list B until found. O(m x n). Space complexity = O(m or n)
3. Two Pointers: Set up two pointers. Pointer1 traverse list A then list B. Pointer2 traverse list B then list A. The pointers will both land on the same node. That will be the intersection. Time O(m + n) Space O(1)
```
19 How to check if a given linked list is a palindrome? (solution)
```
1. Traverse the list
2. Push every entry into an array
3. When the next is the same as the last added to the array, pop the array
4. If a mismatch is found after the first match, the list is not a palindrome
```
20. How to remove all elements from a linked list of integers which matches with given value? (solution)
```
1. Traverse the list, if the value is found  remove the item
```
Leetcode:
* LC19:
* LC21: VERY HARD!!!
```
1. Create a dummyHead
2. Point to the head of list A or list B: whichever one is smaller
3. Advance to the selected node (assume node A)
4. The next node is the next of the selected node (A) or the other node (B) 
5. If next of node A is null, then next is node B 
6. If node B is null, then end 
```
* LC141: HARD!!!
```
1. Two pointers: fast and slow
2. If fast.val === slow.val: TRUE!
3. Else false
```
* LC206: