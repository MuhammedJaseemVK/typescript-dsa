# Floor and Ceil in Sorted Array

Given a sorted array nums and an integer x. Find the floor and ceil of x in nums. The floor of x is the largest element in the array which is smaller than or equal to x. The ceiling of x is the smallest element in the array greater than or equal to x. If no floor or ceil exists, output -1.

Example 1:
Input : nums =[3, 4, 4, 7, 8, 10], x= 5

Output: 4 7

Explanation: The floor of 5 in the array is 4, and the ceiling of 5 in the array is 7.

Example 2:
Input : nums =[3, 4, 4, 7, 8, 10], x= 8

Output: 8 8

Explanation: The floor of 8 in the array is 8, and the ceiling of 8 in the array is also 8.

# Optimal - Binary search (using loop)
```ts
function getFloorAndCeil(nums: number[], x: number): number[] {
  let left = 0;
  let right = nums.length - 1;

  let floor = -1;
  let ceil = -1;

  while (left <= right) {
    const middle = left + Math.floor((right - left) / 2);

    if (nums[middle] === x) {
      return [x, x];
    } else if (nums[middle] < x) {
      floor = nums[middle];
      left = middle + 1;
    } else {
      ceil = nums[middle];
      right = middle - 1;
    }
  }

  return [floor, ceil];
}

// Example 1
const nums1 = [3, 4, 4, 7, 8, 10];
const x1 = 5;

console.log(getFloorAndCeil(nums1, x1)); // [4, 7]

// Example 2
const nums2 = [3, 4, 4, 7, 8, 10];
const x2 = 8;

console.log(getFloorAndCeil(nums2, x2)); // [8, 8]

// Example 3
const nums3 = [3, 4, 7, 8, 10];
const x3 = 2;

console.log(getFloorAndCeil(nums3, x3)); // [-1, 3]
```

Time Complexity: O(log N)

Space Complexity: O(1)
