# Search in rotated sorted array-I

Given an integer array nums, sorted in ascending order (with distinct values) and a target value k. The array is rotated at some pivot point that is unknown. Find the index at which k is present and if k is not present return -1.

Example 1:
Input : nums = [4, 5, 6, 7, 0, 1, 2], k = 0

Output: 4

Explanation: Here, the target is 0. We can see that 0 is present in the given rotated sorted array, nums. Thus, we get output as 4, which is the index at which 0 is present in the array.

Example 2:
Input: nums = [4, 5, 6, 7, 0, 1, 2], k = 3

Output: -1

Explanation: Here, the target is 3. Since 3 is not present in the given rotated sorted array. Thus, we get the output as -1.

# Bruteforce
```ts
function search(nums: number[], target: number): number[] {
  for (let i = 0; i < nums.length; i++) {
    if (nums[i] === target) {
      return i
    }
  }

  return -1;
}

// Example 1
const nums1 = [5, 7, 7, 8, 8, 10];
const target1 = 8;

console.log(search(nums1, target1)); // 3

// Example 2
const nums2 = [5, 7, 7, 8, 8, 10];
const target2 = 34;

console.log(search(nums2, target2)); // -1

// Example 3
const nums3 = [5, 7, 7, 8, 8, 10];
const target3 = 5;

console.log(search(nums3, target3)); // 0
```
Time Complexity: O(N)

Space Complexity: O(1)

# Optimal - Binary search
```ts

function search(nums: number[], target: number): number {
  let start = 0;
  let end = nums.length - 1;

  while (start <= end) {
    const middle = start + Math.floor((end - start) / 2);

    if (nums[middle] === target) {
      return middle;
    } else {

      // Check whether the left half is sorted
      if (nums[start] <= nums[middle]) {

        // Check if the target belongs to the sorted left half
        if (nums[start] <= target && target <= nums[middle]) {

          // Target is in the left half, eliminate the right half
          end = middle - 1;
        } else {

          // Target is not in the left half, eliminate the left half
          start = middle + 1;
        }

      } else {

        // Left half is not sorted, so the right half must be sorted

        // Check if the target belongs to the sorted right half
        if (nums[middle] <= target && target <= nums[end]) {

          // Target is in the right half, eliminate the left half
          start = middle + 1;
        } else {

          // Target is not in the right half, eliminate the right half
          end = middle - 1;
        }
      }
    }
  }

  // Target was not found
  return -1;
}

// Example 1
const nums1 = [4, 5, 6, 7, 0, 1, 2];
const target1 = 0;

console.log(search(nums1, target1)); // 4

// Example 2
const nums2 = [4, 5, 6, 7, 0, 1, 2];
const target2 = 3;

console.log(search(nums2, target2)); // -1
```

Time Complexity: O(log N)

Space Complexity: O(1)
