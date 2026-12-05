# Search insert position

Given a sorted array of nums consisting of distinct integers and a target value, return the index if the target is found. If not, return the index where it would be if it were inserted in order.

Example 1:
Input: nums = [1, 3, 5, 6], target = 5

Output: 2

Explanation: The target value 5 is found at index 2 in the sorted array. Hence, the function returns 2.

Example 2:
Input: nums = [1, 3, 5, 6], target = 2

Output: 1

Explanation: The target value 2 is not found in the array. However, it should be inserted at index 1 to maintain the sorted order of the array.

# Optimal - Binary search (using loop)
```ts

function searchInsert(nums: number[], target: number): number {
  let left = 0;
  let right = nums.length - 1;

  let insertPosition = nums.length;

  while (left <= right) {
    const middle = left + Math.floor((right - left) / 2);

    if (nums[middle] === target) {
      return middle;
    } else if (nums[middle] > target) {
      insertPosition = middle;
      right = middle - 1;
    } else {
      left = middle + 1;
    }
  }

  return insertPosition;
}

// Example 1
const nums1 = [1, 3, 5, 6];
const target1 = 5;

console.log(searchInsert(nums1, target1)); // 2

// Example 2
const nums2 = [1, 3, 5, 6];
const target2 = 2;

console.log(searchInsert(nums2, target2)); // 1

// Example 3
const nums3 = [1, 3, 5, 6];
const target3 = 7;

console.log(searchInsert(nums3, target3)); // 4
```

Time Complexity: O(log N)

Space Complexity: O(1)
