
# Sparse Arrays

## Problem Description
Given a collection of strings and queries,
find how many times each query string
appears in the collection.

## Approach
1. Read all input strings.
2. Store each string in a hash table.
3. Increase its frequency when it appears again.
4. Read the query strings.
5. Search the hash table for each query.
6. Print the frequency or 0 if not found.

## Time Complexity
O(N + Q) expected, assuming bounded string
length and a well-distributed hash table.

## Space Complexity
O(N)

## Sample Input
4
aba
baba
aba
xzxb
3
aba
xzxb
ab

## Sample Output
2
1
0

## Language
C
