# Syntax
## Equations
Equations are defined by the `EQ` keyword.

`EQ [equation]`

An equation file without an equation definition will return an error.

An equation must contain an = sign and at least one variable.

Operations include +, -, *, and /. Parentheses can be used to group sections of the equation for order of operations. Spaces will be removed, so spacing between characters is allowed.

Example:

`EQ (X+12) / 4= 7 +2*9`