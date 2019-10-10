* [Dynamic Programming Reference](https://www.freecodecamp.org/news/follow-these-steps-to-solve-any-dynamic-programming-interview-problem-cc98e508cd0e/)
# How to Recognize DP Problem
1. There is always a subproblem - that can be used to solve the main problem

### LC55 - Jump Game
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
### LC62
```
```
### LC70
```
```
### LC198
```
```
### LC300
```
```
### LC322
```
```

