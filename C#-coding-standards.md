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

# Main method

* All C# examples use the `Main` method as their entry point. `Main` can be used for the whole program if the intended use is a basic programming construct. 

* `Main` has the signature: `public static void Main()` as shown in the example below.

```
// The main method is the entry point for all C# programs
public static void Main() {
   int n = 6;
   int result = SumToN(n);
   string output = $"The sum of 1 to {n.ToString()} is {result.ToString()}";
   Console.WriteLine(output);
}
```

# Comment above Main method

`// The Main method is the entry point for all C# programs`

* GitHub - this comment should **always** appear above the `Main` method.
* Platform - this comment should **not** be included in the version on the platform. 

# String formatting

Example: `string output = $"The sum of 1 to {n.ToString()} is {result.ToString()}";`

# Comment for top of GitHub file

The very first lines of code should be the default comment below which explains how to run the C# program. This comment should appear before the first programming statement `using System;`.

```
/*
Raspberry Pi Foundation
Developed to be used alongside Isaac Computer Science,
part of the National Centre for Computing Education
Usage licensed under CC BY-SA 4
 
Note: This file is designed to be copied out and compiled on your machine.
In order for it to compile properly you need to ensure that the project name is the same as the "namespace" in this file.
To run this file you need to:
1. Copy the contents
2. Paste them into the C# IDE of your choice (Visual Studio, for example)
3. Change the namespace to match your project (if necessary)
4. Compile the program
5. Run the program
*/
```
