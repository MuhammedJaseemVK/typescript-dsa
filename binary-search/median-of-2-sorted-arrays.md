# Median of 2 sorted arrays

Given two sorted arrays arr1 and arr2 of size m and n respectively, return the median of the two sorted arrays.

The median is defined as the middle value of a sorted list of numbers. In case the length of the list is even, the median is the average of the two middle elements.

Example 1:
Input: arr1 = [2, 4, 6], arr2 = [1, 3, 5]

Output: 3.5

Explanation: The array after merging arr1 and arr2 will be [ 1, 2, 3, 4, 5, 6 ]. As the length of the merged list is even, the median is the average of the two middle elements. Here two medians are 3 and 4. So the median will be the average of 3 and 4, which is 3.5.

Example 2:
Input: arr1 = [2, 4, 6], arr2 = [1, 3]

Output: 3.0

Explanation: The array after merging arr1 and arr2 will be [ 1, 2, 3, 4, 6 ]. The median is simply 3.

# Brute force
```ts

function findMedianSortedArrays(
    nums1: number[],
    nums2: number[]
): number {

    // Store all elements from both arrays
    const mergedArray: number[] = [];

    // Add all elements from the first array
    for (const value of nums1) {
        mergedArray.push(value);
    }

    // Add all elements from the second array
    for (const value of nums2) {
        mergedArray.push(value);
    }

    // Sort all elements in ascending order
    mergedArray.sort((a, b) => a - b);

    // Total number of elements in the merged array
    const totalElements = mergedArray.length;

    // Middle index of the merged array
    const middleIndex = Math.floor(totalElements / 2);

    // If the total number of elements is odd,
    // return the middle element
    if (totalElements % 2 === 1) {
        return mergedArray[middleIndex];
    }

    // If the total number of elements is even,
    // calculate the average of the two middle elements
    const leftMiddle = mergedArray[middleIndex - 1];
    const rightMiddle = mergedArray[middleIndex];

    return (leftMiddle + rightMiddle) / 2;
}


// Example 1: Both arrays have an even total number of elements
const nums1 = [1, 2];
const nums2 = [3, 4];

console.log(findMedianSortedArrays(nums1, nums2)); // 2.5


// Example 2: Both arrays have an odd total number of elements
const nums3 = [1, 3];
const nums4 = [2];

console.log(findMedianSortedArrays(nums3, nums4)); // 2


// Example 3: One array is empty
const nums5: number[] = [];
const nums6 = [1, 2, 3, 4, 5];

console.log(findMedianSortedArrays(nums5, nums6)); // 3


// Example 4: Arrays contain negative numbers
const nums7 = [-5, -3, -1];
const nums8 = [-2, 0, 2];

console.log(findMedianSortedArrays(nums7, nums8)); // -1.5


// Example 5: Arrays contain duplicate elements
const nums9 = [1, 2, 2];
const nums10 = [2, 3, 4];

console.log(findMedianSortedArrays(nums9, nums10)); // 2
```
Time Complexity: O((m+n)log (m+n)) where m = length of array 1 and n = length of array 2.

Space Complexity: O(1)
