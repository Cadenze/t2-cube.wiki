Generates scrambles to file.

### Methods

* *static void* `main()` prompts the user.
* *static void* `generate(int lines)` generates a specific amount of scrambles.
* *static void* `generate(int lines, String fileName)` generates a specific amount of scrambles in a designated file.
* *static boolean* `identical(String move1, String move2)` checks whether two moves move identical faces.
* *static boolean* `opposite(String move1, String move2)` checks whether two moves are on opposite faces.
* *static boolean* `opposite(String move1, String move2, String move3)` checks whether three moves are moving two opposite faces.
* *static String* `scramble()` returns a single scramble.
* *static String* `translate(int face, int move)` translates integers into coherent moves.