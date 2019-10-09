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

