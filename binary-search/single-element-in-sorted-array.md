# Single element in sorted array

Given an array nums sorted in non-decreasing order. Every number in the array except one appears twice. Find the single number in the array.

Example 1:
Input :nums = [1, 1, 2, 2, 3, 3, 4, 5, 5, 6, 6]

Output:4

Explanation: Only the number 4 appears once in the array.

Example 2:
Input : nums = [1, 1, 3, 5, 5]

Output:3

Explanation: Only the number 3 appears once in the array.


# Bruteforce
```ts
function singleNonDuplicate(nums: number[]): number {
    for (let i = 0; i < nums.length; i += 2) {

        // If the last element is unpaired
        if (i === nums.length - 1) {
            return nums[i];
        }

        // If the current element doesn't match the next one
        if (nums[i] !== nums[i + 1]) {
            return nums[i];
        }
    }

    return -1;
}
```

Time Complexity: O(N)

Space Complexity: O(1)

# Better - using XOR
```ts
function singleNonDuplicate(nums: number[]): number {
    let xor = 0;
    for (let i = 0; i < nums.length; i++) {
        xor = xor ^ nums[i]
    }

    return xor
}
```

Time Complexity: O(N)

Space Complexity: O(1)
