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

# Find the Valid Starting Village

## Problem Statement

A computer game **"Village Voyage"** consists of `N` villages labeled from `1` to `N`, arranged in a circular route.

The player may start from **any village `S`**. The objective is to:

1. Travel through every village exactly once.
2. Return to the starting village `S`.
3. Complete the journey without running out of energy.

At every village checkpoint, the player is provided with:

- The number of **energy drinks** available at that village.
- The **distance** to the next village.

Each energy drink provides enough energy to travel **one unit of distance**.

Whenever the player reaches a village:

1. All available energy drinks at that village are collected.
2. The player spends energy equal to the distance required to reach the next village.
3. Any remaining energy is carried forward to subsequent villages.

If, at any point, the player does not have sufficient energy to travel to the next village, the journey fails.

Your task is to determine a valid starting village such that the player can successfully complete the entire circular journey.

If multiple villages satisfy the condition, print the village with the **smallest label**.

Read the input from **STDIN** and print the output to **STDOUT**. Do not print any additional text, as it will cause the test cases to fail.

> [!IMPORTANT]
> It is guaranteed that **at least one valid solution exists** for every test case.

## Constraints

- `N ≤ 20`

## Input Format

The first line contains a single integer:

```text
N
```

representing the number of villages.

The next `N` lines each contain two integers:

```text
Energy Distance
```

where:

- `Energy` is the number of energy drinks available at the current village.
- `Distance` is the distance from the current village to the next village.

## Output Format

Print a single integer representing the label of the starting village.

> [!NOTE]
> Village numbering starts from **1**.

## Sample Input 1

```text
6
3 5
5 2
6 4
3 4
5 3
4 2
```

## Sample Output 1

```text
2
```

### Explanation

There are **6 villages**.

| Village | Energy Drinks | Distance to Next Village |
|---------:|--------------:|-------------------------:|
| 1 | 3 | 5 |
| 2 | 5 | 2 |
| 3 | 6 | 4 |
| 4 | 3 | 4 |
| 5 | 5 | 3 |
| 6 | 4 | 2 |

Starting from **Village 1**:

- Energy available = `3`
- Distance to next village = `5`

Since the player does not have enough energy to travel to the next village, the journey fails immediately.

Starting from **Village 2**:

| Step | Village | Energy After Collecting | Distance | Remaining Energy |
|-----:|---------|------------------------:|---------:|-----------------:|
| 1 | 2 | 5 | 2 | 3 |
| 2 | 3 | 9 | 4 | 5 |
| 3 | 4 | 8 | 4 | 4 |
| 4 | 5 | 9 | 3 | 6 |
| 5 | 6 | 10 | 2 | 8 |
| 6 | 1 | 11 | 5 | 6 |

The player successfully returns to Village **2**.

Hence, the output is:

```text
2
```

## Sample Input 2

```text
4
5 3
2 4
3 7
6 2
```

## Sample Output 2

```text
4
```

### Explanation

Starting from Villages **1**, **2**, or **3** eventually leaves the player without enough energy to continue the journey.

Starting from **Village 4**:

- The player always has sufficient energy to travel to the next village.
- The complete circular tour is successfully finished.

Therefore, the correct starting village is:

```text
4
```

> [!TIP]
> This is the classic **Gas Station** problem. An efficient solution runs in **O(N)** time by tracking the current surplus energy and resetting the starting village whenever the surplus becomes negative.

> [!WARNING]
> Remember that:
>
> - Energy left after travelling is carried forward.
> - The villages form a **circular route**, so the last village connects back to Village `1`.
> - If multiple valid starting villages exist, always print the **smallest numbered village**.
>
> ~ **[@Cu-Sanjay](https://github.com/cu-sanjay)**
