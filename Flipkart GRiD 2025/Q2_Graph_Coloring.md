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

# Shortest Path Between Same Coloured Vertices

## Problem Statement

Consider an undirected weighted graph `G(V, E)`, where:

- `V` is the number of vertices.
- `E` is the number of edges.

Every vertex is assigned a colour. Vertices having the same colour form a pair.

Therefore,

- If `V` is even, there are `V / 2` pairs.
- If `V` is odd, there are `(V / 2) + 1` colour groups, where one colour contains only a single vertex.

Each pair has a unique colour.

A query `Q` is provided, representing one of the colours used among the vertices.

Your task is to determine the **shortest path (minimum total edge weight)** between the two vertices having the queried colour and print the vertices along that path.

> [!IMPORTANT]
> The graph is **undirected** and **weighted**.

> [!IMPORTANT]
> The shortest path must be computed according to the total edge weight.

## Constraints

- `2 ≤ V ≤ 100`
- `1 ≤ E ≤ 100`

## Input Format

The first line contains two integers:

```text
V E
```

where:

- `V` is the number of vertices.
- `E` is the number of edges.

The next `E` lines each contain three integers:

```text
u v w
```

where:

- `u` is the source vertex.
- `v` is the destination vertex.
- `w` is the edge weight.

After the edges, the coloured vertex pairs are provided.

- If `V` is even, there are `V / 2` lines.
- If `V` is odd, there are `(V / 2) + 1` lines.

For every pair, one line contains the vertices belonging to that colour.

For an odd number of vertices, the final colour contains only one vertex.

The last line contains an integer:

```text
Q
```

which represents the queried colour number.

> [!NOTE]
> Colours are numbered in the same order as the colour input lines.

## Output Format

Print the vertices belonging to the shortest path between the pair of vertices having the queried colour.

Each vertex should be separated by a single space.

> [!WARNING]
> If `V` is odd, one colour consists of only a single vertex. Since no pair exists for that colour, no shortest path can be formed.

## Sample Input 1

```text
7 8
0 6 10
0 2 11
2 4 9
6 4 2
5 2 7
5 1 8
1 4 4
3 4 3
0 1
2 3
5 6
4
3
```

## Sample Output 1

```text
5 1 4 6
```

### Colour Assignment

| Colour | Vertices |
|---------|----------|
| 1 | 0, 1 |
| 2 | 2, 3 |
| 3 | 5, 6 |
| 4 | 4 |

Query:

```text
Colour 3
```

The queried pair is:

```text
5 and 6
```

Shortest path:

```text
5 → 1 → 4 → 6
```

Hence, the output is:

```text
5 1 4 6
```

## Sample Input 2

```text
3 2
1 3 2
3 2 4
1 2
3
1
```

## Sample Output 2

```text
1 3 2
```

Numbers in parentheses denote edge weights.

### Colour Assignment

| Colour | Vertices |
|---------|----------|
| 1 | 1, 2 |
| 2 | 3 |

Query:

```text
Colour 1
```

The queried pair is:

```text
1 and 2
```

Shortest path:

```text
1 → 3 → 2
```

Hence, the output is:

```text
1 3 2
```

> [!TIP]
> Since all edge weights are positive, Dijkstra's algorithm can be used to compute the shortest path efficiently. Store the parent of each vertex while computing shortest distances so that the actual path can be reconstructed after reaching the destination.

> ~ **[@Cu-Sanjay](https://github.com/cu-sanjay)**
