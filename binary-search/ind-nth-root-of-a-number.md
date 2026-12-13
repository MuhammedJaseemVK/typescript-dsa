# Find Nth root of a number

Given two numbers N and M, find the Nth root of M. The Nth root of a number M is defined as a number X such that when X is raised to the power of N, it equals M. If the Nth root is not an integer, return -1.

Example 1:
Input: N = 3, M = 27

Output: 3

Explanation: The cube root of 27 is equal to 3.

Example 2:
Input: N = 4, M = 69

Output:-1

Explanation: The 4th root of 69 does not exist. So, the answer is -1.

# Bruteforce
```ts
function NthRoot(n: number, m: number): number {
    if (m === 0) return 0;

    for (let i = 1; i <= m; i++) {
        const nthPower = Math.pow(i, n);

        if (nthPower === m) {
            return i;
        }

        if (nthPower > m) {
            break;
        }
    }

    return -1;
}

// Example 1
console.log(NthRoot(3, 27)); // 3

// Example 2
console.log(NthRoot(4, 69)); // -1

// Example 3
console.log(NthRoot(6, 0)); // 0

// Example 4
console.log(NthRoot(2, 16)); // 4
```

Time Complexity: O(m^(1/n))

Space Complexity: O(1)

# Optimal - Binary search
```ts
function nthRoot(n: number, m: number): number {
    if (m === 0) {
        return 0;
    }

    let left = 1;
    let right = m;

    while (left <= right) {
        const middle = left + Math.floor((right - left) / 2);

        const nthPower = Math.pow(middle, n);

        if (nthPower === m) {
            return middle;
        } else if (nthPower < m) {
            left = middle + 1;
        } else {
            right = middle - 1;
        }
    }

    return -1;
}

// Example 1
console.log(nthRoot(3, 27)); // 3

// Example 2
console.log(nthRoot(4, 69)); // -1

// Example 3
console.log(nthRoot(6, 0)); // 0

// Example 4
console.log(nthRoot(2, 16)); // 4

// Example 5
console.log(nthRoot(3, 64)); // 4
```

Time Complexity: O(log m)

Space Complexity: O(1)
