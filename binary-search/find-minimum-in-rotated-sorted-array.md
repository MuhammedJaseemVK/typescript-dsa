


# Bruteforce
```ts
function findMinimum(nums: number[]): number {
    const smallest = nums[0];
    for (let i = 0; i < nums.length; i++) {
        if (nums[i] <= smallest) {
            smallest = nums[i];
        }
    }

    return smallest
}

// Example 1
console.log(findMinimum([-1, 0, 3, 5, 9, 12])); // -1

// Example 2
console.log(findMinimum([7, 0, 3, 5, 9, 12])); // 7
```

Time Complexity: O(N)

Space Complexity: O(1)
