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
