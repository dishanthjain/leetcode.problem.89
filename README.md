# leetcode.problem.89

The formula to generate Gray Code is:
\[
Gray(i) = i \oplus (i >> 1)
\]

- i represents the current number.
- i >> 1 shifts the bits one position to the right.
- ^ (XOR) combines both values.
- This formula guarantees that consecutive numbers differ by exactly one bit.
