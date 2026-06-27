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
## Code

#include <iostream>
using namespace std;

const int SIZE = 9;

// Function to print the Sudoku board
void printBoard(int board[SIZE][SIZE])
{
    for(int i = 0; i < SIZE; i++)
    {
        for(int j = 0; j < SIZE; j++)
        {
            cout << board[i][j] << " ";
        }
        cout << endl;
    }
}

// Check if number can be placed
bool isSafe(int board[SIZE][SIZE], int row, int col, int num)
{
    // Check row
    for(int x = 0; x < SIZE; x++)
        if(board[row][x] == num)
            return false;

    // Check column
    for(int x = 0; x < SIZE; x++)
        if(board[x][col] == num)
            return false;

    // Check 3x3 box
    int startRow = row - row % 3;
    int startCol = col - col % 3;

    for(int i = 0; i < 3; i++)
    {
        for(int j = 0; j < 3; j++)
        {
            if(board[startRow + i][startCol + j] == num)
                return false;
        }
    }

    return true;
}

// Backtracking function
bool solveSudoku(int board[SIZE][SIZE])
{
    int row, col;
    bool empty = false;

    for(row = 0; row < SIZE; row++)
    {
        for(col = 0; col < SIZE; col++)
        {
            if(board[row][col] == 0)
            {
                empty = true;
                goto FOUND;
            }
        }
    }

FOUND:

    if(!empty)
        return true;

    for(int num = 1; num <= 9; num++)
    {
        if(isSafe(board, row, col, num))
        {
            board[row][col] = num;

            if(solveSudoku(board))
                return true;

            board[row][col] = 0;
        }
    }

    return false;
}

int main()
{
    int board[SIZE][SIZE] =
    {
        {5,3,0,0,7,0,0,0,0},
        {6,0,0,1,9,5,0,0,0},
        {0,9,8,0,0,0,0,6,0},
        {8,0,0,0,6,0,0,0,3},
        {4,0,0,8,0,3,0,0,1},
        {7,0,0,0,2,0,0,0,6},
        {0,6,0,0,0,0,2,8,0},
        {0,0,0,4,1,9,0,0,5},
        {0,0,0,0,8,0,0,7,9}
    };

    cout << "Original Sudoku:\n\n";
    printBoard(board);

    if(solveSudoku(board))
    {
        cout << "\nSolved Sudoku:\n\n";
        printBoard(board);
    }
    else
    {
        cout << "No solution exists.";
    }

    return 0;
}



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
