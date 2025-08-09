# You can find the maximum value in an integer array in Java using a one-liner with Arrays.stream() and max().
 Here's the code: 
***

## **`int max = Arrays.stream(array).max().orElseThrow();`**
***


# You can reverse a string in Java in a single line using the StringBuilder class:
***

## **`String reversed = new StringBuilder(s).reverse().toString();`**
***

# List to array
`List<Double> medians = new ArrayList<>(); `
`double[] arr = medians.stream().mapToDouble(Double::doubleValue).toArray();`


# Collections.binarySearch()
_Collections.binarySearch() is a utility method in Java provided by the java.util.Collections class. It is used to search for a specific element in a sorted list using the binary search algorithm._

✅ Requirements
* The list must be sorted in ascending order.
* If the list is not sorted, the result is undefined.

Return Value
* If the key is found, it returns the index of the key.
* If the key is not found, it returns (-(insertion point) - 1), where:
* Insertion point = index where the element should be inserted to keep the list sorted.

~~~
import java.util.*;
public class BinarySearchExample {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(1, 3, 5, 7, 9);
        int index = Collections.binarySearch(list, 5);
        System.out.println("Index of 5: " + index);  // Output: 2
        int notFound = Collections.binarySearch(list, 4);
        System.out.println("Index of 4: " + notFound); // Output: -3
    }
}
~~~


`4 is not in the list, and it should be inserted at index 2 to maintain order. So return is -(2) - 1 = -3.`


