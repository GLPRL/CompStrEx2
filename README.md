# CompStrEx2

Assignment 2 of the Computer Structure course (Bar-Ilan University, 2022). A short x86-64 assembly program (AT&T syntax, GNU assembler) that practises arithmetic, branching and bit manipulation on a hard-coded integer:

1. Print the number.
2. If it is odd, multiply it by 3 and print the result. If it is even, print the remainder of dividing it by 3.
3. Compare the number's first and third bytes, and print `True` or `False`.
4. Count the bits set to 1, using a loop of shifts and tests, and print the count.

## Build and run

On x86-64 Linux:

```bash
gcc -no-pie main.s -o main
./main
```
