# Exercise 10 — Sum from 1 to n ( challenge - 1 chocolate )

**Level:** ★★★ — Loops

---

## Initial Stack

```text
[n]
```

## Task

Compute:

$$
1+2+\cdots+n
$$

for positive `n`.

## Examples

```text
[5] → [15]
[10] → [55]
```

## Solution:

Combine the prvious exercise with this:

- first push to the stack all elemenst from N to 1 [N, N-1, N-2 ..., 1]
- But leave a marker behind! for example, a 0.

[N] -> [0, N, N-1 ..., 1]

And now fold backwards by adding up until you hit the zero

```
sum_backwards_loop:
    SWAP
    DUP
    JZ finished
    ADD
    JMP sum_backwards_loop

finished:
    POP
```

## Challenge

Maintain both the loop counter and accumulator on the stack.

## Important

Students should **not unroll the loop**. Use `LABEL`, `JUMP`, and `JUMP_IF_ZERO`.
