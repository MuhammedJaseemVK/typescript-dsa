# Aggressive Cows

Given an array nums of size n, which denotes the positions of stalls, and an integer k, which denotes the number of aggressive cows, assign stalls to k cows such that the minimum distance between any two cows is the maximum possible. Find the maximum possible minimum distance.

Example 1:
Input: n = 6, k = 4, nums = [0, 3, 4, 7, 10, 9]

Output: 3

Explanation:

The maximum possible minimum distance between any two cows will be 3 when 4 cows are placed at positions [0, 3, 7, 10]. Here the distances between cows are 3, 4, and 3 respectively.

In no manner can we increase the minimum distance beyond 3.

Example 2:
Input : n = 5, k = 2, nums = [4, 2, 1, 3, 6]

Output: 5

Explanation: The maximum possible minimum distance between any two cows will be 5 when 2 cows are placed at positions [1, 6]. 

# Brute force
```ts

function canPlace(
    stalls: number[],
    k: number,
    distance: number
): boolean {

    // Place the first cow at the first stall
    let cowsPlaced = 1;

    // Track the position of the last placed cow
    let lastPosition = stalls[0];

    // Check the remaining stalls
    for (let i = 1; i < stalls.length; i++) {

        // Check if the current stall has enough distance
        // from the last placed cow
        if (stalls[i] - lastPosition >= distance) {

            // Place another cow
            cowsPlaced++;

            // Update the last placed cow's position
            lastPosition = stalls[i];

            // If all required cows are placed,
            // this distance is possible
            if (cowsPlaced === k) {
                return true;
            }
        }
    }

    // Not enough cows could be placed
    return false;
}


function aggressiveCows(
    n: number,
    stalls: number[],
    k: number
): number {

    // Sort stall positions in ascending order
    stalls.sort((a, b) => a - b);

    // Maximum possible distance between two stalls
    const maxDistance = stalls[n - 1] - stalls[0];

    // Try every possible minimum distance
    for (let distance = 1; distance <= maxDistance; distance++) {

        // If the current distance is not possible,
        // the previous distance is the maximum valid answer
        if (!canPlace(stalls, k, distance)) {
            return distance - 1;
        }
    }

    // If every distance is possible, return the maximum distance
    return maxDistance;
}


// Example 1
const n1 = 5;
const stalls1 = [1, 2, 4, 8, 9];
const k1 = 3;

console.log(aggressiveCows(n1, stalls1, k1)); // 3


// Example 2
const n2 = 5;
const stalls2 = [10, 1, 2, 7, 5];
const k2 = 3;

console.log(aggressiveCows(n2, stalls2, k2)); // 4


// Example 3
const n3 = 5;
const stalls3 = [4, 2, 1, 3, 6];
const k3 = 2;

console.log(aggressiveCows(n3, stalls3, k3)); // 5


// Example 4: Duplicate stall positions
const n4 = 4;
const stalls4 = [2, 2, 2, 2];
const k4 = 3;

console.log(aggressiveCows(n4, stalls4, k4)); // 0
```
Time Complexity: O(N log N + (N x D)) where N = Number of stalls and D = Maximum distance between the farthest and nearest stalls.

Space Complexity: O(1)

```ts

function canPlace(
    stalls: number[],
    k: number,
    distance: number
): boolean {

    // Place the first cow at the first stall
    let cowsPlaced = 1;

    // Track the position of the last placed cow
    let lastPosition = stalls[0];

    // Check the remaining stalls
    for (let i = 1; i < stalls.length; i++) {

        // Check if the current stall has enough distance
        // from the last placed cow
        if (stalls[i] - lastPosition >= distance) {

            // Place another cow
            cowsPlaced++;

            // Update the last placed cow's position
            lastPosition = stalls[i];

            // If all required cows are placed,
            // this distance is possible
            if (cowsPlaced === k) {
                return true;
            }
        }
    }

    // Not enough cows could be placed
    return false;
}


function aggressiveCows(
    n: number,
    stalls: number[],
    k: number
): number {

    // Sort stall positions in ascending order
    stalls.sort((a, b) => a - b);

    // Minimum possible distance
    let left = 1;

    // Maximum possible distance between two stalls
    let right = stalls[n - 1] - stalls[0];

    // Binary search for the maximum valid distance
    while (left <= right) {

        // Find the middle distance
        const mid = left + Math.floor((right - left) / 2);

        // Check if all cows can be placed
        // with at least 'mid' distance
        if (canPlace(stalls, k, mid)) {

            // Current distance is possible
            // Try to find a larger distance
            left = mid + 1;

        } else {

            // Current distance is not possible
            // Try a smaller distance
            right = mid - 1;
        }
    }

    // Return the maximum valid distance
    // 'right' points to the last possible distance
    return right;
}


// Example 1
const n1 = 5;
const stalls1 = [1, 2, 4, 8, 9];
const k1 = 3;

console.log(aggressiveCows(n1, stalls1, k1)); // 3


// Example 2
const n2 = 5;
const stalls2 = [10, 1, 2, 7, 5];
const k2 = 3;

console.log(aggressiveCows(n2, stalls2, k2)); // 4


// Example 3
const n3 = 5;
const stalls3 = [4, 2, 1, 3, 6];
const k3 = 2;

console.log(aggressiveCows(n3, stalls3, k3)); // 5


// Example 4: Duplicate stall positions
const n4 = 4;
const stalls4 = [2, 2, 2, 2];
const k4 = 3;

console.log(aggressiveCows(n4, stalls4, k4)); // 0
```
Time Complexity: O(N log N + N log D)) where N = Number of stalls and D = Maximum distance between the farthest and nearest stalls.

Space Complexity: O(1)
