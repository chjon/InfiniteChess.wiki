**InfiniteChess** saves its resources in `.def` and `.chess` files. Both of these formats are based heavily on [lists](#lists). Lines starting with a `#` character are treated as comments, and are ignored when loading a file. Whitespace characters (including newlines) are also ignored when loading a file.

# Definitions
Definitions are stored in `.def` files. Namely, **InfiniteChess** loads piece definitions from the `pieces.def` file in the resources directory. A `.def` file consists of a single list of [piece definitions](#piece-definitions).

## Piece Definitions
A piece definition is a list of three elements which describe a piece's properties:
1. The first element is a string of alphanumeric characters which represent the piece's name.
2. The second element is a string of two binary digits.
* The first bit represents whether the piece is vulnerable to [checks](https://en.wikipedia.org/wiki/Check_%28chess%29).
* The second bit represents whether the piece is [royal](https://en.wikipedia.org/wiki/Fairy_chess_piece#Special_attributes).
3. The third element is a list of [move definitions](#move-definition).

A piece's texture is defined based on its name. **InfiniteChess** will search for a `.PNG` image file with the same name as the piece to be used as the piece's texture.

## Move Definition
A move definition is a list of eight elements which describe a move's properties:
1. The first element is an integer, which is the move's identification number.
2. The second element is a [vector](#vectors), which represents the base translation vector for the move.
3. The third element is a string of four binary digits.
* The first bit represents whether executing the move ends the team's turn.
* The second bit represents whether the move is symmetrical in the line x = 0; i.e., whether the x-component can change signs.
* The third bit represents whether the move is symmetrical in the line y = 0; i.e., whether the y-component can change signs.
* The fourth bit represent whether the move is symmetrical in the line y = x; i.e., whether the x and y components can be exchanged.
4. The fourth element is a list of move identification numbers, representing moves that can be executed after this one.
5. The fifth element is a list of [numRules](#numrules), representing the number of times the piece must jump over another piece in order to execute this move.
6. The sixth element is a list of numRules, representing the integer multiple of the base vector that must be made in order to execute this move.
7. The seventh element is a list of numRules, representing the number of times that the piece must have moved in order to execute this move.
8. The eighth element is a list of targeting rules, representing conditions that must be met in order to execute this move.

## NumRules
A `NumRule` defines a comparison that should be performed with a value. NumRules are represented in by concatenating an [operator](#operators) with an integer value.

### Operators
There are six valid operators:

| Symbol | Meaning                  |
|--------|--------------------------|
| `=`    | Equal                    |
| `!=`   | Not equal                |
| `<`    | Less than                |
| `>`    | Greater than             |
| `<=`   | Less than or equal to    |
| `>=`   | Greater than or equal to |

## Targeting Rules
A `TargetingRule` describes a condition that must be met in order to make a move. Targeting rules are represented by a list of four elements:
1. The first element is a vector that describes the position of interest relative to a move marker.
2. The second element is a string representing the type of piece that must be at the targeted position in order to execute the move. The string can either be the desired piece type's name, or one of three special values:
* The `*` character selects all pieces, including empty tiles.
* The `+` character selects all pieces, excluding empty tiles.
* The `!` character only selects empty tiles.

| Symbol | Meaning                                    |
|--------|--------------------------------------------|
| `*`    | Selects all pieces, including empty tiles. |
| `+`    | Selects all pieces, excluding empty tiles. |
| `!`    | Only selects empty tiles.                  |

3. The third element is the set of all the conditions that the selected piece must meet. It is represented by a list of [data specifiers](#data-specifiers). If the selected piece is an empty tile, these conditions are ignored.
4. The fourth element is a list of [transformation rules](#transformation-rules), which represent the action that the targeted piece must perform when the move is executed.

### Data Specifiers
A data specifier describes the properties that a piece must have in order to be selected by a targeting rule. Data specifiers are represented by a list of two elements:
1. The first element is the name of the criterion to check. There are three values that are currently supported:

| Symbol     | Meaning                                                                                             |
|------------|-----------------------------------------------------------------------------------------------------|
| `LastMove` | The index of a piece's previous move. If a piece has not yet moved, `LastMove` takes the value `-1`.|
| `NumMoves` | The number of times that a piece has moved. This can have any non-negative integer value.           |
| `SameTeam` | Whether the targeted piece is on the same team as the piece that is selected for moving. If the pieces are on the same team, this takes the value `1`. Otherwise, it takes the value `0`.                                     |

2. The second element is a [NumRule](#NumRules) that the first element must satisfy.

### Transformation Rules
Transformation rules represent actions that the targeted piece must take if the move is executed. A transformation rule is represented by a list of two elements:
1. The first element is the name of the action to perform.
2. The second element is a string which represents additional arguments for performing the action specified by the first element. If no additional arguments are required, the second element should be an empty string.

There are three actions that can be specified:

| Action    | Arguments          | Meaning                                                     |
|-----------|--------------------|-------------------------------------------------------------|
| `move`    | [Vector](#vectors) | Indicates that the targeted piece should be moved.          |
| `destroy` | None               | Indicates that the targeted piece should be destroyed.      |
| `nothing` | None               | Indicates that nothing should happen to the targeted piece. |

# Game Instances
Instances of games are stored in `.chess` files. Namely, **InfiniteChess** loads game instances from the `input.def` file in the saves directory. A `.chess` file consists of a single list of three elements:
1. The first element is a list of [teams](#teams), listed in the order in which they move.
2. The second element is a non-negative integer representing the team that should make the next move.
3. The third element is a list of pieces.

## Teams
A team is represented by a list of three elements.
1. The first element is a non-negative integer which represents the team's identification number.
2. The second element is the team's name, which is represented by a string.
3. The third element is the team's [colour](#colours), which is applied to all of the team's pieces.

### Colours
Colours are stored in the RGBA format, and are represented by a list of four integers in the range `[0, 255]`:
1. The first element represents the red component of the colour.
2. The second element represents the green component of the colour.
3. The third element represents the blue component of the colour.
4. The fourth element is the colour's alpha value, which represents its opacity.

## Pieces
A piece is represented by a list of six elements:
1. The first element is a string which represents the piece's type. This string must match the name of a definition in the `pieces.def` file.
2. The second element is a non-negative integer which represents the piece's team. This integer must match the identification number of one of the teams defined earlier in the `.chess` file.
3. The third element is a [vector](#vectors) which represents the piece's position on the board. Only one piece can be defined at each board position.
4. The fourth element is an integer in the range [0, 3], which represents the direction that the piece faces.

| Value | Direction |
|-------|-----------|
| `0`   | Up        |
| `1`   | Down      |
| `2`   | Left      |
| `3`   | Right     |

5. The fifth element is a non-negative integer that represents the number of moves that the piece has made.
6. The sixth element is an integer that represents the piece's previous move. It should match the index of the last move. If the piece has not moved, this value should be `-1`.

# Shared Structures
## Lists
Lists are a way of grouping data. In `.def` and `.chess` files, lists can hold either items of data or other lists.

The `[` and `]` characters are used to define the beginning and end of a list respectively. The `,` character is used as a separator character to separate list elements. Importantly, there must be a separator character after every element of a list, including the last element of the list.

## Vectors
Vectors are represented by a list of two integers. The first element of the list represents the vector's x-component, and the second element of the list represents the vector's y-component.