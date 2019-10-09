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
