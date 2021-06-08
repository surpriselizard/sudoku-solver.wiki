Welcome to the sudoku-solver wiki!

I am currently working on this project and I will most likely make daily pushes to the main branch with new changes.

TODO:
- need to find a better place for x and y in 'solveInput()' to be incremented.

DONE:
- When backtracking the previously made actions need to be deleted to make room for adjustment
- The value of i needs to be preserved so that backtracking can take place at the right place
- When to apply actions so that compatibility checking is correct
    * Change the graph as we get more actions**
- Fixed a problem with the graph being passed-by-value with 'refreshActions' rather than just changing the inner values.