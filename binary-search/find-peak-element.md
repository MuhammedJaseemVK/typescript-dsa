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
