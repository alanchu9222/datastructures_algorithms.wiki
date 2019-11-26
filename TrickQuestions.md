* [5 Javascript questions](https://www.sitepoint.com/5-typical-javascript-interview-exercises/)
* [5 Front End Questions - Erik](https://www.youtube.com/watch?v=z6cvj6cMIr0&t=14)
* Note: @7.00 minutes: small shops don't ask hard questions
* Note: Its ok if you don't know - its a huge topic - nobody knows everything
* Note: Its ok to say - i think it works like this (if not too sure)
* [Supplementary Video](https://www.youtube.com/watch?v=mhZWi9tSy44&t=45)
### Really Good top 10 questions
1. What is Scope? - Global is accessible everywhere. Local scope - accessible in the function.
2. What is Hoisting? - The function and variable is hoisted to the top. When executing the code.
* NOTE!!! - function declarations are hoisted, function expressions are not!!! (var f1 = function(){console.log("hello world")}
3. [!!!@2.45!!!] What is a closure - an inner function that has access to variables of the outer function.
* Example: a higher order function, takes an input parameter and returns a function that encapsulates the input parameter.
* Example: Hello function is returned with the name encapsulated during its creation.
* Note: Inner function refers to the function inside the higher order function that is returned
4. [!!!!!@2.58!!!!!] What is Functional Programming - refers to using Pure Functions that avoid shared state, mutating data and side effects. It is declarative rather than imperative.
* Shared State - when two functions share a state, the state becomes unpredictable. In a PURE FUNCTION, the functions make a copy of the global object and mutate the copy of the object. The output always the same for the same input.
* Side Effect - any change that affects the outside world.
* Declarative - no description of control flow. Imperative - has description of control flow.
5. What is the difference between synchronous code and asynchronous code.
* Synchronous code is blocking. Asynchronous code is not blocking. Asynchronous code relies on callbacks that get called when the process is finished.
```
console.log("step 1");
setTimeout(()=>{console.log("hello)},2000)
console.log("step 2");
```
6. How to determine if something is an array.
* myArray.constructor === Array
7. What is a higher order function:
* Example: a closure is a HOC
* Example: array functions: map, reduce,filter
8. Whats the diff between an array and an array like object
* Array like object does not have the "standard array methods"
* To create an array from array-like object 
```
var myArray = Array.from(arrayLikeObject) 
``` 
9. What is type coercion
* var result = 1+"3" <-----------number
* var = "Hello" + 8 <------------string
10. What is the diff between two way data binding and one way data flow?
* 2 way: The UI and the Data Model: when one changes, the other gets update. Works both ways.
* 1 way: the data model is the single source of truth. The UI is controlled by the data model.

# Sure to be asked Questions
### 1 Scope
```
(function() {
   var a = b = 5;
})();

console.log(b);
```
* What is b?
* answer = 5 (b is assigned to global scope)

### 2 Create Native Methods 
* Create the method "repeatify" for string
```
console.log('hello'.repeatify(3));
hellohellohello
```
* Solution
```
String.prototype.repeatify = function(count){ return this.repeat(count);}
```
### 3 Hoisting
```
function test() {
   console.log(a);
   console.log(foo());
   
   var a = 1;
   function foo() {
      return 2;
   }
}
test();
```
* What is the output?
* Solution
```
undefined and 2
```
### 4 How This works
```
var fullname = 'John Doe';
var obj = {
   fullname: 'Colin Ihrig',
   prop: {
      fullname: 'Aurelio De Rosa',
      getFullname: function() {
         return this.fullname;
      }
   }
};

console.log(obj.prop.getFullname());
var test = obj.prop.getFullname;

console.log(test());
```
* Solution: 'Aurelio De Rosa' 'John Doe'
* Reason: Case one: function is in the context of the object. Case 2: the function is in the global context.

### 5 Call and Apply (!!! must review to remember !!!)
* Fix question 4 so that case 2 prints 'Aurelio De Rosa'
* Solution
```
console.log(test.call(obj.prop));
```

# 5 Front End Questions - Always asked
### 1 What are the Life Cycle Hooks
* componentDidMount, componentWillMount
* componentDidUpdate, componentWillUpdate, componentWillUnmount
### 2 CSS 
* Name three types of CSS Selectors:
```
Select the nth element of the parent for <p>
p:nth-child(2) { ... }
p:first-child { ... }
p:nth-child(2) { ... }
```
* Combinators for selectors
```
descendant selector (space)
child selector (>) --- 
adjacent sibling selector (+) --- immediate sibling
general sibling selector (~) --- all siblings

div p { ... }
div > p { ... }
div + p { ... }
div ~ p { ... }
```
* Box Sizing
```
box-sizing: content-box | border-box

- content box = content only
- border box = content + padding + border
```
* Display
```
display: none | inline | block | inline-block

```
* What is the Box Model

### 3 Javasript
* Promise
1. What is a Promise? An object that returns a value in the future
2. What are the states of Promise? States of the Promise: fulfilled(then), pending, rejected(catch)
3. What is the use of Async? Used to indicate a function is asynchronous and contains "promises"
4. What is await? used only in Async function. To indicate that a promise is expected.
5. What is a callback? A function passed as an argument into a Higher Order Function
6. What is a HOC? A function that accepts functions as arguments or returns a function

### 3 Javasript
* Scoping
1. Var - function scope (or global)
2. Let/Const has block scoping
3. Const is mutable (the reference is immutable)
### 4 Javascript Others
* Closure
* Prototypical Inheritance
* ES6 Classes
* Currying 
```

```
* Hoisting
### 5 Simple Whiteboarding (refer Grider)
