
# Dynamic Array

## Problem Description
The task is to perform two types of queries on a dynamic array.

- Type 1: Append an integer to a sequence.
- Type 2: Find an element from a sequence and update lastAnswer.

## Approach
1. Create N empty sequences.
2. Initialize lastAnswer to 0.
3. Calculate the sequence index using XOR.
4. For Type 1, append the given value to the selected sequence.
5. For Type 2, find the required element and update lastAnswer.
6. Store each answer in the result array.

## Time Complexity
O(N + Q) as the target complexity for the assignment.

## Space Complexity
O(N + Q) for the sequences and stored answers.

## Sample Input
2 5
1 0 5
1 1 7
1 0 3
2 1 0
2 1 1

## Sample Output
7
3

## Language
C
