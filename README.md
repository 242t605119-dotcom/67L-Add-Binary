# LeetCode 67 – Add Binary

Given two binary strings `a` and `b`, return their sum as a binary string.

## Example

### Input

```text
a = "11"
b = "1"
```

### Output

```text
"100"
```

### Input

```text
a = "1010"
b = "1011"
```

### Output

```text
"10101"
```

## Approach

I start adding the binary digits from the rightmost side.

For every position:

* Add the digits from both strings.
* Add the carry from the previous position.
* Store the remainder as the current binary digit.
* Carry the remaining value to the next position.

The process continues until all digits and the carry are handled.

## Complexity

* **Time Complexity:** `O(N)`
* **Space Complexity:** `O(N)`

## Language

**Python**

## LeetCode

**Problem:** 67. Add Binary
**Difficulty:** Easy
**Topic:** String, Math, Binary

## Author

T.Nandhini
