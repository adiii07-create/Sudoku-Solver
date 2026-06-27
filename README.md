# Sudoku-Solver
A Sudoku Solver implemented in C++ using the Backtracking algorithm. Demonstrates recursion, constraint checking, and efficient problem-solving.

## Features

- Solves any valid 9×9 Sudoku puzzle
- Uses Recursive Backtracking
- Clean and easy-to-understand code
- Time-efficient solution

## Algorithm

The solver follows these steps:

1. Find an empty cell.
2. Try numbers from 1 to 9.
3. Check if placing the number is valid.
4. Recursively solve the remaining puzzle.
5. If no number works, backtrack.

## Time Complexity

Worst Case:

O(9^(n*n))

where n = number of empty cells.

## Space Complexity

O(n)

due to recursion stack.

## Input

Empty cells are represented by **0**.

Example:

5 3 0 0 7 0 0 0 0
6 0 0 1 9 5 0 0 0
0 9 8 0 0 0 0 6 0
...

## Output

Original Sudoku

5 3 0 0 7 0 0 0 0
...

Solved Sudoku

5 3 4 6 7 8 9 1 2
6 7 2 1 9 5 3 4 8
...

## Technologies Used

- C++
- Recursion
- Backtracking
- Arrays

## How to Run

Compile:

```bash
g++ sudoku_solver.cpp -o sudoku
```

Run:

```bash
./sudoku
```

## Author

Aditya Vellanki
