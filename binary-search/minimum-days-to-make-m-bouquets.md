# Minimum days to make M bouquets

Given n roses and an array nums where nums[i] denotes that the 'ith' rose will bloom on the nums[i]th day, only adjacent bloomed roses can be picked to make a bouquet. Exactly k adjacent bloomed roses are required to make a single bouquet. Find the minimum number of days required to make at least m bouquets, each containing k roses. Return -1 if it is not possible.

Example 1:
Input: n = 8, nums = [7, 7, 7, 7, 13, 11, 12, 7], m = 2, k = 3

Output: 12

Explanation: On the 12th the first 4 flowers and the last 3 flowers would have already bloomed. So, we can easily make 2 bouquets, one with the first 3 and another with the last 3 flowers.

Example 2:
Input: n = 5, nums = [1, 10, 3, 10, 2], m = 3, k = 2

Output: -1

Explanation: If we want to make 3 bouquets of 2 flowers each, we need at least 6 flowers. But we are given only 5 flowers, so, we cannot make the bouquets.

# Brute force
```ts
function roseGarden(n: number, nums: number[], k: number, m: number): number {
    if (m * k > n) {
        return -1;
    }

    const maxBloomDay = Math.max(...nums);

    for (let day = 1; day <= maxBloomDay; day++) {
        let bouquetCount = 0;
        let adjacentBloomedFlowerCount = 0;

        for (let i = 0; i < n; i++) {
            if (nums[i] <= day) {
                adjacentBloomedFlowerCount++;
            } else {
                adjacentBloomedFlowerCount = 0;
            }

            if (adjacentBloomedFlowerCount === k) {
                bouquetCount++;
                adjacentBloomedFlowerCount = 0;
            }

            if (bouquetCount === m) {
                return day;
            }
        }
    }

    return -1;
}

// Example 1
const n1 = 8;
const nums1 = [7, 7, 7, 7, 13, 11, 12, 7];
const m1 = 2;
const k1 = 3;

console.log(roseGarden(n1, nums1, k1, m1)); // 13

// Example 2
const n2 = 5;
const nums2 = [1, 10, 3, 10, 2];
const m2 = 3;
const k2 = 2;

console.log(roseGarden(n2, nums2, k2, m2)); // -1

// Example 3
const n3 = 5;
const nums3 = [1, 10, 3, 10, 2];
const m3 = 3;
const k3 = 1;

console.log(roseGarden(n3, nums3, k3, m3)); // 3
```
Time Complexity: O(N × max(nums))

Space Complexity: O(1)

# Optimal
```ts

function minimumDays(n: number, nums: number[], k: number, m: number): number {
    if (m * k > n) {
        return -1;
    }

    function canMakeBouquets(nums: number[], k: number, m: number, day: number): boolean {
        let bouquetCount = 0;
        let consecutiveBloomedRoses = 0;

        for (let i = 0; i < nums.length; i++) {
            if (nums[i] <= day) {
                consecutiveBloomedRoses++;
            } else {
                consecutiveBloomedRoses = 0;
            }

            if (consecutiveBloomedRoses === k) {
                bouquetCount++;
                consecutiveBloomedRoses = 0;
            }

            if (bouquetCount === m) {
                return true;
            }
        }

        return false;
    }

    const maxBloomDay = Math.max(...nums);

    let low = 1;
    let high = maxBloomDay;

    while (low <= high) {
        const mid = low + Math.floor((high - low) / 2);

        if (canMakeBouquets(nums, k, m, mid)) {
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }

    return low;
}

// Example 1
const n1 = 8;
const nums1 = [7, 7, 7, 7, 13, 11, 12, 7];
const m1 = 2;
const k1 = 3;

console.log(minimumDays(n1, nums1, k1, m1)); // 13

// Example 2
const n2 = 5;
const nums2 = [1, 10, 3, 10, 2];
const m2 = 3;
const k2 = 2;

console.log(minimumDays(n2, nums2, k2, m2)); // -1

// Example 3
const n3 = 5;
const nums3 = [1, 10, 3, 10, 2];
const m3 = 3;
const k3 = 1;

console.log(minimumDays(n3, nums3, k3, m3)); // 3
```
Time Complexity: O(log N × max(nums))

Space Complexity: O(1)
