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
