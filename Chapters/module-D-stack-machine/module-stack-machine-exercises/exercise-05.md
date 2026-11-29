# Exercise 5 — Absolute Value

**Level:** ★★ — Conditionals

---

## Initial Stack

```text
[]
```

## Task

Compute:

$$
|x|
$$

## Examples

```text
[-7] → [7]
[4]  → [4]
[0]  → [0]
```

## Solution:

```
PUSH X
DUP
PUSH 0 
LT 
JUMP_IF_ZERO ret
PUSH -1
MUL
LABEL ret
```

## Focus

Conditional control flow and stack preservation.
