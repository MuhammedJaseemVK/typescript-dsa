# Count Occurrences in a Sorted Array

You are given a sorted array of integers arr and an integer target. Your task is to determine how many times target appears in arr.

Return the count of occurrences of target in the array.

Example 1:
Input: arr = [0, 0, 1, 1, 1, 2, 3], target = 1

Output: 3

Explanation: The number 1 appears 3 times in the array.

Example 2:
Input: arr = [5, 5, 5, 5, 5, 5], target = 5

Output: 6

Explanation: All elements in the array are 5, so the target appears 6 times.


# Bruteforce
```ts
function countOccurrences(arr: number[], target: number): number {
    let count = 0;

    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === target) {
            count++;
        }
    }

    return count;
}

// Example 1
console.log(countOccurrences([0, 0, 1, 1, 1, 2, 3], 1)); // 3

// Example 2
console.log(countOccurrences([5, 5, 5, 5, 5, 5], 5)); // 6

// Example 3
console.log(countOccurrences([1, 2, 3, 4, 5], 6)); // 0
```

Time Complexity: O(N)

Space Complexity: O(1)

# Optimal - using Binary search
```ts
function countOccurrences(arr: number[], target: number): number {
    let left = 0;
    let right = arr.length - 1;

    let firstOccurrence = -1;

    // Find first occurrence
    while (left <= right) {
        const middle = left + Math.floor((right - left) / 2);

        if (arr[middle] === target) {
            firstOccurrence = middle;
            right = middle - 1;
        } else if (target < arr[middle]) {
            right = middle - 1;
        } else {
            left = middle + 1;
        }
    }

    // Target not found
    if (firstOccurrence === -1) {
        return 0;
    }

    let lastOccurrence = -1;

    left = firstOccurrence;
    right = arr.length - 1;

    // Find last occurrence
    while (left <= right) {
        const middle = left + Math.floor((right - left) / 2);

        if (arr[middle] === target) {
            lastOccurrence = middle;
            left = middle + 1;
        } else if (target < arr[middle]) {
            right = middle - 1;
        } else {
            left = middle + 1;
        }
    }

    return lastOccurrence - firstOccurrence + 1;
}

// Example 1
console.log(countOccurrences([0, 0, 1, 1, 1, 2, 3], 1)); // 3

// Example 2
console.log(countOccurrences([5, 5, 5, 5, 5, 5], 5)); // 6

// Example 3
console.log(countOccurrences([1, 2, 3, 4, 5], 6)); // 0

// Example 4
console.log(countOccurrences([1, 1, 2, 2, 2, 3], 2)); // 3
```

Time Complexity: O(log N) + O(log N) = O(log N)

Space Complexity: O(1)

# Optimal - using Binary search using lowerBound and upperBound

```ts
function countOccurrences(arr: number[], target: number): number {
  let left = 0;
  let right = arr.length - 1;

  // Lower Bound
  let lowerBound = arr.length;

  while (left <= right) {
    const middle = left + Math.floor((right - left) / 2);

    if (arr[middle] >= target) {
      lowerBound = middle;
      right = middle - 1;
    } else {
      left = middle + 1;
    }
  }

  // Target does not exist
  if (lowerBound === arr.length || arr[lowerBound] !== target) {
    return 0;
  }

  // Upper Bound
  left = lowerBound;
  right = arr.length - 1;

  let upperBound = arr.length;

  while (left <= right) {
    const middle = left + Math.floor((right - left) / 2);

    if (arr[middle] > target) {
      upperBound = middle;
      right = middle - 1;
    } else {
      left = middle + 1;
    }
  }

  return upperBound - lowerBound;
}

// Example 1
console.log(countOccurrences([0, 0, 1, 1, 1, 2, 3], 1)); // 3

// Example 2
console.log(countOccurrences([5, 5, 5, 5, 5, 5], 5)); // 6

// Example 3
console.log(countOccurrences([1, 2, 3, 4, 5], 6)); // 0

// Example 4
console.log(countOccurrences([1, 1, 2, 2, 2, 3], 2)); // 3
```
Time Complexity: O(log N) + O(log N) = O(log N)

Space Complexity: O(1)
