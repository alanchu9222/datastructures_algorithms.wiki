* [LC3 - lengthOfLongestSubstring](https://github.com/alanchu9222/datastructures_algorithms/wiki/LC3)


# MUST PRACTISE MORE : to refresh memory
* LC198 - house robber problem
* LC53 - maximum subarray

# Perform Checks to verify a helper function 
* Note debug code.. console.log
```
    console.log("start " + start + " mid " + mid + " end " + end);
```
# The goal especially with arrays and strings
* WE WANT TO ACHIEVE LINEAR TIME COMPLEXITY
* The time complexity is O(n) - where the program runs through the input set one time
* The space complexity is O(n) - where an array/object stores one set of the inputs
* The method often employs the use of a hash map and a pair of pointers (i and J)
* The value of the hash map. It allows operations to be done with time complexity O(1)
### Strategy Names
* Ratcheting = to shift two pointers, one increment, the other decrement
* Determine the criteria for ratcheting based on the problem.
* Example in the water container problem, wince we want the largest possible container, we will choose to keep the larger number every time we ratchet

### Hard to visualize
* LC55 canJump

### Quick start
* Refer to leetcode problems here [leet_problemset](https://leetcode.com/problemset/all/)
* Git clone repository: datastructures_algorithms
* Write solution in datastructures_algorithms/testcode
* Run the code from VSCode using the Terminal: node my-testcode.js
* Transfer solution to the test case e.g. LC2_addTwoNumbers
* To run all test cases: Go to datastructures_algorithms/exercise: jest
* To run One test case: Go to datastructures_algorithms/exercise: jest LC2_addTwoNumbers

### Frequent Coding Errors
### LeetCode 1 - Array Type Problem
* Testing for a Key Value Pair in a hashmap: consider for value===0
* The following out misses the case when visited[j] = 0 i.e. the key value pair has a vaue of zero
```
    if (visited[j]) {
      console.log(
        " Seeking for target " + target + " Found!" + i + ":" + visited[j]
      );
      return [i, visited[j]];
    } 
```
* Explicitly state the condition for value=0 to avoid this problem
```
    if (visited[j] || visited[j] === 0) {
      console.log(
        " Seeking for target " + target + " Found!" + i + ":" + visited[j]
      );
      return [i, visited[j]];
    }
```
* **OR use the keyword "undefined"**
```
    if (visited[j] !== undefined) {
      console.log(
        " Seeking for target " + target + " Found!" + i + ":" + visited[j]
      );
      return [i, visited[j]];
    }
```

* Check the value first then load the hash map (consider the sequence)
```
1. Check that the hashmap contains the result
2. Then load the value into the hash map
```

### Comparing arrays - LC15
* In javascript not possible to compare **ARRAYS** directly - Use JSON.stringify to accomplish this.
```
        if (JSON.stringify(thisResult) !== JSON.stringify(lastResult)) {
          resultSet.push(thisResult);
          lastResult = thisResult;
        }
```
* Note: Not possible to compare directly
```
        if (thisResult !== lastResult) {
          resultSet.push(thisResult);
          lastResult = thisResult;
        }

```
## Read Question Carefully!
```
Given an array of integers, return indices of the two numbers such that they add up to a specific target.
```
* Note: return the indices, not the numbers
## Test for Initial condition
* Example LC2: sub[s[i]]=== "FALSE" is treated the same as (sub[s[i]]===0)
* Must be explicit if (sub[s[i]] === 0) is to be treated as "TRUE"   
```
    if (sub[s[i]] || sub[s[i]] === 0) {
      subStart = sub[s[i]] + 1;
    } 
```
* Example: LC5: startcondition:   let maxLength = 1; It is not obvious an error will arise until you consider a single character string
```
function longestPalindrome(s) {
  let startIndex = 0;
  let maxLength = 1;
  // Input any part of a string, identify longest palindrome
  getLongestPalindrome = (left, right) => {
    while (left >= 0 && right <= s.length && s[left] === s[right]) {
      const currentLength = right - left + 1;

      if (currentLength > maxLength) {
        startIndex = left;
        maxLength = currentLength;
      }
      left -= 1;
      right += 1;
    }
  };

  for (let i = 0; i < s.length; i++) {
    getLongestPalindrome(i, i + 1);
    getLongestPalindrome(i - 1, i + 1);
  }

  return s.slice(startIndex, startIndex + maxLength);
}

```

