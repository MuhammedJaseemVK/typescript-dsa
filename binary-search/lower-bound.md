# Lower Bound

Given a sorted array of nums and an integer x, write a program to find the lower bound of x.

The lower bound algorithm finds the first and smallest index in a sorted array where the value at that index is greater than or equal to a given key i.e. x.

If no such index is found, return the size of the array.

Example 1:
Input : nums= [1,2,2,3], x = 2

Output:1

Explanation:

Index 1 is the smallest index such that arr[1] >= x.

Example 2:
Input : nums= [3,5,8,15,19], x = 9

Output: 3

Explanation:

Index 3 is the smallest index such that arr[3] >= x.

# Optimal - Binary search (using loop)
```ts
function lowerBound(nums: number[], x: number): number {
  let left = 0;
  let right = nums.length - 1;

  let smallerBound = nums.length;

  while (left <= right) {
    const middle = left + Math.floor((right - left) / 2);

    if (nums[middle] >= x) {
      smallerBound = middle;
      right = middle - 1;
    } else {
      left = middle + 1;
    }
  }

  return smallerBound;
}

// Example 1
const nums1 = [1, 2, 2, 3];
const x1 = 2;

console.log(lowerBound(nums1, x1)); // 1

// Example 2
const nums2 = [3, 5, 8, 15, 19];
const x2 = 9;

console.log(lowerBound(nums2, x2)); // 3

// Example 3
const nums3 = [1, 2, 3, 4];
const x3 = 5;

console.log(lowerBound(nums3, x3)); // 4
```

Time Complexity: O(log N)

Space Complexity: O(1)
