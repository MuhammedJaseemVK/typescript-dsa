# Kth Missing Positive Number

Given a sorted array of unique positive integers arr, your task is to return the kᵗʰ missing positive number that is not present in arr.

The array is guaranteed to be strictly increasing, and the missing numbers are those positive integers that do not appear in arr but would appear in a full sequence starting from 1.

Example 1:
Input: arr = [3, 5, 7, 10], k = 6

Output: 9

Explanation:

The missing numbers are [1, 2, 4, 6, 8, 9, 11, ...]. The 6ᵗʰ missing number is 9.

Example 2:
Input: arr = [1, 4, 6, 8, 9], k = 3

Output: 5

Explanation:

The missing numbers are [2, 3, 5, 7, 10, ...]. The 3ʳᵈ missing number is 5.

# Brute force
```ts

function shipWithinDays(
    n: number,
    weights: number[],
    days: number
): number {

    // Minimum possible capacity must be at least the heaviest package
    const minCapacity = Math.max(...weights);

    // Maximum possible capacity is the sum of all package weights
    const maxCapacity = weights.reduce((sum, weight) => sum + weight, 0);

    // Try every possible capacity to find the minimum valid capacity
    for (let capacityPerDay = minCapacity; capacityPerDay <= maxCapacity; capacityPerDay++) {

        let daysRequired = 1;
        let currentLoad = 0;

        // Simulate shipping packages in their given order
        for (const weight of weights) {

            if (currentLoad + weight > capacityPerDay) {

                // Current package cannot fit, so start a new day
                daysRequired++;
                currentLoad = weight;

            } else {

                // Add the package to the current day's shipment
                currentLoad += weight;
            }
        }

        // If we can ship all packages within the allowed days,
        // this is the minimum valid capacity
        if (daysRequired <= days) {
            return capacityPerDay;
        }
    }

    return -1;
}


// Example 1
const n1 = 10;
const weights1 = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
const days1 = 5;

console.log(shipWithinDays(n1, weights1, days1)); // 15


// Example 2
const n2 = 3;
const weights2 = [3, 2, 2];
const days2 = 2;

console.log(shipWithinDays(n2, weights2, days2)); // 4


// Example 3
const n3 = 5;
const weights3 = [1, 2, 3, 1, 1];
const days3 = 4;

console.log(shipWithinDays(n3, weights3, days3)); // 3
```
Time Complexity: O(N)

Space Complexity: O(1)
