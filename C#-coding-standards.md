# Exemplar code

```
// Performs a binary search recursively
public static int BinarySearchRecursive(int[] items, int searchItem, int first, int last) {
    // If the first marker overtakes the last marker, item not found
    if (first > last) {
        return -1;
    } else {
        int midPoint = (first + last) / 2;
        // If the item is at the midpoint, return midPoint
        if (items[midPoint] == searchItem) {
            return midPoint;
        } else if (searchItem > items[midPoint]) {
            first = midPoint + 1;
            return BinarySearchRecursive(items, searchItem, first, last);
        } else {
            last = midPoint - 1;
            return BinarySearchRecursive(items, searchItem, first, last);
        }
    }
}
```

This exemplar code for C# in the GitHub version should also include the Main() method, initial values and call to BinarySearchRecursive().
