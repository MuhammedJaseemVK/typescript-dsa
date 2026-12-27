# Book Allocation Problem

Given an array nums of n integers, where nums[i] represents the number of pages in the i-th book, and an integer m representing the number of students, allocate all the books to the students so that each student gets at least one book, each book is allocated to only one student, and the allocation is contiguous.

Allocate the books to m students in such a way that the maximum number of pages assigned to a student is minimized. If the allocation of books is not possible, return -1.

Example 1:
Input: nums = [12, 34, 67, 90], m=2

Output: 113

Explanation: The allocation of books will be 12, 34, 67 | 90. One student will get the first 3 books and the other will get the last one.

Example 2:
Input: nums = [25, 46, 28, 49, 24], m=4

Output: 71

Explanation: The allocation of books will be 25, 46 | 28 | 49 | 24.

# Brute force
```ts
function findPages(
    nums: number[],
    m: number
): number {

    // If there are more students than books,
    // it is impossible to allocate at least one book to each student
    if (m > nums.length) {
        return -1;
    }

    // Minimum possible maximum pages:
    // At least one student must be assigned the book
    // containing the maximum number of pages
    let minimumPages = Math.max(...nums);

    // Maximum possible pages:
    // This happens when one student gets all the books
    let maximumPages = nums.reduce(
        (sum, pages) => sum + pages,
        0
    );

    // Check whether all books can be allocated
    // using at most m students with the given page limit
    function canAllocateBooks(pageLimit: number): boolean {

        let studentsUsed = 1;
        let currentPages = 0;

        // Allocate books to students in contiguous order
        for (const pages of nums) {

            // If adding the current book exceeds the page limit,
            // assign it to a new student
            if (currentPages + pages > pageLimit) {

                studentsUsed++;

                currentPages = pages;

            } else {

                // Otherwise, allocate the book to the current student
                currentPages += pages;
            }

            // If more than m students are required,
            // the current page limit is invalid
            if (studentsUsed > m) {
                return false;
            }
        }

        return true;
    }

    // Brute force:
    // Try every possible maximum page limit
    // until we find the smallest valid one
    let minimumAllocation = minimumPages;

    while (minimumAllocation <= maximumPages) {

        if (canAllocateBooks(minimumAllocation)) {
            return minimumAllocation;
        }

        minimumAllocation++;
    }

    // Return -1 if allocation is not possible
    return -1;
}


// Example 1
const nums1 = [12, 34, 67, 90];
const m1 = 2;

console.log(findPages(nums1, m1)); // 113

// Allocation: 12, 34, 67 | 90
// Maximum pages assigned = 113


// Example 2
const nums2 = [25, 46, 28, 49, 24];
const m2 = 4;

console.log(findPages(nums2, m2)); // 71

// Allocation: 25, 46 | 28 | 49 | 24
// Maximum pages assigned = 71


// Example 3
const nums3 = [10, 20, 30, 40];
const m3 = 2;

console.log(findPages(nums3, m3)); // 60

// Allocation: 10, 20, 30 | 40
// Maximum pages assigned = 60


// Example 4: More students than books
const nums4 = [10, 20];
const m4 = 3;

console.log(findPages(nums4, m4)); // -1

// Allocation is not possible because
// every student must receive at least one book
```
Time Complexity: O(n × P) where N = Number of books and P = sum of pages.

Space Complexity: O(1)

# Optimal solution
```ts
function findPages(
    nums: number[],
    m: number
): number {

    // If there are more students than books,
    // it is impossible to allocate at least one book to each student
    if (m > nums.length) {
        return -1;
    }

    // Minimum possible maximum pages:
    // At least one student must be assigned the book
    // containing the maximum number of pages
    let minimumPages = Math.max(...nums);

    // Maximum possible pages:
    // This happens when one student gets all the books
    let maximumPages = nums.reduce(
        (sum, pages) => sum + pages,
        0
    );

    // Check whether all books can be allocated
    // using at most m students with the given page limit
    function canAllocateBooks(pageLimit: number): boolean {

        let studentsUsed = 1;
        let currentPages = 0;

        // Allocate books to students in contiguous order
        for (const pages of nums) {

            // If adding the current book exceeds the page limit,
            // assign it to a new student
            if (currentPages + pages > pageLimit) {

                studentsUsed++;

                // Start allocating books to the new student
                currentPages = pages;

            } else {

                // Otherwise, allocate the book to the current student
                currentPages += pages;
            }

            // If more than m students are required,
            // the current page limit is invalid
            if (studentsUsed > m) {
                return false;
            }
        }

        // All books were allocated using at most m students
        return true;
    }

    // Binary Search:
    // Find the minimum possible maximum page allocation
    while (minimumPages <= maximumPages) {

        const middlePages = minimumPages + Math.floor(
            (maximumPages - minimumPages) / 2
        );

        // Check whether the current page limit is valid
        if (canAllocateBooks(middlePages)) {

            // Current limit is valid.
            // Try finding a smaller maximum page allocation.
            maximumPages = middlePages - 1;

        } else {

            // Current limit is insufficient.
            // Increase the minimum page allocation.
            minimumPages = middlePages + 1;
        }
    }

    // minimumPages contains the optimal allocation
    return minimumPages;
}


// Example 1
const nums1 = [12, 34, 67, 90];
const m1 = 2;

console.log(findPages(nums1, m1)); // 113

// Allocation: 12, 34, 67 | 90
// Student 1 = 113 pages
// Student 2 = 90 pages
// Maximum pages assigned = 113


// Example 2
const nums2 = [25, 46, 28, 49, 24];
const m2 = 4;

console.log(findPages(nums2, m2)); // 71

// Allocation: 25, 46 | 28 | 49 | 24
// Student 1 = 71 pages
// Student 2 = 28 pages
// Student 3 = 49 pages
// Student 4 = 24 pages
// Maximum pages assigned = 71


// Example 3
const nums3 = [10, 20, 30, 40];
const m3 = 2;

console.log(findPages(nums3, m3)); // 60

// Allocation: 10, 20, 30 | 40
// Maximum pages assigned = 60


// Example 4: More students than books
const nums4 = [10, 20];
const m4 = 3;

console.log(findPages(nums4, m4)); // -1

// Allocation is not possible because
// every student must receive at least one book
```
Time Complexity: O(n × log P) where N = Number of books and P = sum of pages.

Space Complexity: O(1)
