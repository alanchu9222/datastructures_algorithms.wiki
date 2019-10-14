### 30 Questions - Jonas

* Question 9: Function declaration and function expression what is the difference 
```
1. Function declaration. Function declarations are loaded before code execution. Function expression are evaluated only when that line of code is executed.
2. Function expression has no function name. Function expression is assigned to a variable. 
3. Function declaration begins with the "function" statement
4. Function declarations hoisted to the top of the code
5. Function declaration NOT hoisted to the top of the code
```
* [Function expression vs declaration](https://medium.com/@mandeep1012/function-declarations-vs-function-expressions-b43646042052)
* Question 10: Hoisting: vars and functions are hoisted. Let and Const are not hoisted.
```
A var can be assigned a value before they are declared.
Const and Let cannot be assigned a value before they are declared.
Function expressions: Regardless of Var or Const, cannot be used.
``` 

### What is a closure
* Closure: A retained scope. I.e. the concept that when you declare a function within another function, the outer function's scope is accessible within the inner function.
* Common error with closure: 10 event handler all point to same value of i
```
for (var i = 0; i < 10; ++i) {
  var id = "foo" + i;
  var element = document.getElementById(id);
  element.onclick = function() {
    alert("hello from element " + i);
  };
}
```
* Correct implementation: make a copy of i
```
for (var i = 0; i < 10; ++i) {
  var id = "foo" + i;
  var element = document.getElementById(id);
  element.onclick = (function(iCopy) {
    return function() {
      alert("hello from element " + iCopy);
    };
  })(i);
}
```
* [closure use case](https://stackoverflow.com/questions/2622421/what-are-the-use-cases-for-closures-callback-functions-in-javascript)
### To convert a float to an integer
```
Math.floor(floatNumber);
```

### If stuck then break out of it 
```
binarySearch = (arr, target, start, end) => {
  let oldMid = 0;
  while (start <= end) {
    let mid = Math.floor((start + end) / 2);
    if (oldMid === mid) {
      break;
    }
    console.log("start " + start + " mid " + mid + " end " + end);
    if (target === arr[mid]) {
      return mid;
    } else {
      if (arr[mid] < target) {
        start = mid - 1;
      } else {
        end = mid + 1;
      }
    }
    oldMid = mid;
  }
  return -1;
};
```

## Useful Javascript Patterns
* [Pattern Hash Map](https://github.com/alanchu9222/datastructures_algorithms/wiki/Pattern_HashMap)
* [Pattern Function within Function](https://github.com/alanchu9222/datastructures_algorithms/wiki/Pattern_Currying)
* [Object.values(values)](https://github.com/alanchu9222/datastructures_algorithms/wiki/Pattern_ObjectValues)
* Sanitizing a string
```
  const sanitized = s.toLowerCase().replace(/[^(\w_)]/g, "");
```
*
*

