Solves a cube using the CFOP method, otherwise known as the Fridrich method.

### Constructors

* `CFOP()` does what the government does.
* `CFOP(String sequence)` scrambles and solves.
* `CFOP(String sequence, boolean solve)` scrambles and **might** solve.

### Methods

* *void* `solve()` solves.
* *void* `f2l()` inserts four first two layer pairs.
* *void* `oll()` orients the last layer.
* *void* `pll()` permutes the last layer.
* *void* `alignment()` aligns the last layer.

--------------

## Subclasses

### F2L

`F2L(Corner corner, Edge edge, boolean natural, int iteration)` creates a template to insert selected edge and corner into positions 4.

* *String* `alignCorner(int position)` returns the moves needed to move corner into position.
* *String* `alignEdge(int position)` same, but for edges.
* *int* `deltaParitySpinCode()` returns delta position, parity, and spin of a pair.
* *String* `extraction(int position)` returns the moves needed to extract a corner and/or an edge into the U layer.
* *int* `extractionCode()` indicates the need for extraction of edge or corner before insertion (2 in either place).
* *int* `getCornerPosition()` retrieves the position of the corner.
* *int* `getEdgePosition()` retrieves the position of the edge.
* *int* `getIteration()` retrieves how many pairs have been inserted before this.
* *int* `paritySpinCode()` returns the parity and the spin of a pair.

### OLL

`OLL()` stores the state of the cube pre-OLL.

* *boolean* `consecutiveDuplicates()` checks whether the next 3 spins have duplicated consecutively (i.e. 112, 122).
* *int* `consecutiveSpins()` returns the next three spins.
* *boolean* `consecutiveTrues()` checks whether the two true parities are next to each other (i.e. L case).
* *boolean* `consecutiveZeroes()` checks whether the two spin 0s are next to each other.
* *int* `nextSpin()` returns the spin of the corner after the corner with spin 0.
* *int* `relativePosition()` returns the delta position between the second true parity and the (second) spin 0.
* *int* `spinsAfterDouble()` 
* *int* `unaccompaniedSpin()` for cases with two true parities, one "accompanied" by a spin 0 in the same position; returns the other spin.