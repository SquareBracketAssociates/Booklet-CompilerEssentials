# Exercise 3 — A More Complicated Expression

**Level:** ★★ — Basic Stack Programming

---

## Initial Stack

```text
[b]
```

## Task

Compute:

$$
(a-b)(c+d)
$$

and leave the result on the stack.

## Example

```text
[10, 3, 4, 2] → [42]
```

## Solution:

```
PUSH A
SWAP
SUB
PUSH C
PUSH D
ADD
MUL
```

## Focus

Arranging operands without memory.
