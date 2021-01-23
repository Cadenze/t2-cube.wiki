**The position of a cubelet** dictates how each individual component resides on the surface of the cube. It describes where each piece is slotted, and is one of the most important components in describing a cube.

There are two general ways to describe a Rubik's Cube in code. The first is to treat each face as 9 colour blocks, with each move directly altering these colours; this method is useful for identifying patterns and executing algorithms, but has its limitations when it comes to "intuitively" solving a cube. The second way is to treat a cube as 8 distinct corners and 12 distinct edges, with each move changing the positions of these cubelets.

The positions are defined for corners