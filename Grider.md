# Most likely interview questions
### 1 Anagram (one in ten)
### 2 Convert a string to alphanumeric lowercase with no spaces and punctuation - use regex
### 16 Recursion fibonacci - how to speed up this very slow algorithm (exponential complexity) - use memoization
### 21 Linked list: Make suggestions about using insertAt(), removeAt(), getAt() instead of x-first x-last.
1. Reuse functions
2. Edge cases: empty list, index = 0, index out of bounds.
3.
### 25 Tree traversal (BFS) 108 - common interview question - how to print out the org chart
* Note: neat trick - push multiple elements into array with spread operator
```
array.push(...node.children)
```
```
class Tree {
  constructor() {
    this.root = null;
  }
  traverseBF(fn) {
    const array = [this.root];
    while (array.length) {
      const node = array.shift();
      array.push(...node.children);
      fn(node);
    }
  }
}
```
### 27 Binary Search Tree (less common question)
* How do you initialize the root node on a BST
1. Constructor produces a new node with a given value - that is the root node
2. The tree is built by inserting data into the node
3. Recursion is used to insert and search for values in the tree

* Error prone 
1. Check to determine what is the return value - node or boolean
2. Check to determine the node exists before passing it a value
3. Return null if the search yields a negative result
4. Call recursive function with a return: if the final output is a return value
5. Always check that node exist on left or right hand side before running a recursive call on it

* How to validate BST (this one must memorize)
```
function validate(node, min = null, max = null) {
  if (max != null && node.data > max) {
    return false;
  }
  if (min != null && node.data < min) {
    return false;
  }
  // validate left and right
  if (node.left && !validate(node.left, min, node.data)) return false;
  // validate right
  if (node.right && !validate(node.right, node.data, max)) return false;
  return true;
}
```
### Eventing Library
* Usage of javascript object to store events
* Delete an item from the javascript object 
```
   delete this.events[eventName];
```
* Always check that array exists before using it

# 1 Getting started 

### What do they want?
* My background: Side projects, Social contacts, Work experience.
* Culture fit: personality check 
* Can I code? - Engineering skills (MOST IMPORTANT QUALITY)
* Easy to do...How?
1. Take home project
2. Pair programming on computer
3. White boarding - Easiest skill to get better at (non stop practise)

### Common questions
1. fizzbuzz
2. fibonacci (recursion) - memorized solution.
Note: Complicated solutions are memorized - not realistic to work this out on the fly.
Github repo: https://github.com/StephenGrider/AlgoCasts.git
Note: jest reversestring/test.js --watch

# 3 String Reversal: Lessons
1. Solution: arr.split('') arr.join('') arr.reverse
2. Solution: don't use for(let i= 0; i<str.length; i++) instead use the following:
```
for(let i of str){
}
``` 
3. How does the array helper function reduce work?
```
function reverse(str) {
  return str.split("").reduce((result, character) => {
    return character + result;
  }, "");
}
```
Note: Array helper methods - reducer is the hardest one
```
https://medium.com/@voonminghann/array-helper-methods-in-es6-412dbc3f845b
```

# 4 Palindrome
* Use of the array helper function Split.Reverse.Join
* Use of the array helper function Every
* Remember that there is a "return" in the inner loop
```
function palindrome(str) {
  return str.split("").every((char, i) => {
    return char === str[str.length - i - 1];
  });
}
```
* Every array element must pass the test 

# 6 MaxChars
* To find the most number of characters in a word 
* Use Object as a hashtable
* USE FOR IN TO ITERATE THE OBJECT
* Use FOR IN loop to iterate to identify the max value
```
  for (char in hm) {
    if (hm[char] > maxCount) {
      maxChar = char;
      maxCount = hm[char];
    }
  }
```
# 12 Recursion
1. Identify the base case: when the return is going to happen.
2. Identify the recursive call (with modified input argument)

# 16. Example fibonacci
* This functions looks very slow... how do we speed it up? - INTERVIEW GUARANTEE
* Use memoization
```
fibonacci = (n)=>{
//base case
if(n<2) {
  return n;
} else {
  return (fibonacci(n-1)+fibonacci(n-2));
}
```
* Memoize to reduce execution time
```
function memoize(fn) {
  let cache = {};
  debugger;
  return function(...args) {
    if (cache[args]) {
      return cache[args];
    }
    const result = fn.apply(this, args);
    cache[args] = result;
    return result;
  };
}
function slowFib(n) {
  if (n < 2) {
    return n;
  } else return fib(n - 1) + fib(n - 2);
}
const fib = memoize(slowFib);
```
# 21 Linked Lists
* Or condition to handle edge case
```
    const prev = this.getAt(index - 1) || this.getLast();
```

4. ![](https://miro.medium.com/max/1200/1*LNBBacuaBFOVZXUV6VgEEg.png)
5. 