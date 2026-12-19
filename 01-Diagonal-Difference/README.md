
# Diagonal Difference

## Problem
Calculate the absolute difference between the sums of the two diagonals of a square matrix.

**Platform:** HackerRank  
**Difficulty:** Easy  
**Language:** C  
**Topic:** 2D Arrays

## Approach
1. Read the size of the square matrix.
2. Calculate the sum of the primary diagonal using `arr[i][i]`.
3. Calculate the sum of the secondary diagonal using `arr[i][n - 1 - i]`.
4. Find the absolute difference between both sums using `abs()`.

## Complexity Analysis
- **Time Complexity:** O(n²) — Reading the matrix takes O(n²), while diagonal calculation takes O(n).
- **Space Complexity:** O(n²) — The matrix is stored in a 2D array.

## Sample Input
3
11 2 4
4 5 6
10 8 -12

## Sample Output
15

## Status
Solved – Accepted
