# Find the repeating and missing numbers

Given an integer array nums of size n containing values from [1, n] and each value appears exactly once in the array, except for A, which appears twice and B which is missing.
Return the values A and B, as an array of size 2, where A appears in the 0-th index and B in the 1st index.

Example 1:

Input:
 nums = [3, 5, 4, 1, 1]  
 
Output: [1, 2]  

# Brute force
```ts
function findMissingAndRepeating(nums) {
  let missingNumber = null;
  let repeatingNumber = null;

  const n = nums.length;

  for (let i = 1; i <= n; i++) {
    if (missingNumber !== null && repeatingNumber !== null) break;

    let count = 0;

    for (let j = 0; j < n; j++) {
      if (nums[j] === i) {
        count++;
      }
    }

    if (count === 0) {
      missingNumber = i;
    } else if (count === 2) {
      repeatingNumber = i;
    }
  }

  return { repeatingNumber, missingNumber };
}

const nums = [3, 5, 4, 1, 1];
console.log(findMissingAndRepeating(nums));
```

Time Complexity: O (n^2)

Space Complexity: O(1)

# Better
```ts
function findMissingAndRepeating(nums: number[]): { missing: number; repeating: number } {
  const n = nums.length;
  const count: number[] = new Array(n).fill(0);

  for (const num of nums) {
    count[num - 1]++;
  }

  let missing = -1;
  let repeating = -1;

  for (let i = 0; i < n; i++) {
    if (count[i] === 0) {
      missing = i + 1;
    }

    if (count[i] === 2) {
      repeating = i + 1;
    }
  }

  return { missing, repeating };
}

const nums: number[] = [3, 5, 4, 1, 1];
const result = findMissingAndRepeating(nums);

console.log(result);
```

Time Complexity: O (n)

Space Complexity: O(n)

# Optimal Approach 1
```ts
function findMissingAndRepeating(nums: number[]): { missing: number; repeating: number } {
    const n: number = nums.length;

    const sumExpected: number = (n * (n + 1)) / 2;
    const sumActual: number = nums.reduce((sum, num) => sum + num, 0);

    const sumSquaresExpected: number = (n * (n + 1) * (2 * n + 1)) / 6;
    const sumSquaresActual: number = nums.reduce((acc, num) => acc + num * num, 0);

    const sumDifference: number = sumExpected - sumActual; // missing - repeating
    const sumSquareDifference: number = sumSquaresExpected - sumSquaresActual; // missing^2 - repeating^2

    const sumXY: number = sumSquareDifference / sumDifference; // missing + repeating

    const missing: number = (sumDifference + sumXY) / 2;
    const repeating: number = sumXY - missing;

    return { missing, repeating };
}

// Example usage:
const nums: number[] = [3, 5, 4, 1, 1];
console.log(findMissingAndRepeating(nums)); // { missing: 2, repeating: 1 }
```

Time Complexity: O (n)

Space Complexity: O(1)

# Optimal Approach 2

```ts

function findMissingAndRepeating(
    nums: number[]
): { missing: number; repeating: number } {

    const n: number = nums.length;

    // Step 1: XOR all actual and expected numbers
    const xorActual: number = nums.reduce(
        (acc, num) => acc ^ num,
        0
    );

    let xorExpected: number = 0;

    for (let i = 1; i <= n; i++) {
        xorExpected ^= i;
    }

    // This gives missing ^ repeating
    const xorDifference: number = xorActual ^ xorExpected;

    // Step 2: Find the rightmost differentiating bit
    const rightMostSetBit: number = xorDifference & -xorDifference;

    // Step 3: Divide numbers into two groups using the differentiating bit
    let group0: number = 0;
    let group1: number = 0;

    for (let i = 0; i < n; i++) {

        // Process actual numbers
        if ((nums[i] & rightMostSetBit) === 0) {
            group0 ^= nums[i];
        } else {
            group1 ^= nums[i];
        }

        // Process expected numbers
        const expectedNum: number = i + 1;

        if ((expectedNum & rightMostSetBit) === 0) {
            group0 ^= expectedNum;
        } else {
            group1 ^= expectedNum;
        }
    }

    // Step 4: Identify which number is repeating and which is missing
    let missing: number;
    let repeating: number;

    if (nums.includes(group0)) {
        repeating = group0;
        missing = group1;
    } else {
        repeating = group1;
        missing = group0;
    }

    return { missing, repeating };
}

// Example usage
const nums: number[] = [3, 5, 4, 1, 1];

console.log(findMissingAndRepeating(nums));

// Output:
// { missing: 2, repeating: 1 }
```

Time Complexity: O (n)

Space Complexity: O(1)

```ts
