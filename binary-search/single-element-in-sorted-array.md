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

// Example 1
console.log(singleNonDuplicate([1, 1, 2, 2, 3, 3, 4, 5, 5, 6, 6])); // 4

// Example 2
console.log(singleNonDuplicate([1, 1, 3, 5, 5])); // 3

// Example 3
console.log(singleNonDuplicate([1, 1, 2])); // 2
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

// Example 1
console.log(singleNonDuplicate([1, 1, 2, 2, 3, 3, 4, 5, 5, 6, 6])); // 4

// Example 2
console.log(singleNonDuplicate([1, 1, 3, 5, 5])); // 3

// Example 3
console.log(singleNonDuplicate([1, 1, 2])); // 2
```

Time Complexity: O(N)

Space Complexity: O(1)

# Optimized
```ts
function singleNonDuplicate(nums: number[]): number {
    let left = 0;
    let right = nums.length - 1;

    while (left <= right) {
        const middle = left + Math.floor((right - left) / 2);

        if (nums[middle - 1] === nums[middle]) {
            if (((middle - 1) % 2) === 0) {
                left = middle + 1;
            } else {
                right = middle - 1;
            }
        } else if (nums[middle] === nums[middle + 1]) {
            if ((middle % 2) === 1) {
                right = middle - 1;
            } else {
                left = middle + 1;
            }
        } else {
            return nums[middle];
        }
    }

    return -1;
}

// Example 1
console.log(singleNonDuplicate([1, 1, 2, 2, 3, 3, 4, 5, 5, 6, 6])); // 4

// Example 2
console.log(singleNonDuplicate([1, 1, 3, 5, 5])); // 3

// Example 3
console.log(singleNonDuplicate([1, 1, 2])); // 2

// Example 4
console.log(singleNonDuplicate([1, 2, 2])); // 1
```

Time Complexity: O(log N)

Space Complexity: O(1)
