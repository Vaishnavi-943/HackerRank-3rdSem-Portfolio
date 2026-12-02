
# Time Conversion

## Problem Description
Convert a time from 12-hour AM/PM format
to 24-hour format.

## Approach
1. Read the time in HH:MM:SSAM/PM format.
2. Separate hours, minutes, seconds and AM/PM.
3. If it is 12 AM, change the hour to 00.
4. If it is PM and the hour is not 12, add 12.
5. Print the converted time.

## Time Complexity
O(1)

## Space Complexity
O(1)

## Sample Input
07:05:45PM

## Sample Output
19:05:45

## Language
C
