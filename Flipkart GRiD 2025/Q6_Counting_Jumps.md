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

# Count Jumps Across Slippery Logs

## Problem Statement

Geeta wants to cross a river that has no bridge.

She notices several logs floating on the water. All the logs are tied together at their **left ends**, keeping them parallel to one another. Since the logs are slippery, only the **right end** of each log provides enough grip for jumping.

The logs have different lengths. Therefore, while jumping from one log to the next, Geeta may need to jump either:

- To the **left**, or
- To the **right**

depending on the difference in the lengths of consecutive logs.

Geeta can jump only up to a fixed distance:

- `X` units to the **left**
- `Y` units to the **right**

If at any point the required jump exceeds her capability, she cannot continue towards the opposite bank and must immediately return to her starting position.

Your task is to determine the **total number of jumps** Geeta makes before she either:

1. Reaches the opposite bank, or
2. Returns to her starting position.

Read the input from **STDIN** and print the output to **STDOUT**. Do not print any additional text, as it will cause the test cases to fail.

> [!IMPORTANT]
> The jump distance between two consecutive logs is equal to the difference between their lengths.

> [!IMPORTANT]
> Geeta immediately turns back when she encounters a jump she cannot perform.

## Constraints

- `N ≥ 1`, where `N` is the number of logs.
- `X ≥ 0`
- `Y ≥ 0`
- Length of every log is at least `1`.

## Input Format

The first line contains three integers:

```text
N X Y
```

where:

- `N` is the number of logs.
- `X` is the maximum distance Geeta can jump to the left.
- `Y` is the maximum distance Geeta can jump to the right.

The second line contains `N` integers representing the lengths of the logs.

```text
L1 L2 L3 ... LN
```

## Output Format

Print a single integer representing the total number of jumps Geeta makes.

> [!NOTE]
> Every jump made while returning to the starting position is also included in the count.

## Sample Input 1

```text
5 3 5
1 6 5 4 1
```

## Sample Output 1

```text
6
```

### Explanation

The log lengths are:

```text
1 6 5 4 1
```

The required jumps are:

| From | To | Direction | Distance |
|------|----|-----------|---------:|
| 1 | 6 | Right | 5 |
| 6 | 5 | Left | 1 |
| 5 | 4 | Left | 1 |
| 4 | 1 | Left | 3 |

All these jumps are within Geeta's limits (`Left = 3`, `Right = 5`).

After crossing all the logs, Geeta reaches the opposite bank.

The total number of jumps made is:

- 4 jumps across the logs.
- 2 jumps to reach and leave the river bank.

Therefore, the output is:

```text
6
```

> [!TIP]
> Traverse the logs in order and compare the lengths of every pair of consecutive logs.
>
> - If the next log is longer, it is a **right jump**.
> - If the next log is shorter, it is a **left jump**.
> - Verify that every jump is within Geeta's allowed limits.
> - If a jump is impossible, stop moving forward and count the jumps made while returning to the starting position.

> [!WARNING]
> Count **all** jumps until Geeta finally reaches either:
>
> - The opposite bank, or
> - Her original starting position after turning back.
