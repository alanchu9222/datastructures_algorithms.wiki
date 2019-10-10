* [Dynamic Programming Reference](https://www.freecodecamp.org/news/follow-these-steps-to-solve-any-dynamic-programming-interview-problem-cc98e508cd0e/)
# How to Recognize DP Problem
1. There is always a subproblem - that can be used to solve the main problem

### LC55 - Jump Game
* What is the problem scaling with? number of elements in the array.
* Determine if it is possible to jump from left to right (any number of steps)
* [2,3,1,1,4] - TRUE - 3 steps from  index 0
* [3,2,1,0,4] - FALSE - not possible from  index 0
* Brute force: Iterate the Array, for each element check if we can reach n=last index: O(n^2)
* -------------------------------------------------------------------------------------------------
* Sub problem for DP solution
* Prove that it works for i=1, by induction extend to i=n
```
1. Create a DP array of size n: init values = false
2. Two pointers: i and j
3. iterate i to j: where i=0 and j = 1..n
Sub-problem: if i===true and possible to get to j then set to true

Time: O(n^2) 
Space: O(n)
```
* Note: Insert debug statements inside the loops to show all variables
* Segment the results with a "-------------------------------" for each nested loop
### LC62 - Unique Paths
* What is the problem scaling with? size of the grid.
* Find the number of unique paths for the robot to get to the end of the m x n grid
* Sub-problem: Analyse case 3x3 - use a dpArray to represent number of ways to 
* get to a cell on the grid
```
0 1 1 1  1
1 2 3 4  5
1 3 6 10 15
``` 
```
1. Create dpArray of size m x n: filled with 0
2. Iterate through the array and return the number of paths at position dpArray(m,n)

Time: O(mxn) 
Space: O(mxn)
```
* Note: creation of 2D array is shaky - need to remember - its an array within an array
```
  let dpArray = new Array(m);
  /// Set up initial values for col 1
  for (let i = 0; i < m; i++) {
    dpArray[i] = new Array(n);
    dpArray[i][0] = 1;
  }

```
### LC70
* What is the problem scaling with? number of steps.
1. It seems like DP problem when it appears that the problem is scalable
2. I.e. What happens with three steps can be used to deduce what happens with 100 steps.
3. That should trigger an analysis of the first five steps
4. The first five steps show that it is a fibonacci sequence
5. A dynamic array is used to store numbers in the sequence, where the last two numbers are used to work out the next 
   number in the sequence.
```
```
### LC198 - Maximum Loot
* What is the problem scaling with? number of houses.
* What is the maximum loot for a given street if it is not possible to rob two adjacent houses
* Analysis
```
Robbing houses from left to right
[1,2,3,1]  - 1
[1,2,3,1]  - Max(1,2)
[1,2,3,1]  - Max(1+3,2)
[1,2,3,1]  - Max(1+?,2) ? is the maximum loot from step 3 above
```
* Solution
```
A one dimensional dp-array is set up, each element records the maximum loot possible at that house
max-loot = Maximum value (h[n]+h[n-2], h[n-1])
```
### LC300 - Length of the longest increasing subsequence
* What is the problem scaling with? numbers in the list.
* [10,9,2,5,3,7,101,18]
* [Analysis Video](https://www.youtube.com/watch?v=fV-TF4OvZpk&yt=281)
* Analysis
```
Create a DP array: each element represents the longest sub-sequence from that position
[10,9,2,5,3,7,101,18]   [1,1,1,1,1,1,1]   i = 0  The prev value not considered since descending
[10,9,2,5,3,7,101,18]   [1,1,1,1,1,1,1]   i = 1  The prev value not considered since descending
[10,9,2,5,3,7,101,18]   [1,1,1,1,1,1,1]   i = 2  The prev value not considered since descending
[10,9,2,5,3,7,101,18]   [1,1,1,2,1,1,1]   i = 3  The value = Max(num[i]+num[i+1], num[i]) since ascending
```
* Solution
```
1. create a dp array size = input array: initialised with all elements value = 1
2. iterate through the array and update the number if ascending sequence
3. return the biggest number in the array

Time = O(n^2)
Space = O(n)

```

### LC322 - Coin Change
* What is the problem scaling with? total amount (pay extra attention especially when theres two inputs)
* NOTE: NOT NUMBER OF COINS!!!
* Calculate the smallest number of coins for a given amount
* Example: [1, 2, 5] amount = 11
* Question: What is the problem scaling with? Target Amount or number of coins?
* Analysis
```
Create a dp-array for minimum coins.   Scale the problem based on the amount.
[1, 2, 5]     [ 0, 0, 0, 0, 0, 0, 0, 0 ]  ZERO
[1, 2, 5]     [ 0, 1, 0, 0, 0, 0, 0, 0 ]   1 <= add one coin to any previous cases
[1, 2, 5]     [ 0, 1, 1, 0, 0, 0, 0, 0 ]   2 <= add one coin to any previous cases OR use one coin instead       
[1, 2, 5]     [ 0, 1, 1, 2, 0, 0, 0, 0 ]   3 <= add one coin to any previous cases OR use one coin instead
[1, 2, 5]     [ 0, 1, 1, 2, 0, 0, 0, 0 ]   4 <= add one coin to any previous cases OR use one coin instead
```
* Note: consider range of amounts before not just the last one, since the coins have different sizes
* I.e. if only using one dollar coin then only consider one previous
* I.e. Since there is 2 dollar coin have to consider two previous and so on.

