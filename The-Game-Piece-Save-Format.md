The data for a game piece naturally falls into one of two sets. One set of data holds the definition of a game piece, such as its name, texture, and move set, while the other set of data holds game-specific information, such as its team, direction, and position on the board. Thus, these two sets of data are stored separately.

# The Definition Save Format
Game pieces in **InfiniteChess** are generated from game piece definitions that are loaded from [a definition file](https://github.com/chjon/InfiniteChess/blob/master/res/pieces.def). Each definition is uniquely specified by name, and is associated with a set of possible moves.

## Design specification
The piece definition save format should be able to store each piece's name, texture, and move set, as well as properties like whether the piece is [royal](https://en.wikipedia.org/wiki/Fairy_chess_piece#Special_attributes) and whether it is allowed to be left under attack. The move set should store each of the piece's possible moves, as well as the restrictions and conditions for those moves.

### Piece Properties
* **CheckVulnerable**: If a piece is check-vulnerable, the piece cannot be left in a position where it can be attacked.
* **Name**: This is the name of the game piece for identification.
* **Royal**: If a piece is royal, the survival of the piece determines whether the piece's team has lost.
* **Texture**: This is the image that should be used to represent the game piece.

### Move Properties
* **BaseVector**: This is the basic translation vector for moving the piece.
* **CanLeap**: This is whether the piece can be translated through other pieces.
* **ChainedMoves**: This is a set of moves that can be executed immediately after the current one.
* **EndsTurn**: Whether performing this move ends the player's turn.
* **MoveType**: This is whether the move is for moving, for attacking, or for both moving and attacking.
* **NthStepRule**: This is a rule for when the move can be used based on how many times the piece has moved.
* **ScalingRule**: This is a rule for how the base vector can be scaled.
* **TargetMoves**: This is a set of moves that are applied to the move's auxiliary pieces.
* **TargettingRule**: This is a rule for selecting auxiliary pieces for the move.
* **XSymmetric**: If the base vector is <x, y> and the move is x-symmetric, both <+x, y> and <-x, y> are possible moves.
* **XYSymmetric**: If the base vector is <x, y> and the move is xy-symmetric, both <x, y> and <y, x> are possible moves.
* **YSymmetric**: If the base vector is <x, y> and the move is y-symmetric, both <x, +y> and <x, -y> are possible moves.

## Design Implementation
**InfiniteChess** currently implements only a subset of the features described in the design specification.

# The Instance Save Format
**InfiniteChess** does not currently implement a format for saving instances of pieces.