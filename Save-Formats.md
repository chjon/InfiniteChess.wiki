InfiniteChess saves its resources in `.def` and `.chess` files. Both of these formats are based heavily on [lists](#lists). Lines starting with a `#` character are treated as comments, and are ignored when loading a file. Whitespace characters (including newlines) are also ignored when loading a file.

# Definitions
Definitions are stored in `.def` files. Namely, InfiniteChess loads piece definitions from the `pieces.def` file in the resources directory. A `.def` file consists of a single list of [piece definitions](#piece-definition).

## Piece Definition
A piece definition is a list of three elements which describe a piece's properties:
1. The first element is a string of alphanumeric characters which represent the piece's name.
2. The second element is a string of two binary digits.
* The first bit represents whether the piece is vulnerable to [checks](https://en.wikipedia.org/wiki/Check_%28chess%29).
* The second bit represents whether the piece is [royal](https://en.wikipedia.org/wiki/Fairy_chess_piece#Special_attributes).
3. The third element is a list of [move definitions](#move-definition).

## Move Definition
A move definition is a list of eight elements which describe a move's properties:
1. The first element is an integer, which is the move's identification number.
2. The second element is a vector, which represents the base translation vector for the move.
3. The third element is a string of four binary digits.
* The first bit represents whether executing the move ends the team's turn.
* The second bit represents whether the move is symmetrical in the line x = 0; i.e., whether the x-component can change signs.
* The third bit represents whether the move is symmetrical in the line y = 0; i.e., whether the y-component can change signs.
* The fourth bit represent whether the move is symmetrical in the line y = x; i.e., whether the x and y components can be exchanged.
4. The fourth element is a list of move identification numbers, representing moves that can be executed after this one.
5. The fifth element is a list of numRules, representing the number of times the piece must jump over another piece in order to execute this move.
6. The sixth element is a list of numRules, representing the integer multiple of the base vector that must be made in order to execute this move.
7. The seventh element is a list of numRules, representing the number of times that the piece must have moved in order to execute this move.
8. The eighth element is a list of targeting rules, representing conditions that must be met in order to execute this move.

# Game Instances
TODO

# Lists
Lists are a way of grouping data. In `.def` and `.chess` files, lists can hold either items of data or other lists.

The `[` and `]` characters are used to define the beginning and end of a list respectively. The `,` character is used as a separator character to separate list elements. Importantly, there must be a separator character after every element of a list, including the last element of the list.