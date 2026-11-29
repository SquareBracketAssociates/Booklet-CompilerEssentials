# Exercise 2 — Expression with Repeated Operands

**Level:** ★ — Basic Stack Programming

---

## Initial Stack

```text
[x]
```

## Task

Compute:

$$
x^2 + x
$$

and leave the result on the stack.

## Example

```text
[5] → [30]
```

## Solution:

```
DUP
DUP
MUL
ADD
```

## Constraint

The input `x` must not be assumed to be available anywhere except on the stack.
