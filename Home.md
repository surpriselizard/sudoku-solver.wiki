Welcome to the sudoku-solver wiki!

I am currently working on this project and I will most likely make daily pushes to the main branch with new changes.

TODO:
- It seems a infinite loop is going on when the algorithm needs to backtrack

DONE:
- Removing Actions
- When to apply actions so that compatibility checking is correct
    * Change the graph as we get more actions**
- Fixed a problem with the graph being passed-by-value with 'refreshActions' rather than just changing the inner values.