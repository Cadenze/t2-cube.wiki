**The position of a cubelet** dictates how each individual component resides on the surface of the cube. It describes where each piece is slotted, and is one of the most important components in describing a cube.

There are two general ways to describe a Rubik's Cube in code. The first is to treat each face as 9 colour blocks, with each move directly altering these colours; this method is useful for identifying patterns and executing algorithms, but has its limitations when it comes to "intuitively" solving a cube. The second way is to treat a cube as 8 distinct corners and 12 distinct edges, with each move changing the positions of these cubelets.

The positions for corners are defined by the following rules:
1. Corners are counted with white facing top side.
2. In a solved state, the position that the WHITE_BLUE_RED edge occupies is 0.
3. Corners with a white side are counted incrementally counterclockwise.
4. Replace white with yellow to obtain the order of the last 4 corners.

The positions for edges are defined by the following rules:
1. Edges are counted with white facing top side.
2. In a solved state, the position that the WHITE_RED edge occupies is 0.
3. Edges with a white side are counted incrementally counterclockwise.
4. The second layer, starting with RED_BLUE are then counted incrementally counterclockwise.
5. Replace white with yellow to obtain the order of the last 4 edges.