* [5 Javascript questions](https://www.sitepoint.com/5-typical-javascript-interview-exercises/)
* [5 Front End Questions - Erik](https://www.youtube.com/watch?v=z6cvj6cMIr0&t=14)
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
### What are the Life Cycle Hooks
* componentDidMount, componentWillMount
* componentDidUpdate, componentWillUpdate, componentWillUnmount
### CSS 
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

* What is the Box Model