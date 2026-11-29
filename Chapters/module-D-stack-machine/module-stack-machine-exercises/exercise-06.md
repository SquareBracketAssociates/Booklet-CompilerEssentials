# Exercise 6 — Maximum of Two Values

**Level:** ★★ — Conditionals

---

## Initial Stack

```text
[a]
```

## Task

Leave:

$$
\max(a,b)
$$

on the stack.

## Examples

```text
[4, 9] → [9]
[12, 3] → [12]
```

## Solution:

```
DUP
PUSH B
SWAP
PUSH B
LT
JUMP_IF_ZERO else
SWAP
POP
JUMP end
LABEL else
POP
JUMP end
```