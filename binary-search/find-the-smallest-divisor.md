# Find the smallest divisor

Given an array of integers nums and an integer limit as the threshold value, find the smallest positive integer divisor such that upon dividing all the elements of the array by this divisor, the sum of the division results is less than or equal to the threshold value.

After dividing each element by the chosen divisor, take the ceiling of the result (i.e., round up to the next whole number).

Example 1:
Input: nums = [1, 2, 3, 4, 5], limit = 8

Output: 3

Explanation: We can get a sum of 15(1 + 2 + 3 + 4 + 5) if we choose 1 as a divisor. 

The sum is 9(1 + 1 + 2 + 2 + 3) if we choose 2 as a divisor. Upon dividing all the elements of the array by 3, we get 1,1,1,2,2 respectively. Now, their sum is equal to 7 <= 8 i.e. the threshold value. So, 3 is the minimum possible answer.

Example 2:
Input: nums = [8,4,2,3], limit = 10

Output: 2

Explanation: If we choose 1, we get 17 as the sum. If we choose 2, we get 9 (4+2+1+2) <= 10 as the answer. So, 2 is the answer.

# Bruteforce
```ts
function smallestDivisor(nums, limit) {
    const max = Math.max(...nums);

    // Check divisors from 1 to maximum element
    for (let i = 1; i <= max; i++) {
        let sum = 0;

        // Calculate the sum of ceiling divisions
        for (let j = 0; j < nums.length; j++) {
            sum += Math.ceil(nums[j] / i);

            // Stop if sum exceeds the limit
            if (sum > limit) break;
        }

        if (sum <= limit) {
            return i; // Found the smallest valid divisor
        }
    }

    return -1;
}

// Example 1
console.log(smallestDivisor([1, 2, 3, 4, 5], 8)); // 3

// Example 2
console.log(smallestDivisor([8, 4, 2, 3], 10)); // 2

```

Time Complexity: O(N * M) where M is the maximum element

Space Complexity: O(1)

# Optimal - Binary search
```ts
function smallestDivisor(nums, limit) {
    let left = 1;
    let right = Math.max(...nums);
    let answer = right;

    while (left <= right) {
        const middle = left + Math.floor((right - left) / 2);

        // Calculate sum using the current divisor
        const sum = nums.reduce(
            (acu, cur) => acu + Math.ceil(cur / middle), 0
        );

        if (sum <= limit) {
            // Valid divisor: save it and search for a smaller one
            answer = middle;
            right = middle - 1;
        } else {
            // Invalid divisor: search for a larger one
            left = middle + 1;
        }
    }

    return answer;
}

// Example 1
console.log(smallestDivisor([1, 2, 3, 4, 5], 8)); // 3

// Example 2
console.log(smallestDivisor([8, 4, 2, 3], 10)); // 2
```

Time Complexity: O(log N * M) where M is the maximum element

Space Complexity: O(1)
