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

# Naming conventions

|  | Guidance | Example |
|-- | -- | -- |
|Namespace | Always IsaacCodeSamples (PascalCase) |
|Class | Concept name in PascalCase | BinarySearch |
|Methods | Name should reflect the purpose of the method in PascalCase | BinarySearchRecursive |
|Parameters | camelCase | totalPay |
|Variables | camelCase | totalPay |
|Constants | Constants should be declared const and use PascalCase | HourlyRate |
|Strings | Must use double quotes | "Hello world"  | 
|Characters | Must use single quotes | 'H'   |

# Spaces

* Single space between closing parentheses and new curly brace
* No space between function identifier and parameter list
* Single space either side of operators
* Single space after commas in lists
* Two lines between functions (or methods)
* Use white space (single line) within function if it helps readability

# Brackets

* Open curly brace goes on the same line as preceding construct (function, if statement, loop, etc), with a space between closing parentheses and new curly brace
* Closing brace goes on a new line
* `else` statements are on the same line as the closing curly brace for the preceding block

# Comments

* Single line comment (//) above function with important information about the function
* All comments: Space after "//", capital letter at start and no full stop

