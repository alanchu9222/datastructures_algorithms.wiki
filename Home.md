# Practice Problems
1. [Strings and Arrays](https://github.com/alanchu9222/datastructures_algorithms/wiki/StringsArrays)
2. [DP and Recursion](https://github.com/alanchu9222/datastructures_algorithms/wiki/DP_Recursion)
3. [Trees and Graphs](https://github.com/alanchu9222/datastructures_algorithms/wiki/TreesGraphs)
4. [Linked List](https://github.com/alanchu9222/datastructures_algorithms/wiki/LinkedLists)

## Javascript and Debugging Technique
* [javascript](https://github.com/alanchu9222/datastructures_algorithms/wiki/javascript)


* [Strategy](https://github.com/alanchu9222/datastructures_algorithms/wiki/strategy)

# Take home Tasks
[Read this to prepare for take home tasks](https://www.freecodecamp.org/news/the-essential-guide-to-take-home-coding-challenges-a0e746220dd7/)
* Note the fix is padding the mid point (+1) and (-1)
```
binarySearch = (arr, target, start, end) => {
  while (start <= end) {
    let mid = Math.floor((start + end) / 2);
    console.log("start " + start + " mid " + mid + " end " + end);
    if (target === arr[mid]) {
      return mid;
    } else {
      if (target < arr[mid]) {
        end = mid - 1;
      } else {
        start = mid + 1;
      }
    }
  }
  return -1;
};

search = n => {
  console.log(binarySearch([1, 2, 3, 4], 4, 0, 3));
  return 0;
};

```

## Test for Edge Case
* LC322
```
  return minCoinsArray[amt] === Infinity ? -1 : minCoinsArray[amt];
```
* E.g LC300 - check for the chase when the input array is blank
```
  if (input.length === 0) {
    return 0;
  }

```

* Example LC5: the helper function returns "" on (i===j) unless explicitly specified otherwise
```
const palindrome = (s, i, j) => {
  const sub = s.slice(i, j + 1);
  let pal = true;
  if (i === j) {
    return sub[0];
  }
  for (let k = 0; k < sub.length / 2; k++) {
    if (sub[k] !== sub[sub.length - 1 - k]) {
      pal = false;
    }
  }

  if (pal) {
    return sub;
  } else {
    return "";
  }
};

```
## Useful Javascript Problem Solution Set One
* [Strings and Arrays](https://github.com/alanchu9222/datastructures_algorithms/wiki/StringsArrays)
* [Trees and Graphs](https://github.com/alanchu9222/datastructures_algorithms/wiki/TreesGraphs)
* [DP and Recursion](https://github.com/alanchu9222/datastructures_algorithms/wiki/DP_Recursion)

## Optimization Techniques
* Reuse the original data with start and end pointers (instead of replicating it with an array or map) - for space optimization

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
## Javascript Problem Types
* Strings (Section 2) and Arrays (Section 8)
* Trees and Graphs (Section 7)
* Dynamic Programming/Recursion (Section 3)
# Programming Drills
* [Hello World Docker](https://github.com/alanchu9222/datastructures_algorithms/wiki/HelloWorldDocker)
* [MERN Todo List](https://github.com/alanchu9222/datastructures_algorithms/wiki/MernTodo)
* [Create form layout](https://github.com/alanchu9222/datastructures_algorithms/wiki/CreateFormLayout)
* [MiniReduxApp](https://github.com/alanchu9222/datastructures_algorithms/wiki/MiniReduxApp)
* [MiniTodoApp](https://github.com/alanchu9222/datastructures_algorithms/wiki/MiniTodoApp)
# Training Projects Directory
### https://github.com/alanchu9222/react-bootcamp.git
* grid-07-form-inputs: Unsplash API, Semantic UI, CSS feature: grid-row-end
* 13_MERN_SHOPPING_LIST: Redux, Heroku concurrent deployment: Express-JS and React
*
*
*
# References
* [Time Complex Infinity](https://www.youtube.com/channel/UCf9ywn38ypqEIC6McbwH9sQ/videos)

