# Search in rotated sorted array-II

Given an integer array nums, sorted in ascending order (may contain duplicate values) and a target value k. Now the array is rotated at some pivot point unknown to you. Return True if k is present and otherwise, return False.

Example 1:
Input : nums = [7, 8, 1, 2, 3, 3, 3, 4, 5, 6], k = 3

Output: True

Explanation: The element 3 is present in the array. So, the answer is True.

Example 2:
Input : nums = [7, 8, 1, 2, 3, 3, 3, 4, 5, 6], k = 10

Output: False

Explanation:The element 10 is not present in the array. So, the answer is False.
# Bruteforce
```ts
function search(nums: number[], target: number): boolean {
  for (let i = 0; i < nums.length; i++) {
    if (nums[i] === target) {
      return true
    }
  }

  return false;
}

// Example 1
const nums1 = [5, 7, 7, 8, 8, 10];
const target1 = 8;

console.log(search(nums1, target1)); // true

// Example 2
const nums2 = [5, 7, 7, 8, 8, 10];
const target2 = 34;

console.log(search(nums2, target2)); // false

// Example 3
const nums3 = [5, 7, 7, 8, 8, 10];
const target3 = 5;

console.log(search(nums3, target3)); // true
```
Time Complexity: O(N)

Space Complexity: O(1)

# Optimal - Binary search
```ts
function search(nums: number[], target: number): boolean {
  let start = 0;
  let end = nums.length - 1;

  while (start <= end) {
    const middle = start + Math.floor((end - start) / 2);

    if (nums[middle] === target) {
      return true;

    } else if (
      nums[start] === nums[middle] &&
      nums[middle] === nums[end]
    ) {

      // When duplicates make it impossible to identify the sorted half,
      // shrink the search space from both boundaries
      start++;
      end--;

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
  return false;
}

// Example 1
const nums1: number[] = [2, 5, 6, 0, 0, 1, 2];
const target1 = 0;

console.log(search(nums1, target1)); // true

// Example 2
const nums2: number[] = [2, 5, 6, 0, 0, 1, 2];
const target2 = 3;

console.log(search(nums2, target2)); // false

// Example 3
const nums3: number[] = [1, 0, 1, 1, 1];
const target3 = 0;

console.log(search(nums3, target3)); // true
```
Time Complexity: O(log N)

Space Complexity: O(1)
