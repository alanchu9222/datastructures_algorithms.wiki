* [5 interview questions](https://www.sitepoint.com/5-typical-javascript-interview-exercises/)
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
### 4 