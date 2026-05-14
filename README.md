# Sort an Array of 0s, 1s and 2s

## Problem Statement

Given an array `arr[]` containing only `0s`, `1s`, and `2s`, sort the array in ascending order without using any built-in sorting algorithm.

---

## Approach

### Counting Method

This approach uses counting to sort the array efficiently.

### Steps

1. Count the number of:
   - `0s`
   - `1s`
   - `2s`

2. Overwrite the original array:
   - First fill all `0s`
   - Then fill all `1s`
   - Finally fill all `2s`

---

## Java Solution

```java
class Solution {
    public void sort012(int[] arr) {

        int count0 = 0, count1 = 0, count2 = 0;

        // Count 0s, 1s, and 2s
        for (int i : arr) {
            if (i == 0) {
                count0++;
            } 
            else if (i == 1) {
                count1++;
            } 
            else if (i == 2) {
                count2++;
            }
        }

        int index = 0;

        // Fill 0s
        for (int i = 0; i < count0; i++) {
            arr[index++] = 0;
        }

        // Fill 1s
        for (int i = 0; i < count1; i++) {
            arr[index++] = 1;
        }

        // Fill 2s
        for (int i = 0; i < count2; i++) {
            arr[index++] = 2;
        }
    }
}
```

---

## Example

### Input

```text
arr = [0, 2, 1, 2, 0]
```

### Output

```text
[0, 0, 1, 2, 2]
```

---

## Time Complexity

```text
O(n)
```

- One pass for counting
- One pass for updating the array

---

## Space Complexity

```text
O(1)
```

No extra array is used.

---

## Concepts Used

- Arrays
- Counting Technique
- Traversal
- In-place Array Modification

---

## Problem Link

https://www.geeksforgeeks.org/problems/sort-an-array-of-0s-1s-and-2s4231/1
