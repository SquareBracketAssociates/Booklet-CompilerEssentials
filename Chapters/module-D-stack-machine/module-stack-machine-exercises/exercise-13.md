# Exercise 13 — Euclidean Algorithm

**Level:** ★★★★ — Loops

---

## Initial Stack

```text
[a, b]
```

## Task

Compute:

$$
\gcd(a,b)
$$

using Euclid's algorithm:

```text
while b != 0:
    a, b = b, a mod b
```

## Examples

```text
[48, 18] → [6]
[1071, 462] → [21]
```

## Solution:

```

```

## Focus

This is the first exercise where stack manipulation becomes a substantial part of the problem.

## Important

Students should **not unroll the loop**. Use `LABEL`, `JUMP`, and `JUMP_IF_ZERO`.
