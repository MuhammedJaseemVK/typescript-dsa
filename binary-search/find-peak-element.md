# Find peak element

Given an array arr of integers. A peak element is defined as an element greater than both of its neighbors.

Formally, if arr[i] is the peak element, arr[i - 1] < arr[i] and arr[i + 1] < arr[i].

Find the index(0-based) of a peak element in the array. If there are multiple peak numbers, return the index of any peak number.

Note:

As there can be many peak values, "true" is given as output if the returned index is a peak number, otherwise the returned value of index.
The first and last elements of the array can also be considered peak elements. For boundary elements, assume the missing neighbor is smaller than any possible element in the array.
Example 1:
Input : arr = [1, 2, 3, 4, 5, 6, 7, 8, 5, 1]

Output: 7

Explanation: In this example, there is only 1 peak that is at index 7.

Example 2:
Input : arr = [1, 2, 1, 3, 5, 6, 4]

Output: 1

Explanation: In this example, there are 2 peak numbers at indices 1 and 5. We can consider any of them.

# Brute force
```ts

function findPeakElement(
    nums: number[]
): number {

    // A single element is always a peak
    if (nums.length === 1) {
        return 0;
    }

    // Traverse through every element to find a peak
    for (let i = 0; i < nums.length; i++) {

        // Check the first element
        // Only the right neighbor needs to be checked
        if (i === 0) {

            if (nums[i] > nums[i + 1]) {
                return i;
            }

        }

        // Check the last element
        // Only the left neighbor needs to be checked
        else if (i === nums.length - 1) {

            if (nums[i] > nums[i - 1]) {
                return i;
            }

        }

        // Check middle elements
        // The current element must be greater than both neighbors
        else {

            if (nums[i] > nums[i - 1] && nums[i] > nums[i + 1]) {
                return i;
            }
        }
    }

    // Return -1 if no peak is found
    return -1;
}


// Example 1
const nums1 = [1, 2, 3, 4, 5, 6, 7, 8, 5, 1];

console.log(findPeakElement(nums1)); // 7

// Peak element = 8
// Index = 7


// Example 2
const nums2 = [1, 2, 1, 3, 5, 6, 4];

console.log(findPeakElement(nums2)); // 1 or 5

// Possible peak elements = 2 and 6
// Possible indices = 1 and 5


// Example 3: Single element
const nums3 = [10];

console.log(findPeakElement(nums3)); // 0

// The only element is always a peak


// Example 4: Peak at the beginning
const nums4 = [5, 3, 2, 1];

console.log(findPeakElement(nums4)); // 0

// Peak element = 5


// Example 5: Peak at the end
const nums5 = [1, 2, 3, 4, 5];

console.log(findPeakElement(nums5)); // 4

// Peak element = 5
```
TC - O(N)
SC - O(1)

# Optimal
```ts
function findPeakElement(
    nums: number[]
): number {

    // Initialize the search space
    let low = 0;
    let high = nums.length - 1;

    // Continue until only one candidate remains
    // Using low < high ensures that middle + 1
    // is always a valid index
    while (low < high) {

        // Calculate the middle index
        const middle = low + Math.floor((high - low) / 2);

        // Check whether we are on a descending slope
        if (nums[middle] > nums[middle + 1]) {

            // A peak is guaranteed to exist at middle
            // or somewhere to its left

            // Middle itself could be a peak
            // Therefore, we should not eliminate it
            high = middle;

        }

        // Otherwise, we are on an ascending slope
        else {

            // A peak is guaranteed to exist
            // somewhere to the right

            // Middle cannot be a peak because
            // its right neighbor is greater

            // Therefore, safely eliminate middle
            low = middle + 1;

        }
    }

    // When the loop terminates, low === high

    // Throughout the binary search, we ensure that
    // at least one peak remains in the search space

    // Since only one candidate remains,
    // that element is guaranteed to be a peak

    // Both low and high point to the same index
    return low;
}


// Example 1
const nums1 = [1, 2, 3, 4, 5, 6, 7, 8, 5, 1];

console.log(findPeakElement(nums1)); // 7

// Peak element = 8
// Index = 7


// Example 2: Multiple peaks
const nums2 = [1, 2, 1, 3, 5, 6, 4];

console.log(findPeakElement(nums2)); // 5

// Possible peak elements = 2 and 6
// Possible indices = 1 and 5


// Example 3: Single element
const nums3 = [10];

console.log(findPeakElement(nums3)); // 0

// low = 0, high = 0
// The while loop is skipped
// No separate length check is required


// Example 4: Peak at the beginning
const nums4 = [5, 3, 2, 1];

console.log(findPeakElement(nums4)); // 0

// Peak element = 5
// Index = 0


// Example 5: Peak at the end
const nums5 = [1, 2, 3, 4, 5];

console.log(findPeakElement(nums5)); // 4

// Peak element = 5
// Index = 4


// Example 6: Two elements in ascending order
const nums6 = [1, 2];

console.log(findPeakElement(nums6)); // 1

// Peak element = 2
// Index = 1


// Example 7: Two elements in descending order
const nums7 = [2, 1];

console.log(findPeakElement(nums7)); // 0

// Peak element = 2
// Index = 0
```

TC - O(log N)
SC - O(1)
