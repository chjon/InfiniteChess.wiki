The data for a game piece naturally falls into one of two sets. One set of data holds the definition of a game piece, such as its name, texture, and move set, while the other set of data holds game-specific information, such as its team, direction, and position on the board. Thus, these two sets of data are stored separately.

# The Definition Save Format
## Design specification
The piece definition save format should be able to store each piece's name, texture, and move set, as well as properties like whether the piece is [royal](https://en.wikipedia.org/wiki/Fairy_chess_piece#Special_attributes) and whether it is allowed to be left under attack. The move set should store each of the piece's possible moves, as well as the restrictions and conditions for those moves.

### Piece Properties
* **CheckVulnerable**: If a piece is check-vulnerable, the piece cannot be left in a position where it can be attacked.
* **Name**: This is the name of the game piece for identification.
* **Royal**: If a piece is royal, the survival of the piece determines whether the piece's team has lost.
* **Texture**: This is the image that should be used to represent the game piece.

### Move Properties
* **AttacksFriendlies**: This is whether the move can capture friendly pieces.
* **AttacksEnemies**: This is whether the move can capture enemy pieces.
* **BaseVector**: This is the basic translation vector for moving the piece.
* **CanLeap**: This is whether the piece can be translated through other pieces.
* **ChainedMoves**: This is a set of moves that can be executed immediately after the current one.
* **EndsTurn**: Whether performing this move ends the player's turn.
* **MovesEmpty**: This is whether the piece can move to empty positions.
* **MovesOccupied**: This is whether the piece can move to occupied positions.
* **NthStepRule**: This is a rule for when the move can be used based on how many times the piece has moved.
* **ScalingRule**: This is a rule for how the base vector can be scaled.
* **TargetMoves**: This is a set of moves that are applied to the move's auxiliary pieces.
* **TargettingRule**: This is a rule for selecting auxiliary pieces for the move.
* **XSymmetric**: If the base vector is <x, y> and the move is x-symmetric, both <+x, y> and <-x, y> are possible moves.
* **XYSymmetric**: If the base vector is <x, y> and the move is xy-symmetric, both <x, y> and <y, x> are possible moves.
* **YSymmetric**: If the base vector is <x, y> and the move is y-symmetric, both <x, +y> and <x, -y> are possible moves.

## Design Implementation
**InfiniteChess** currently implements only a subset of the features described in the design specification. Piece definitions are saved in [a definition file](https://github.com/chjon/InfiniteChess/blob/master/res/pieces.def), which saves each definition in the form:
```
"Pawn" {
	100000,0,1
	100000,0,2
	200100,1,1
}
```
In this example, the name of the piece is "Pawn", which is written in quotations and followed by a curly-brace-enclosed set of moves. Each line represents a different move. The first number in the comma-separated list on each line is a concatenation of the move's properties. Each digit of the six-digit number represents a different property.

From left to right,
* 1st digit: **MoveType**: General move-and-attack moves are represented with a 0, move-only moves are represented with a 1, and attack-only moves are represented with a 2.
* 2nd digit: **ScalingRule**: If the digit is 0, the base vector cannot be scaled. Otherwise, it can.
* 3rd digit: **CanLeap**: If the digit is 0, the piece cannot leap. Otherwise, it can.
* 4th digit: **XSymmetric**: If the digit is 0, the move is not x-symmetric. Otherwise, it is.
* 5th digit: **YSymmetric**: If the digit is 0, the move is not y-symmetric. Otherwise, it is.
* 6th digit: **XYSymmetric**: If the digit is 0, the move is not xy-symmetric. Otherwise, it is.

The second number in the comma-separated list on each line is the x-component of the move's base vector. The third number in the comma-separated list on each line is the y-component of the move's base vector.

# The Instance Save Format
**InfiniteChess** does not currently implement a format for saving instances of pieces.