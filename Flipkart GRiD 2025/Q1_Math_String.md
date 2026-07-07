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

# Remove Alphabets and Evaluate Mathematical Expression

## Problem Statement

You are given a string `Str` that represents a mathematical expression. The expression contains:

- Integers
- Alphabets (`a-z`, `A-Z`)
- Mathematical operators:
  - `+`
  - `-`
  - `*`
  - `/`

Your task is to perform the following operations:

1. Remove all alphabets from the given string so that it becomes a valid mathematical expression containing only integers and operators.
2. Evaluate the resulting expression by following **BODMAS** rules.
3. Print the final integer result.

> [!IMPORTANT]
> Every alphabet is removed from the expression before evaluation.

> [!IMPORTANT]
> If an alphabet appears without any integer immediately before it, consider its value as **1**.
>
> Example:
>
> - `a` → `1`
> - `+b` → `+1`
> - `2a` → `2`
> - `2a+c` → `2+1 = 3`

## BODMAS Rule

Evaluate the mathematical expression using the following operator precedence:

1. Brackets (if present)
2. Orders
3. Division (`/`)
4. Multiplication (`*`)
5. Addition (`+`)
6. Subtraction (`-`)

> [!NOTE]
> The given test cases contain expressions that can be evaluated using normal arithmetic precedence.

## Constraints

- `1 ≤ N ≤ 100`
- The input string contains **no whitespace**.
- If a standalone alphabet exists, treat it as the number `1`.

> [!TIP]
> Removing alphabets should never merge two different numbers into a single number.

## Input Format

The input consists of a single string:

```text
Str
````

## Output Format

Print a single integer `X`, which is the result after:

1. Removing all alphabets.
2. Evaluating the resulting mathematical expression.

## Sample Input 1

```text
27a+2zx-20
```

## Sample Output 1

```text
9
```

### Explanation

Original expression:

```text
27a+2zx-20
```

After removing alphabets:

```text
27+2-20
```

Evaluation:

```text
27 + 2 - 20 = 9
```

## Sample Input 2

```text
a+2b*6c
```

## Sample Output 2

```text
13
```

### Explanation

Original expression:

```text
a+2b*6c
```

Since `a` has no integer before it, replace it with `1`.

After removing alphabets:

```text
1+2*6
```

Applying BODMAS:

```text
2 × 6 = 12
```

Then,

```text
1 + 12 = 13
```

Hence, the output is:

```text
13
```

> [!WARNING]
> Consecutive alphabets following the same integer belong to that integer and are all removed.
>
> Example:
>
> ```text
> 2xyz → 2
> ```

> [!TIP]
> A simple approach is:
>
> 1. Traverse the string.
> 2. Replace standalone alphabets with `1`.
> 3. Remove all remaining alphabets.
> 4. Evaluate the generated mathematical expression using operator precedence.

## Examples

| Input        | Expression After Removing Alphabets | Output |
| ------------ | ----------------------------------- | ------ |
| `27a+2zx-20` | `27+2-20`                           | `9`    |
| `a+2b*6c`    | `1+2*6`                             | `13`   |
| `2a+c`       | `2+1`                               | `3`    |
| `5x-2y+z`    | `5-2+1`                             | `4`    |

<p align="center">
  ⭐ <a href="https://github.com/cu-sanjay/Flipkart-GRiD-8.0-2026" target="_blank">
    Flipkart GRiD 8.0 (2026)
  </a> ⭐
</p>
