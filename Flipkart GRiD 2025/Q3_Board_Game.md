<div>
  <img
    src="https://github.com/user-attachments/assets/407c6888-5c2f-4978-9d42-24ca27ba2d88"
    alt="Flipkart Grid 2025"
    width="120"
    align="left"
  />

  <p align="right" style="margin-top:30px;">
    <strong>Date:</strong> 12th July 2025
  </p>
</div>

<br clear="all">

# Maximum Reachable Cells by a Robot

## Problem Statement

You are given a board of size `M × N`, where each cell is either:

- `O` : An empty cell.
- `X` : A wall.

A robot is initially placed at the **top-left corner** of the board.

The robot can move only in the four cardinal directions:

- Up
- Down
- Left
- Right

Diagonal movement is **not allowed**.

Your task is to determine the **maximum number of empty cells** the robot can visit starting from the top-left cell.

Read the input from **STDIN** and print the output to **STDOUT**. Do not print any additional text, as it will cause the test cases to fail.

> [!IMPORTANT]
> The robot can move only through empty cells (`O`).

> [!IMPORTANT]
> Cells containing `X` are walls and cannot be entered.

## Constraints

- `1 ≤ M, N ≤ 100`

## Input Format

The first line contains two integers:

```text
M N
```

representing the number of rows and columns of the board.

The next `M` lines each contain a string of length `N` consisting only of:

- `O` (empty cell)
- `X` (wall)

## Output Format

Print a single integer representing the maximum number of empty cells the robot can visit.

> [!NOTE]
> The robot starts at the **top-left cell `(0, 0)`**. If the starting cell is a wall (`X`), the answer is `0`.

## Sample Input 1

```text
4 3
OXO
OOX
XOO
OOO
```

## Sample Output 1

```text
8
```

### Board Representation

```text
O X O
O O X
X O O
O O O
```

### Reachable Cells

```text
1 X 8
2 3 X
X 4 5
8 7 6
```

The robot can reach every empty cell except the empty cell at the **top-right corner**.

Therefore, the maximum number of reachable cells is:

```text
8
```

## Sample Input 2

```text
4 3
OOO
OOX
OXO
XOO
```

## Sample Output 2

```text
6
```

### Board Representation

```text
O O O
O O X
O X O
X O O
```

### Reachable Cells

```text
1 2 3
5 4 X
6 X O
X O O
```

The three empty cells in the bottom-right region are disconnected because of the walls.

Hence, the robot can visit only:

```text
6
```

empty cells.

> [!TIP]
> This problem can be solved using either **Breadth-First Search (BFS)** or **Depth-First Search (DFS)**. Start from the top-left cell, visit every reachable empty cell exactly once, and count the total number of visited cells.

> [!WARNING]
> Ensure that:
>
> - The robot never moves outside the board.
> - Visited cells are not counted more than once.
> - Walls (`X`) are never traversed.
> - Movement is allowed only in the four cardinal directions.
