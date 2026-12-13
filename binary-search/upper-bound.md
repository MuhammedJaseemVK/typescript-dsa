# Upper Bound

Given a sorted array of nums and an integer x, write a program to find the upper bound of x.

The upper bound of x is defined as the smallest index i such that nums[i] > x.

If no such index is found, return the size of the array.

Example 1:
Input : n= 4, nums = [1,2,2,3], x = 2

Output:3

Explanation:

Index 3 is the smallest index such that arr[3] > x.

Example 2:
Input : n = 5, nums = [3,5,8,15,19], x = 9

Output: 3

Explanation:

Index 3 is the smallest index such that arr[3] > x.

# Optimal - Binary search
```ts
function upperBound(nums: number[], x: number): number {
  let left = 0;
  let right = nums.length - 1;

  let upperBound = nums.length;

  while (left <= right) {
    const middle = left + Math.floor((right - left) / 2);

    if (nums[middle] > x) {
      upperBound = middle;
      right = middle - 1;
    } else {
      left = middle + 1;
    }
  }

  return upperBound;
}

// Example 1
const nums1 = [1, 2, 2, 3];
const x1 = 2;

console.log(upperBound(nums1, x1)); // 3

// Example 2
const nums2 = [3, 5, 8, 15, 19];
const x2 = 9;

console.log(upperBound(nums2, x2)); // 3

// Example 3
const nums3 = [1, 2, 3, 4];
const x3 = 5;

console.log(upperBound(nums3, x3)); // 4

console.log(lowerBound(nums3, x3)); // 4
```

Time Complexity: O(log N)

Space Complexity: O(1)
