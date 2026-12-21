# Painter's Partition

You are given A painters and an array C of N integers where C[i] denotes the length of the ith board. Each painter takes B units of time to paint 1 unit of board. You must assign boards to painters such that:

Each painter paints only contiguous segments of boards.
No board can be split between painters.
The goal is to minimize the time to paint all boards.
Return the minimum time required to paint all boards modulo 10000003.

Example 1:
Input: A = 2, B = 5, C = [1, 10]

Output: 50

Explanation:

Painter 1 paints board 0 (length = 1), time = 5
Painter 2 paints board 1 (length = 10), time = 50
Max time = 50
Return 50 % 10000003 = 50
Example 2:
Input: A = 10, B = 1, C = [1, 8, 11, 3]

Output: 11

Explanation:

Assign each board to a different painter
Max time = max(1, 8, 11, 3) = 11
Return 11 % 10000003 = 11

# Bruteforce

```ts
function paint(
    A: number,
    B: number,
    C: number[]
): number {

    const MOD = 10000003;

    // Recursive function to find the minimum possible
    // maximum workload starting from the given index
    // using the given number of painters
    function solve(
        index: number,
        paintersRemaining: number
    ): number {

        // Base case:
        // If only one painter remains, that painter
        // must paint all the remaining boards
        if (paintersRemaining === 1) {

            let totalWorkload = 0;

            for (let i = index; i < C.length; i++) {
                totalWorkload += C[i];
            }

            return totalWorkload;
        }

        // Store the minimum possible maximum workload
        let minimumWorkload = Infinity;

        // Store the current painter's workload
        let currentWorkload = 0;

        // Try assigning different contiguous segments
        // to the current painter
        for (
            let i = index;
            i <= C.length - paintersRemaining;
            i++
        ) {

            // Include the current board in this painter's work
            currentWorkload += C[i];

            // Recursively distribute the remaining boards
            // among the remaining painters
            let remainingWorkload = solve(
                i + 1,
                paintersRemaining - 1
            );

            // Find the maximum workload for this distribution
            let maximumWorkload = Math.max(
                currentWorkload,
                remainingWorkload
            );

            // Minimize the maximum workload
            minimumWorkload = Math.min(
                minimumWorkload,
                maximumWorkload
            );
        }

        return minimumWorkload;
    }

    // If painters are greater than or equal to boards,
    // each board can be assigned to a separate painter
    if (A >= C.length) {
        return (Math.max(...C) * B) % MOD;
    }

    // Calculate the minimum possible maximum workload
    let minimumWorkload = solve(0, A);

    // Multiply by time per unit and return modulo MOD
    return (minimumWorkload * B) % MOD;
}


// Example 1
const A1 = 3;
const B1 = 2;
const C1 = [5, 10, 30, 20];

console.log(paint(A1, B1, C1)); // 60


// Example 2
const A2 = 2;
const B2 = 5;
const C2 = [1, 10];

console.log(paint(A2, B2, C2)); // 50


// Example 3
const A3 = 10;
const B3 = 1;
const C3 = [1, 8, 11, 3];

console.log(paint(A3, B3, C3)); // 11
```
