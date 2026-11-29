# Exercise 12 — Integer Exponentiation

**Level:** ★★★ — Loops

---

## Initial Stack

```text
[x, n]
```

## Task

Compute:

$$
x^n
$$

for `n ≥ 0`.

## Examples

```text
[3, 4] → [81]
[7, 0] → [1]
```

## Solution:

[9,2]

```
DUP    [9, 2, 2]
PUSH 1 [9, 2, 2, 0]
EQ     [9, 2, 0]
JUMP_IF_ZERO dale_exponente [9, 2]

SWAP [2,9]
DUP  [2,9, 9]
DUP  
MUL  [2,9, 9]


not_finished:

```

## Challenge

Carefully manage the exponent, base, and accumulator.

## Important

Students should **not unroll the loop**. Use `LABEL`, `JUMP`, and `JUMP_IF_ZERO`.
