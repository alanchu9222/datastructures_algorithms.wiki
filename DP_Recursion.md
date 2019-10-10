### Review Dynamic Programming with LeetCode
* [Dynamic Programming](https://github.com/alanchu9222/datastructures_algorithms/wiki/DynamicProgramming)

# Strategy for Recursion
1. What is the base condition
2. What is the exit condition
3. What is the next step. 
4. If next step is ok. All future steps would be ok. Test the assumption.

# Fibonacci
```
/*
Return the fibonacci number for index position x 
*/

fib = x => {
  //  console.log("x = " + x);
  // Base condition
  if (x === 0) {
    return 0;
  }
  if (x === 1) {
    return 1;
  }

  return fib(x - 1) + fib(x - 2);
};
console.log(fib(0));
console.log(fib(1));
console.log(fib(2));
console.log(fib(3));
console.log(fib(4));
console.log(fib(5));
console.log(fib(6));
```
# Recursion
* LC102 - always remember to check the following
1. Exit condition
2. Left Node Recursion
3. Right Node Recursion
```
function levelOrder(root) {
  let result = [];

  getResult = (node, depth) => {
    if (!node) {
      return;
    }
    if (!result[depth]) {
      result[depth] = [];
    }
    result[depth].push(node.val);
    getResult(node.left, depth + 1);
    getResult(node.right, depth + 1);
  };

  getResult(root, 0);
  return result;
}
module.exports = levelOrder;

```
