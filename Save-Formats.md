InfiniteChess saves its resources in `.def` and `.chess` files. Both of these formats are based heavily on [lists](#lists). Lines starting with a `#` character are treated as comments, and are ignored when loading a file. Whitespace characters (including newlines) are also ignored when loading a file.

# Lists
Lists are a way of grouping data. In `.def` and `.chess` files, lists can hold either items of data or other lists.

The `[` and `]` characters are used to define the beginning and end of a list respectively. The `,` character is used as a separator character to separate list elements. Importantly, there must be a separator character after every element of a list, including the last element of the list.

# Definitions
Definitions are stored in `.def` files. Namely, InfiniteChess loads piece definitions from the `pieces.def` file in the resources directory. A `.def` file consists of a single [list](#lists) of [piece definitions](#piece-definition).

## Piece Definition
A piece definition is a list of three elements which describe a piece's properties.

The first element is a string of alphanumeric characters which represent the piece's name.
The second element is two binary digits. The first bit represents whether the piece is vulnerable to [checks](https://en.wikipedia.org/wiki/Check_%28chess%29), and the second bit represents whether the piece is [royal](https://en.wikipedia.org/wiki/Fairy_chess_piece#special_attributes).
The third element is a list of move definitions.

# Game Instances
TODO