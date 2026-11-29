# Exercise 11 — Factorial

**Level:** ★★★ — Loops

---

## Initial Stack

```text
[n]
```

## Task

Compute:

$$
n!
$$

for non-negative `n`.

## Examples

```text
[1] → [1]
[5] → [120]
```

## Solution:

```
PUSH 1
SWAP


loop:
DUP
PUSH 1
EQ
JUMP_IF_ZERO not_finished
JUMP finished

not_finished:
DUP
PUSH 1
EQ
JUMP_IF_ZERO not_one
JUMP finished

not_one:
DUP
PUSH 1
SUB
MUL
JUMP loop

finished:
POP
```

## Important

Students should **not unroll the loop**. Use `LABEL`, `JUMP`, and `JUMP_IF_ZERO`.
