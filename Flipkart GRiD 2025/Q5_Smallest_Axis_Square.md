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

# Smallest Axis-Aligned Square

## Problem Statement

Given a set of `N` points on the Cartesian plane, determine the side length of the **smallest square** that can be formed using four points from the given set as its corners.

The square must satisfy the following conditions:

- Its sides must be **parallel to the X-axis and Y-axis**.
- The four corners of the square must exist in the given set of points.

Read the input from **STDIN** and print the output to **STDOUT**. Do not print any additional text, as it will cause the test cases to fail.

> [!IMPORTANT]
> Only **axis-aligned** squares are considered.

> [!IMPORTANT]
> The four corner coordinates of the square must all be present in the given set.

## Constraints

- `4 ≤ N ≤ 100`

## Input Format

The first line contains a single integer:

```text
N
```

representing the number of points.

The next `N` lines each contain two integers:

```text
X Y
```

where:

- `X` is the x-coordinate.
- `Y` is the y-coordinate.

## Output Format

Print a single integer representing the side length of the **smallest square** that can be formed.

## Sample Input

```text
8
3 3
2 5
5 2
2 2
3 1
5 5
1 3
3 5
```

## Sample Output

```text
2
```

### Explanation

The given points are:

| Point | Coordinates |
|------:|-------------|
| 1 | (3, 3) |
| 2 | (2, 5) |
| 3 | (5, 2) |
| 4 | (2, 2) |
| 5 | (3, 1) |
| 6 | (5, 5) |
| 7 | (1, 3) |
| 8 | (3, 5) |

The smallest axis-aligned square is formed by the four points:

```text
(3, 3)
(5, 3)
(3, 5)
(5, 5)
```

Since the distance between adjacent corners is:

```text
5 − 3 = 2
```

the side length of the smallest square is:

```text
2
```

Hence, the output is:

```text
2
```

> [!NOTE]
> The square sides must remain parallel to the coordinate axes. Rotated squares are **not** considered.

> [!TIP]
> Store all points in a hash set. For every pair of points that can act as opposite corners of an axis-aligned square:
>
> - Check whether the horizontal and vertical distances are equal.
> - Verify that the remaining two corners also exist in the set.
> - Track the minimum valid side length.

> [!WARNING]
> Ignore:
>
> - Rectangles whose width and height are different.
> - Squares whose sides are not parallel to the axes.
> - Candidate squares for which any one of the four corner points is missing.
