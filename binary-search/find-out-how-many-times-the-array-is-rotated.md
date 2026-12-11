# Find out how many times the array is rotated

Given an integer array nums of size n, sorted in ascending order with distinct values. The array has been right rotated an unknown number of times, between 0 and n-1 (including). Determine the number of rotations performed on the array.

Example 1:
Input : nums = [4, 5, 6, 7, 0, 1, 2, 3]

Output: 4

Explanation: The original array should be [0, 1, 2, 3, 4, 5, 6, 7]. So, we can notice that the array has been rotated 4 times.

Example 2:
Input: nums = [3, 4, 5, 1, 2]

Output: 3

Explanation: The original array should be [1, 2, 3, 4, 5]. So, we can notice that the array has been rotated 3 times.

# Brute force

```ts
function findKRotation(nums: number[]): number {
    let smallest = nums[0];
    let smallestIndex = 0;

    for (let i = 0; i < nums.length; i++) {
        if (nums[i] <= smallest) {
            smallest = nums[i];
            smallestIndex = i;
        }
    }

    return smallestIndex;
}
```

Time Complexity: O(N)

Space Complexity: O(1)

# Optimized - Binary search

```ts
function findKRotation(nums: number[]): number {
    let left = 0;
    let right = nums.length - 1;

    let minimum = Infinity;
    let minimumPosition = -1;

    while (left <= right) {
        const middle = left + Math.floor((right - left) / 2);

        // If the current search space is already sorted
        if (nums[left] <= nums[right]) {
            if (nums[left] < minimum) {
                minimum = nums[left];
                minimumPosition = left;
            }
            break;
        }

        // Left half is sorted
        if (nums[left] <= nums[middle]) {
            if (nums[left] < minimum) {
                minimum = nums[left];
                minimumPosition = left;
            }

            left = middle + 1;
        } 
        // Right half is sorted
        else {
            if (nums[middle] < minimum) {
                minimum = nums[middle];
                minimumPosition = middle;
            }

            right = middle - 1;
        }
    }

    return minimumPosition;
}

// Example 1
console.log(findKRotation([3, 4, 5, 1, 2])); // 3

// Example 2
console.log(findKRotation([4, 5, 6, 7, 0, 1, 2])); // 4

// Example 3
console.log(findKRotation([11, 13, 15, 17])); // 0
```
Time Complexity: O(log N)

Space Complexity: O(1)
