# Exercise 10 — Sum from 1 to n

**Level:** ★★★ — Loops

---

## Initial Stack

```text
[n]
```

## Task

Leave the stack as:

```text
[n n-1 n-2 ... 0]
```

for positive `n`.

## Examples

```text
[5] → [5, 4, 3, 2, 1, 0]
[10] → [10, 9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
```

## Solution:

```
LABEL LOOP
DUP
PUSH 1 
SUB 
DUP 
PUSH 0 
EQ  
JUMP_IF_ZERO ADD
ADD
JUMP SUM
LABEL ADD
DUP
JUMP LOOP
LABEL END
```

## Important

Students should **not unroll the loop**. Use `LABEL`, `JUMP`, and `JUMP_IF_ZERO`.
