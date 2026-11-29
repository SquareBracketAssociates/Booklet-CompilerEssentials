# Exercise 7 — Conditional Arithmetic

**Level:** ★★★ — Conditionals

---

## Initial Stack

```text
[a]
```

## Task

Compute:

$$
\begin{cases}
a+b & \text{if } a < b\\
a-b & \text{otherwise}
\end{cases}
$$

Leave only the result on the stack.

## Solution:

```
DUP
PUSH B
SWAP
PUSH B [ a b a b]
LT
JUMP_IF_ZERO ELSE
ADD
JUMP END
LABEL ELSE
SUB
LABEL END
```

## Challenge

Preserve the original operands until the condition has been evaluated.
