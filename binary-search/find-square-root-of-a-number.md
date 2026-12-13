# Find square root of a number

Given a positive integer n. Find and return its square root. If n is not a perfect square, then return the floor value of sqrt(n).

Example 1:
Input: n = 36

Output: 6

Explanation: 6 is the square root of 36.

Example 2:
Input: n = 28

Output: 5

Explanation: The square root of 28 is approximately 5.292. So, the floor value will be 5.

Example 3:
Input: n=50

Output:7


# Bruteforce
```ts
function floorSqrt(n: number): number {
    if (n === 1) return 1;

    let answer = 0;

    for (let i = 1; i <= Math.floor(n / 2); i++) {
        const square = i * i;

        if (square === n) {
            return i;
        } else if (square < n) {
            answer = i;
        } else {
            break;
        }
    }

    return answer;
}

// Example 1
console.log(floorSqrt(36)); // 6

// Example 2
console.log(floorSqrt(28)); // 5

// Example 3
console.log(floorSqrt(50)); // 7

// Example 4
console.log(floorSqrt(1)); // 1

// Example 5
console.log(floorSqrt(2)); // 1
```

Time Complexity: O(N)

Space Complexity: O(1)

# Optimal - using Binary search
```ts
function floorSqrt(n: number): number {
    if (n === 1) return 1;

    let left = 1;
    let right = Math.floor(n / 2);

    let answer = 0;

    while (left <= right) {
        const middle = left + Math.floor((right - left) / 2);
        const square = middle * middle;

        if (square === n) {
            return middle;
        } else if (square < n) {
            answer = middle;
            left = middle + 1;
        } else {
            right = middle - 1;
        }
    }

    return answer;
}

// Example 1
console.log(floorSqrt(36)); // 6

// Example 2
console.log(floorSqrt(28)); // 5

// Example 3
console.log(floorSqrt(50)); // 7

// Example 4
console.log(floorSqrt(1)); // 1

// Example 5
console.log(floorSqrt(2)); // 1
```

Time Complexity: O(log N)

Space Complexity: O(1)
