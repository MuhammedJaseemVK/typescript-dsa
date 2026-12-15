# Koko eating bananas

A monkey is given n piles of bananas, where the 'ith' pile has nums[i] bananas. An integer h represents the total time in hours to eat all the bananas.

Each hour, the monkey chooses a non-empty pile of bananas and eats k bananas. If the pile contains fewer than k bananas, the monkey eats all the bananas in that pile and does not consume any more bananas in that hour.

Determine the minimum number of bananas the monkey must eat per hour to finish all the bananas within h hours.

Example 1:
Input: n = 4, nums = [7, 15, 6, 3], h = 8

Output: 5

Explanation: If Koko eats 5 bananas/hr, he will take 2, 3, 2, and 1 hour to eat the piles accordingly. So, he will take 8 hours to complete all the piles.  

Example 2:
Input: n = 5, nums = [25, 12, 8, 14, 19], h = 5

Output: 25

Explanation: If Koko eats 25 bananas/hr, he will take 1, 1, 1, 1, and 1 hour to eat the piles accordingly. So, he will take 5 hours to complete all the piles

# Brute force
```ts
function minimumRateToEatBananas(nums: number[], h: number): number {

  let maxBananas = Math.max(...nums);

  for (let k = 1; k <= maxBananas; k++) {

    let hourSum = 0;

    for (let i = 0; i < nums.length; i++) {
      hourSum += Math.ceil(nums[i] / k);

      if (hourSum > h) {
        break;
      }
    }

    if (hourSum <= h) {
      return k;
    }
  }

  return maxBananas;
}

// Example 1
const nums1 = [7, 15, 6, 3];
const h1 = 8;

console.log(minimumRateToEatBananas(nums1, h1)); // 5

// Example 2
const nums2 = [25, 12, 8, 14, 19];
const h2 = 5;

console.log(minimumRateToEatBananas(nums2, h2)); // 25

// Example 3
const nums3 = [30, 11, 23, 4, 20];
const h3 = 6;

console.log(minimumRateToEatBananas(nums3, h3)); // 23
```
Time Complexity: O(N × max(nums))

Space Complexity: O(1)

# Optimal - Binary search
```ts
function minimumRateToEatBananas(nums: number[], h: number): number {

  let left = 1;
  let right = Math.max(...nums);

  while (left <= right) {
    const middle = left + Math.floor((right - left) / 2);

    const hourSum = nums.reduce(
      (acu, cur) => acu + Math.ceil(cur / middle),
      0
    );

    if (hourSum <= h) {
      right = middle - 1;
    } else {
      left = middle + 1;
    }
  }

  return left;
}

// Example 1
const nums1 = [7, 15, 6, 3];
const h1 = 8;

console.log(minimumRateToEatBananas(nums1, h1)); // 5

// Example 2
const nums2 = [25, 12, 8, 14, 19];
const h2 = 5;

console.log(minimumRateToEatBananas(nums2, h2)); // 25

// Example 3
const nums3 = [30, 11, 23, 4, 20];
const h3 = 6;

console.log(minimumRateToEatBananas(nums3, h3)); // 23
```
Time Complexity: O(N × log(max(nums)))

Space Complexity: O(1)
