# 242. Valid Anagram

### Difficulty: Easy

## Description
Given two strings s and t, return true if t is an anagram of s, and false otherwise.

 
Example 1:


Input: s = "anagram", t = "nagaram"

Output: true


Example 2:


Input: s = "rat", t = "car"

Output: false


 
Constraints:


	1 <= s.length, t.length <= 5 * 104
	s and t consist of lowercase English letters.


 
Follow up: What if the inputs contain Unicode characters? How would you adapt your solution to such a case?

## Submission Details
- **Status**: Accepted
- **Runtime**: 9
- **Memory**: 19560000
- **Language**: python3

## Code
```python3
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        if len(s) != len(t):
            return False

        counts = [0] * 26
        base = ord("a")
        for ch_s, ch_t in zip(s, t):
            counts[ord(ch_s) - base] += 1
            counts[ord(ch_t) - base] -= 1

        return all(c == 0 for c in counts)
        
```
