# Search X in sorted array

Given a sorted array of integers nums with 0-based indexing, find the index of a specified target integer. If the target is found in the array, return its index. If the target is not found, return -1.

Example 1:
Input: nums = [-1,0,3,5,9,12], target = 9

Output: 4

Explanation: The target integer 9 exists in nums and its index is 4

Example 2:
Input: nums = [-1,0,3,5,9,12], target = 2

Output: -1

Explanation: The target integer 2 does not exist in nums so return -1


# Bruteforce - Binary search
```ts
function search(nums: number[], target: number): number {
    for (let i = 0; i < nums.length; i++) {
        if (nums[i] === target) {
            return i;
        }
    }

    return -1;
}

// Example 1
console.log(search([-1, 0, 3, 5, 9, 12], 9)); // 4

// Example 2
console.log(search([-1, 0, 3, 5, 9, 12], 2)); // -1
```

Time Complexity: O(N)

Space Complexity: O(1)

# Optimal - Binary search (using recursion) 
```ts
const nums: number[] = [-1, 0, 3, 5, 9, 12];
const target: number = 9;

function binarySearch(
    nums: number[],
    left: number,
    right: number,
    target: number
): number {

    if (right < left) {
        return -1;
    }

    const middle = left + Math.floor((right - left) / 2);

    if (nums[middle] === target) {
        return middle;
    } else if (target > nums[middle]) {
        return binarySearch(nums, middle + 1, right, target);
    } else {
        return binarySearch(nums, left, middle - 1, target);
    }
}

const left = 0;
const right = nums.length - 1;

console.log(binarySearch(nums, left, right, target)); // 4
```
Time Complexity: O(log N)

Space Complexity: O(log N)

# Optimal - Binary search (using loop)
Better in terms of space complexity as well
```ts
function search(nums: number[], target: number): number {
    let left: number = 0;
    let right: number = nums.length - 1;

    while (left <= right) {
        let middle: number = left + Math.floor((right - left) / 2);

        if (nums[middle] === target) {
            return middle;
        } else if (target < nums[middle]) {
            right = middle - 1;
        } else {
            left = middle + 1;
        }
    }

    return -1;
}

// Example 1
console.log(search([-1, 0, 3, 5, 9, 12], 9)); // 4

// Example 2
console.log(search([-1, 0, 3, 5, 9, 12], 2)); // -1
```

Time Complexity: O(log N)

Space Complexity: O(1)
