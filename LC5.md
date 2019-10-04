* [longest-palindromic-substring](https://leetcode.com/problems/longest-palindromic-substring/)

# Strategy
* Use sliding window to identify a palindrome : cost = O(n) to iterate the string and O(n) to check for palindrome
* Total cost = O^2(n)
```
E.g. BANANARAMA
--------------------------------
BAN-ANANARAMA - reset
B-ANA-NANARAMA - longest = ANA
BA-NAN-ANARAMA - longest = ANA
BAN-ANA-NARAMA - longest = ANA
BANA-NAN-ARAMA - longest = ANA
BANAN-ANA-RAMA - longest = ANA
```
* When the substring is not a palindrome, increment the subStart
* Check substring by comparing substart with i, substart+1 and i-1 and stop at j where j = (substart+i)/2