* [Longest SubString WIthout Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)
# Strategy
## Brute force method: 
1. The string is iterated one character at a time - cost = O(n)
2. For each step, check all strings possible i.e. word(i, i+1...n), word(i+1, i+2...n), word(i+2, i+3...n), ...
cost = O^2(n)
* Brute force total cost = O^3(n)

## Sliding window method: 
1. The iterator steps through the characters one by one, building up a sliding window 
```
E.g. BANANARAMA
window = {B:0, A:1, N:2}
Max length = 3
```
2. When a character is found to repeat, the sliding window is updated: with first character updated to the next instance of occurrence. The last character is the position of the repeating character
```
E.g. BA-NA-NARAMA
window = {A:3, N:2}
The first instance of a repeating character is removed with all preceding characters
Max length = 3 
```
3. The process repeats with following unique strings
```
BAN-AN-ARAMA  (l=2)
BANA-NAR-AMA  (l=3)
BANANA-RAM-A  (l=3)
BANANARA-MA-  (l=3)
```
4. Optimized total cost = O(n)
## Brute Force
```
// Given a string, return the length of the longest substring without
// repeating characters.
// --- Example
// lengthOfLongestSubstring("abcabcbb") --> 3 since length of "abc"
// lengthOfLongestSubstring("bbbbb") --> 1 since length of "b"

const checkUnique = (s, start, end) => {
  const testString = s.slice(start, end);
  const l = testString.length;
  let dictionary = {};
  // If a repeat is found, then return false else return true
  for (let i = 0; i < l; i++) {
    if (dictionary[s[i]]) {
      return false;
    } else {
      dictionary[s[i]] = 1;
    }
  }
  return true;
};

function lengthOfLongestSubstring(s) {
  // BRUTE FORCE

  const l = s.length;
  let longest = "";
  let length = 0;

  for (let i = 0; i < l; i++) {
    for (let j = i + 1; j < l + 1; j++) {
      if (checkUnique(s.slice(i, j))) {
        if (j - i > length) {
          length = j - i;
          longest = s.slice(i, j);
        }
      }
    }
  }
  return longest.length;
  //    console.log("The longest substring is = ", longest);
  //    console.log("The length = ", length);

  //   longestSubstring("supercaliforniaaccellerator");
}
```
# Optimized

