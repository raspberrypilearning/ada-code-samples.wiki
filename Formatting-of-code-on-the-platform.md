# Summary

* Inline code - any single lines of code or pseudocode should be written inside a content block.
* Code segment - a code segment is a small part of a program. The code must be inside a tabbed code block. **Only show lines that are strictly needed to illustrate the learning objective**.
* Complete subroutine(s) - the code should be inside of a main() or appropriately named function.
* Quick questions must be inside a tabbed code block so the “Pseudocode” heading is displayed.
* GitHub - all code will be within a main() function or appropriately named function. The program must be complete. 

# Inline code

A single line of code or pseudocode should be written inline inside a content block using the triple backticks to start and end the statement e.g.
```PRINT("Hello pseudocode")```

# Code segments

Code segments are lines of code that would form **part** of a subroutine. These are generally used only in programming concepts where a specific structure (such as selection) is discussed. In any content that references the code, the content should use the term “code segment” or “code example” but not “subroutine” or “program”. If it is to be considered as a program or subroutine, follow the style guide in the subroutines section (below). 

* A segment of code does **not** need to be inside a subroutine. You need provide only the lines of code that are strictly needed to illustrate the learning objective (no extra inputs or outputs)
* Variables may be set with test data to illustrate a concept e.g. age = 18  
* Code segments must be inside a tabbed block where the tab title is the name of the language e.g. Pseudocode
* The Github link must reference a version of the code that can be downloaded and run. This means that extra code must be provided to make the program viable (see GitHub section below).

# Subroutines

A subroutine should contain **all** of the lines of code needed for the subroutine to make sense. In content you can refer to a subroutine, function or procedure as appropriate. Remember to focus on the CS distinction between procedures and functions, and use the term subroutine if clearer. 

* In pseudocode, the keywords PROCEDURE or FUNCTION should be used (not SUBROUTINE)
* A subroutine must be in a main() function/procedure or appropriately named function/procedure. 
* If there is more than one subroutine, main() should appear first in pseudocode and in C#. In Python main() should be the last function. 
* The subroutine does not need to be called unless showing this is necessary to meet a learning objective. However, the explanation should make it clear that the subroutine would need to be called. 
* Subroutine programs must be inside a tabbed code block, where the tab block title is the name of the language e.g. Pseudocode, Python, or C#.

# Code on GitHub compared to code on the platform

Some of the examples on the platform are code segments, which are lines of code that would form **part** of a subroutine. These are generally used only in programming concepts where a specific structure (such as selection) is discussed. 

However, the code on GitHub should be a complete program that can be downloaded and run. This means that code may look different to the code on the platform, for example:

* The code is within named subroutines or at the very least a main() subroutine
* Input or output commands have been added to make the program more useable
* Test data that allows the user to run the program e.g. an array of data to use in a binary search

