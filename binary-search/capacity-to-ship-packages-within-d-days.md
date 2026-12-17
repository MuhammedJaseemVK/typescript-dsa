# Capacity to Ship Packages Within D Days

You are given an array weights where weights[i] represents the weight of the i-th package on a conveyor belt. All the packages must be shipped in the order given from one port to another within days days.

Each day, the ship can carry a contiguous sequence of packages, as long as the total weight does not exceed its maximum capacity.

Your task is to find the minimum possible capacity of the ship so that all packages can be shipped within the given number of days.

Example 1:
Input: weights = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10], days = 5

Output: 15

Explanation:

Minimum ship capacity = 15. One way to ship in 5 days:

Day 1: 1 + 2 + 3 + 4 + 5 = 15
Day 2: 6 + 7 = 13
Day 3: 8
Day 4: 9
Day 5: 10
No day exceeds capacity 15 and all packages are shipped in order in 5 days.

Example 2:
Input: weights = [3, 2, 2, 4, 1, 4], days = 3

Output: 6

Explanation:

One possible division with capacity 6:

Day 1: 3 + 2 = 5
Day 2: 2 + 4 = 6
Day 3: 1 + 4 = 5
All packages shipped in order within 3 days.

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
Time Complexity: O(N × S) where N = Number of packages and S = Sum of all package weights.

Space Complexity: O(1)
