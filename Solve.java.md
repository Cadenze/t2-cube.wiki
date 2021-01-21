Solves a Rubik's Cube with the Beginner's Layer-by-layer (4LLL) method.

### Constructors

* `Solve()` does effin' nothing.
* `Solve(String instructions)` scrambles and solves.
* `Solve(String instructions, boolean solve)` to solve, or not to solve?

### Methods

* *void* `solve()` solves a cube using the beginner's method, with 4-look last layer.
    * *void* `cross()` creates a white cross.
    * *void* `corners()` fills the first layer.
    * *void* `secondLayer()` inserts the second layer.
    * *void* `oll1()` creates a yellow cross.
    * *void* `oll2()` orients the yellow face.
    * *void* `pll1()` permutates the corners.
    * *void* `pll2()` permutates the edges.
    * *void* `alignment()` rotates the top layer to complete the cube.
* *int* `countHTM(String moves)` returns the half turn metric of the given moves.
* *int* `countQTM(String moves)` returns the quarter turn metric of the given moves.
* *int* `countSTM(String moves)` returns the slice turn metric of the given moves.
* *int* `getHTM()` retrieves the current half turn metric.
* *int* `getQTM()` retrieves the current quarter turn metric.
* *int* `getSTM()` retrieves the current slice turn metric.
* *void* `updateMetrics(String moves)` adds to the metrics given a set of moves.