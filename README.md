
1. How do you play Craps?

First roll two dice. On the come out roll, 7 or 11 wins, 2, 3, or 12 loses, and any other total becomes the point, which you must roll again before rolling a 7.

2. When does a player win?

A player wins on a come out roll of 7 or 11, or by rolling the point again before a 7. A player loses on a come out roll of 2, 3, or 12, or by rolling a 7 before the point.

3. What code components are necessary to build the game?

A Scanner for input, Math random for dice rolls, variables for the game data, a while loop for multiple rounds, if/else statements for the come out and point decisions, a nested while loop for the point phase, and String.equals() for the yes/no answer.

## 4. Where does De Morgan's Law apply to the logic?

It applies to the point phase loop at lines 43 and 53, `!(currentRoll == point || currentRoll == 7)`, which is equivalent to `(currentRoll != point) && (currentRoll != 7)`.

## 5. Truth table based on the game logic

A = roll equals point and B = roll equals 7. The loop only continues when `!(A || B)` is true.

| A | B | `!(A \|\| B)` |
|:---:|:---:|:---:|
| F | F | T |
| F | T | F |
| T | F | F |
| T | T | F |
