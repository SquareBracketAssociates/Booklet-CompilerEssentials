# Exercise 8 — Sign Function

**Level:** ★★★ — Conditionals

---

## Initial Stack

```text
[x]
```

## Task

Return:

* `-1` if `x < 0`
* `0` if `x = 0`
* `1` if `x > 0`

## Examples

```text
[-8] → [-1]
[0]  → [0]
[6]  → [1]
```

## Solution:

```
DUP
PUSH 0
EQ
JUMP_IF_ZERO NOT_ZERO
JUMP END
LABEL NOT_ZERO
PUSH 0
LT
JUMP_IF_ZERO NEGATIVE
PUSH 1
JUMP END
LABEL NEGATIVE
PUSH -1
LABEL END
```

## Focus

Multiple branches.
