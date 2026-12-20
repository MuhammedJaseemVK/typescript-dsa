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
function findKthPositive(
    arr: number[],
    k: number
): number {

    // Traverse through the given sorted array
    for (let i = 0; i < arr.length; i++) {

        // If the current array element is less than
        // or equal to k, it means this number is present
        // and cannot be considered missing
        if (arr[i] <= k) {

            // Increase k to account for the number
            // that is already present in the array
            k++;

        } else {

            // If the current element is greater than k,
            // we have found the kth missing positive number
            break;
        }
    }

    // Return the kth missing positive number
    return k;
}


// Example 1
const arr1 = [2, 3, 4, 7, 11];
const k1 = 5;

console.log(findKthPositive(arr1, k1)); // 9


// Example 2
const arr2 = [1, 2, 3, 4];
const k2 = 2;

console.log(findKthPositive(arr2, k2)); // 6


// Example 3
const arr3 = [2, 3, 4, 5, 6, 7];
const k3 = 1;

console.log(findKthPositive(arr3, k3)); // 1


// Example 4
const arr4 = [5, 6, 7, 8, 9];
const k4 = 9;

console.log(findKthPositive(arr4, k4)); // 14
```
Time Complexity: O(N)

Space Complexity: O(1)

# Brute force - (Counting gap approach)
```ts
function findKthPositive(
    arr: number[],
    k: number
): number {

    // Initially, previous number is 0
    // This helps us count missing numbers before the first element
    let prev = 0;

    // Traverse through the given sorted array
    for (const num of arr) {

        // Calculate the number of missing positive integers
        // between prev and the current array element
        const missing = num - prev - 1;

        // Check if the kth missing number lies within this gap
        if (k <= missing) {

            // Return the kth missing number
            return prev + k;
        }

        // Skip the current gap because the answer is not here
        // Reduce k by the number of missing elements in this gap
        k -= missing;

        // Update prev to the current array element
        prev = num;
    }

    // If the kth missing number is not found within the array,
    // it must be after the last array element
    return prev + k;
}


// Example 1
const arr1 = [2, 3, 4, 7, 11];
const k1 = 5;

console.log(findKthPositive(arr1, k1)); // 9


// Example 2
const arr2 = [1, 2, 3, 4];
const k2 = 2;

console.log(findKthPositive(arr2, k2)); // 6


// Example 3
const arr3 = [2, 3, 4, 5, 6, 7];
const k3 = 1;

console.log(findKthPositive(arr3, k3)); // 1


// Example 4
const arr4 = [5, 6, 7, 8, 9];
const k4 = 9;

console.log(findKthPositive(arr4, k4)); // 14
```
Time Complexity: O(N)

Space Complexity: O(1)

# Optimal (Binary search)

```ts
function findKthPositive(
    arr: number[],
    k: number
): number {

    // Initialize binary search boundaries
    let left = 0;
    let right = arr.length - 1;

    // Perform binary search to find the correct position
    while (left <= right) {

        // Calculate the middle index
        const middle = left + Math.floor((right - left) / 2);

        // Calculate the number of missing positive integers
        // before the current array element
        const missingCount = arr[middle] - (middle + 1);

        // If missing count is less than k,
        // the kth missing number lies on the right side
        if (missingCount < k) {

            // Search in the right half
            left = middle + 1;

        } else {

            // Otherwise, search in the left half
            right = middle - 1;
        }
    }

    // Return the kth missing positive number
    // left represents the number of array elements before the answer
    return left + k;
}


// Example 1
const arr1 = [2, 3, 4, 7, 11];
const k1 = 5;

console.log(findKthPositive(arr1, k1)); // 9


// Example 2
const arr2 = [1, 2, 3, 4];
const k2 = 2;

console.log(findKthPositive(arr2, k2)); // 6


// Example 3
const arr3 = [2, 3, 4, 5, 6, 7];
const k3 = 1;

console.log(findKthPositive(arr3, k3)); // 1


// Example 4
const arr4 = [5, 6, 7, 8, 9];
const k4 = 9;

console.log(findKthPositive(arr4, k4)); // 14


// Example 5 - Answer lies outside the array
const arr5 = [2, 3, 4, 7, 11];
const k5 = 10;

console.log(findKthPositive(arr5, k5)); // 15
```
Time Complexity: O(log N)

Space Complexity: O(1)
