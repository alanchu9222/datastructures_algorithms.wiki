### Reduce method
```
    <script> 
        var arr = [10, 20, 30, 40, 50, 60]; 
   
        function sumofArray(sum, num) { 
            return sum + num; 
        } 
        function myGeeks(item) { 
            document.getElementById("GFG").innerHTML 
                    = arr.reduce(sumofArray); 
        } 
    </script> 
```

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
* Vars are set to undefined at creation phase - thanks to hoisting
```
A var can be assigned a value before they are declared.
Const and Let cannot be assigned a value before they are declared.
Function expressions: Regardless of Var or Const, cannot be used.
``` 
* Question 16: What is NOT true about event delegation?
* What's the difference between JavaScript event delegation, bubbling, and capturing?
* [Whats the diff?](https://gomakethings.com/whats-the-difference-between-javascript-event-delegation-bubbling-and-capturing/)
1. Event delegation is a technique for listening to events where you delegate a parent element as the listener for all of the events that happen inside it.
2. The event starts at the element that triggered it (saying, changing the #email field in an example). Then, it bubbles up to each of it’s parent elements until it reaches the html element.
3. Event capture: Most events bubble. But some, like the focus event, do not.
* Question 18: Suppose we create two new objects using a function constructor. How can we allow both objects to have access to a new method that we want create?
* Question 24: Function A declares variable X and returns function B. Can function B access variable X?
- Yes because of closures
* Question 27: Why is the call method useful for method borrowing?
* [Method Borrowing](https://medium.com/@ensallee/function-borrowing-in-javascript-4bd671e9d7b4)
* Question 28: Which of the following methods creates a new function with preset arguments?
* Function.bind()
```
var Button = function(content) { 
  this.content = content;
};
Button.prototype.click = function() {
  console.log(this.content + ' clicked');
};

var myButton = new Button('OK');
myButton.click();

var looseClick = myButton.click;
looseClick(); // not bound, 'this' is not myButton - it is the global object

var boundClick = myButton.click.bind(myButton);
boundClick(); // bound, 'this' is myButton
```
*[function bind](https://stackoverflow.com/questions/2236747/what-is-the-use-of-the-javascript-bind-method)

Question 30: In the module pattern, why can public methods access private functions and variables?
```
Because a closure was created
```

### Jonas - topics to review
```
Can we call the function expressions A at line 126 in our code if A is declared in line 253?
Thanks to hoisting:
In JavaScript, scopes are created by:
Which of the following statements about the 'this' keyword is NOT correct?
Suppose we create two new objects using a function constructor. How can we allow both objects to have access to a new method that we want create?
Function A declares variable X and returns function B. Can function B access variable X?
In the module pattern, why can public methods access private functions and variables?
```
### What is a closure
```
function makeFunc() {
  var name = 'Mozilla';
  function displayName() {
    alert(name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc();
```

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

