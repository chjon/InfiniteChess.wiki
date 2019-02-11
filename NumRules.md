A `NumRule` defines a comparison that should be performed with a value. It is composed of an operator and a value.

# Save Format
`NumRule`s are represented in `.def` and `.chess` files by concatenating an [operator](#operators) with a [value](#values).

## Operators
There are six valid operators:

| Symbol | Meaning                  |
|--------|--------------------------|
| =      | Equal                    |
| !=     | Not equal                |
| <      | Less than                |
| >      | Greater than             |
| <=     | Less than or equal to    |
| >=     | Greater than or equal to |

## Values
The value for a `NumRule` is represented by an integer value.