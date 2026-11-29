# Exercise 19 — Compilation (Meta-Exercise)

**Level:** ★★★★★ — Advanced

---

## Task

Given a small expression/statement language containing:

```text
constants
variables
+ - *
comparisons
if/else
while
```

define a translation scheme that converts programs in this language into the stack-machine instruction set.

For each construct, specify:

1. its translation;
2. its effect on the stack;
3. any invariants required by the translation.

## Example Program

Compile the following program into the abstract machine language:

```text
x = input
result = 1
while x > 1:
    result = result * x
    x = x - 1
```

## Solution:

```

```

## Focus

This exercise connects the programming exercises directly to the central compiler-course question: **how does a structured source program get lowered to a very small stack-oriented intermediate language?**
