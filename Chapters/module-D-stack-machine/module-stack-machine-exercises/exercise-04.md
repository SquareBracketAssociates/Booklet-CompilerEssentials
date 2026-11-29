# Exercise 4 — Boolean Expression

**Level:** ★★ — Basic Stack Programming

---

## Initial Stack

```text
[]
```

## Task

Compute:

$$
(a < b) \land (b < c)
$$

using only `EQ`, `LT`, and control-flow instructions.

The final stack must contain `0` or `1`.

## Examples

```text
[2, 5, 8] → [1]
[2, 8, 5] → [0]
```

## Solution:

```
PUSH A
PUSH B
LT
PUSH B
PUSH C
LT
ADD
PUSH 1
SWAP
LT
```

## Constraint

There is no `AND` instruction.
