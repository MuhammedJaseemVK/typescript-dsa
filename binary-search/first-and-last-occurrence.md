# First and last occurrence

Given an array of integers nums sorted in non-decreasing order, find the starting and ending position of a given target value. If the target is not found in the array, return [-1, -1].

Example 1:
Input: nums = [5, 7, 7, 8, 8, 10], target = 8

Output: [3, 4]

Explanation:The target is 8, and it appears in the array at indices 3 and 4, so the output is [3,4]

Example 2:
Input: nums = [5, 7, 7, 8, 8, 10], target = 6

Output: [-1, -1]

Expalantion: The target is 6, which is not present in the array. Therefore, the output is [-1, -1].

Example 3:
Input: nums = [5, 7, 7, 8, 8, 10], target = 5

Output:
[0, 0]

# Bruteforce
```ts
function searchRange(nums: number[], target: number): number[] {
  let start = -1;
  let end = -1;

  for (let i = 0; i < nums.length; i++) {
    if (nums[i] === target) {
      if (start === -1) {
        start = i;
      }

      end = i;
    }
  }

  return [start, end];
}

// Example 1
const nums1 = [5, 7, 7, 8, 8, 10];
const target1 = 8;

console.log(searchRange(nums1, target1)); // [3, 4]

// Example 2
const nums2 = [5, 7, 7, 8, 8, 10];
const target2 = 34;

console.log(searchRange(nums2, target2)); // [-1, -1]

// Example 3
const nums3 = [5, 7, 7, 8, 8, 10];
const target3 = 5;

console.log(searchRange(nums3, target3)); // [0, 0]
```
Time Complexity: O(N)

Space Complexity: O(1)

# Optimal - Binary search (using lower bound and upperBound)
```ts
function lowerBound(nums: number[], target: number): number {
  let left = 0;
  let right = nums.length - 1;
  let lower = nums.length;

  while (left <= right) {
    const middle = left + Math.floor((right - left) / 2);

    if (nums[middle] >= target) {
      lower = middle;
      right = middle - 1;
    } else {
      left = middle + 1;
    }
  }

  return lower;
}

function upperBound(nums: number[], target: number): number {
  let left = 0;
  let right = nums.length - 1;
  let upper = nums.length;

  while (left <= right) {
    const middle = left + Math.floor((right - left) / 2);

    if (nums[middle] > target) {
      upper = middle;
      right = middle - 1;
    } else {
      left = middle + 1;
    }
  }

  return upper;
}

function searchRange(nums: number[], target: number): number[] {
  const lower = lowerBound(nums, target);

  if (lower === nums.length || nums[lower] !== target) {
    return [-1, -1];
  }

  const upper = upperBound(nums, target);

  return [lower, upper - 1];
}

// Example 1
const nums1 = [5, 7, 7, 8, 8, 10];
const target1 = 8;

console.log(searchRange(nums1, target1)); // [3, 4]

// Example 2
const nums2 = [5, 7, 7, 8, 8, 10];
const target2 = 34;

console.log(searchRange(nums2, target2)); // [-1, -1]
```

Time Complexity: O(log N) + O(log N) = O(log N)

Space Complexity: O(1)

# Optimal - Binary search (using 2 binary searches, 1 for first couucrance and second from there to end)

```ts
function searchRange(nums: number[], target: number): number[] {

    let left = 0;
    let right = nums.length - 1;

    let start = -1;
    let end = -1;

    // First occurrence
    while (left <= right) {
        const middle = left + Math.floor((right - left) / 2);

        if (nums[middle] === target) {
            start = middle;
            right = middle - 1;
        } else if (nums[middle] < target) {
            left = middle + 1;
        } else {
            right = middle - 1;
        }
    }

    if (start === -1) {
        return [-1, -1];
    }

    // Last occurrence
    left = start;
    right = nums.length - 1;

    while (left <= right) {
        const middle = left + Math.floor((right - left) / 2);

        if (nums[middle] === target) {
            end = middle;
            left = middle + 1;
        } else if (nums[middle] < target) { // !!This condition will never be satisfied and can be safely removed.!!
            left = middle + 1;
        } else {
            right = middle - 1;
        }
    }

    return [start, end];
}

console.log(searchRange([5, 7, 7, 8, 8, 10], 8));  // [3, 4]
console.log(searchRange([5, 7, 7, 8, 8, 10], 6));  // [-1, -1]
console.log(searchRange([5, 7, 7, 8, 8, 10], 5));  // [0, 0]
```
Time Complexity: O(log N) + O(log N) = O(log N)

Space Complexity: O(1)
