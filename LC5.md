* [longest-palindromic-substring](https://leetcode.com/problems/longest-palindromic-substring/)

# Strategy Brute Force
* Use nested loop to check all combinations of strings for a palindrome : cost = O^2(n) 
* Use a loop to check a given string to determine if its a palindrome
* Total cost = O^3(n)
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


* [longest-palindromic-substring](https://leetcode.com/problems/longest-palindromic-substring/)

