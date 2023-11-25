# Variables
Any number that appears as a part of an expression alongside keywords is a variable. These numbers do not have fixed values like in many other programming languages, and can be reassigned new values. 
Numbers may be assigned any value representable by a floating-point number, but you may not intially declare a variable with a decimal place.

## Pointers
If a northern star (*) appears before a variable, the variable is instead trated as a 'pointer'. Similar to their C/C++ counterparts, they 'point' to something. Unlike their low-level variant, however, they point to another number rather than a memory address. for instance, say 
>4=3

And then

>3=2

If you read the value of 4 it would still be three, but the value of *4 would be the value of 3, which is equal to 2.