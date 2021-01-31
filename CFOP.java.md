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

* *String* `alignment(int spin, int position)` aligns the the top layer based on a given spin and final position.
* *String* `alignment(int spin0, int spin1, int spin2)` aligns the top layer based on given spins in positions 0, 1, & 2.
* *String* `alignment(boolean parity, int secondPos)` aligns the top layer based on given duplicate parity and the final position for "latter" edge.
* *boolean* `consecutiveDuplicates()` checks whether the next 3 spins have duplicated consecutively (i.e. 112, 122).
* *int* `consecutiveSpins()` returns the next three spins.
* *boolean* `consecutiveTrues()` checks whether the two true parities are next to each other (i.e. L case).
* *boolean* `consecutiveZeroes()` checks whether the two spin 0s are next to each other.
* *boolean* `doubleExistence()` checks whether there exists a true-0 double.
* *int* `edgeSpin()` returns the spins of the corners in the same positions as the true parities.
* *int* `findOnlySpin(int spin)` returns the position of the only corner of given spin.
* *int*[] `findTrue()` returns the position(s) of edges that have true parity.
* *int*[] `findZero()` returns the position(s) of corners that have spin 0.
* *int* `getTrues()` returns the number of true parities.
* *int* `getZeroes()` returns the number of spin 0s.
* *int* `nextSpin()` returns the spin of the corner after the corner with spin 0.
* *int* `relativePosition()` returns the delta position between the second true parity and the (second) spin 0.
* *int* `spinAfter1()` returns the spin of the corner after the corner with spin 1.
* *int* `spinsAfterDouble()` returns the spins of the two corners after a true-0 double.
* *int* `unaccompaniedSpin()` for cases with two true parities, one "accompanied" by a spin 0 in the same position; returns the other spin.

### PLL

`PLL()` stores the state of the cube pre-PLL.

* *String* `alignment(int identifier, int position)` aligns the top layer based on the final position of the pattern.
* *int* `code()` encodes the pattern of all 4 sides.
* *int* `codeSides(int face)` encodes the pattern of the remaining 3 sides.
* *int* `colourIntoNumber(String colour)` returns the colour of a side as a number.
* *int* `findLeftPair()` finds the side which has its left and centre with the same colour.
* *int* `findRightPair()` finds the side which has its centre and right with the same colour.
* *int* `findSkipPair()` finds the side which has its left and right with the same colour.
* *int* `findTriple()` finds the side which has three of the same colour.
* *boolean* `isLeftPair(int face)` checks whether a side has two of the same colour on the left and centre.
* *boolean* `isRightPair(int face)` checks whether a side has two of the same colour on the centre and right.
* *boolean* `isSkipPair(int face)` checks whether a side has two of the same colour on the left and right.
* *boolean* `isTriple(int face)` checks whether a side has three of the same colour.
* *int* `patternEncode(int face)` returns a triple as 1, a skip pair as 2, a left pair as 3, and a right pair as 4.
* *String* `perm(int code)` returns the PLL case.