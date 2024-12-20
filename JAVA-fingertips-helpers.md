You can find the maximum value in an integer array in Java using a one-liner with Arrays.stream() and max().
 Here's the code:
`int max = Arrays.stream(array).max().orElseThrow();`