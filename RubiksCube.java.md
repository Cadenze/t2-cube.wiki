Emulates a Rubik's Cube as 6 separate faces. Scramble optional.

### Constructors

* `RubiksCube()` creates a goddamned 3x3 cube. Solved.
* `RubiksCube(String instructions)` creates a cube, scrambled by the instructions given.

### Methods

* *boolean* `compareCells(int face, int cell1, int cell2)` compares the colours of two cells on the same face.
* *boolean* `compareCells(int face1, int cell1, int face2, int cell2)` compares the colours of two cells.
* *String* `compileCell(int face, int cell)` generates the colour of a cell.
* *String*[][] `compileCube()` generates 6 arrays representing the colours of the cube.
* *String*[] `compileFace(int face)` generates an array of colours.
* *int* `findCentre(String colour)` finds the face of a centre.
* *int* `findCorner(Corner cubelet)` finds the position of a corner.
* *int* `findCorner(Corner cubelet, int start, int stop)` fancy findCorner with search parameters.
* *int* `findEdge(Edge cubelet)` finds the position of an edge.
* *int* `findEdge(Edge cubelet, int start, int stop)` fancy findEdge with search parameters.
* *String* `getCentre(int face)` get centre from face.
* *Corner* `getCorner(int position)` get corner from position.
* *Edge* `getEdge(int position)` get edge from position.
* *boolean* `getParity(int position)` get parity from position.
* *int* `getSpin(int position)` get spin from position.
* *void* `move(String move)` moves a cube by a single Singmaster notated move.
* *void* `moves(String moves)` multiple "move"s.
* *void* `printCube()` outputs to console the colours of a cube as a net.
* *String* `toString()` returns the colours of a cube in a single line.
* *String* `toString(int face)` returns the colours of a single face in a line.
* *String* `toString(int face, int cell)` returns the colour of a specific cell.