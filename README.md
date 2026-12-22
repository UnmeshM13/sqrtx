# Sqrt(x)

> 🤖 **Automation Note:** This solution code was authored by **Unmesh**. The repository creation, AI explanation, and GitHub syncing were fully automated using LeetSync. For details on how this repository was generated, see [Automation.md](Automation.md).

**Difficulty:** Easy | **Tags:** Math, Binary Search, Newton's Method  
**LeetCode Link:** https://leetcode.com/problems/sqrtx/

## Problem

Given a non-negative integer `x`, return *the square root of *`x`* rounded down to the nearest integer*. The returned integer should be **non-negative** as well.

You **must not use** any built-in exponent function or operator.

	
- For example, do not use `pow(x, 0.5)` in c++ or `x ** 0.5` in python.

 

**Example 1:**

```
Input: x = 4
Output: 2
Explanation: The square root of 4 is 2, so we return 2.
```

**Example 2:**

```
Input: x = 8
Output: 2
Explanation: The square root of 8 is 2.82842..., and since we round it down to the nearest integer, 2 is returned.
```

 

**Constraints:**

	
- `0 <= x <= 231 - 1`

## Solution

```cpp

class Solution {
public:
    int mySqrt(int x) {
        int left = 0, right = x;
        int ans = 0;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            if (mid == 0 || mid <= x / mid) {
                ans = mid;
                left = mid + 1;
            }
            else {
                right = mid - 1;
            }
        }

        return ans;
    }
};

```

---
*Authored by **Unmesh** • Synced automatically by [LeetSync](https://github.com) on 2026-12-22.*
