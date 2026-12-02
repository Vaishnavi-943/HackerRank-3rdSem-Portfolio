# Diagonal Difference

**Platform:** HackerRank  
**Language:** C  
**Topic:** 2D Arrays / Matrices  
**Difficulty:** Easy

## Problem Description
Calculate the absolute difference between the sums of the primary and secondary diagonals of a square matrix.

## Approach
1. Initialize two variables: primary and secondary.
2. Traverse the matrix using a loop.
3. Add `arr[i][i]` to the primary diagonal sum.
4. Add `arr[i][n-1-i]` to the secondary diagonal sum.
5. Return the absolute difference between both sums.

## Complexity Analysis
- **Time Complexity:** O(N)
- **Auxiliary Space Complexity:** O(1)

## Sample Input
```text
3
11 2 4
4 5 6
10 8 -12
```

## Sample Output
```text
15
```
