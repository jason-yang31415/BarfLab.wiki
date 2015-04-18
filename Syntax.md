# Equations
Equations are defined by the `EQ` keyword.

`EQ [equation]`

An equation file without an equation definition will return an error.

An equation must contain an = sign and at least one variable.

Operations include +, -, *, and /. Parentheses can be used to group sections of the equation for order of operations. Spaces will be removed, so spacing between characters is allowed.

## Example:

`EQ (X+12) / 4= 7 +2*9`



# Variables
Variables are defined by the following:

`def [variable name] (v / k / eq) [value]`

The `def` keyword indicates a variable definition, which is followed by the variable name. The third parameter is either `v`, `k`, or `eq`. `k` indicates that the variable is a constant, `v` indicates that it is a variable, and `eq` indicates that it is the solution of another equation (essentially plugging that equation into this equation). The `[value]` parameter defines the value of the variable, which only applies to constants and equation solutions. For `k`, `[value]` is an expression, while for `eq`, `[value]` is an equation.

## Examples:

### Defining Solvable Variables

`def x v`

`x` is a solvable variable.

### Defining Constants

`def a k 6.02*10^23`

`a` is a constant, 6.02*10^23 (Avogadro's number).

### Defining Equation Solutions

`def n eq x + 1 = 2 ^ 6`

`n` is the solution to `x + 1 = 2 ^ 6` which is 63. This is useful for simple substitution of one equation into another.

### Defining Equation Solutions from File

`def z eq \C:/BarfLab/eq/equation.eq`

`z` is the solution to the .eq file at `C:/BarfLab/eq/equation.eq`. The link to the file is indicated by a backslash (`\`) before the link. This is useful for more complex equations that require their own variable definitions.