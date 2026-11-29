# Exercise 9 — Minimum of Three Values

**Level:** ★★★ — Conditionals

---

## Initial Stack

```text
[]
```

## Task

Compute:

$$
\min(a,b,c)
$$

and leave only the result on the stack.

## Solution:

```
PUSH A
DUP
PUSH B
SWAP
PUSH B
LT
JUMP_IF_ZERO B_MIN
POP
JUMP second
LABEL B_MIN
SWAP
POP
LABEL second
DUP
PUSH C
SWAP
PUSH C
LT
JUMP_IF_ZERO MIN_C
POP
JUMP END
LABEL MIN_C
SWAP
POP
LABEL END
```

## Challenge

Intermediate values must be managed entirely on the operand stack.
