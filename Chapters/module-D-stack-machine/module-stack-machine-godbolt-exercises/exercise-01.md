# Exercise 1 — Java → JVM: Arithmetic

**Time: ~20 minutes**

Start with Java targeting JVM bytecode (JDK 25.0.1).

Use:

```java
class Main {
    static int func(int x, int y) {
        return (x + 2) * y;
    }
}
```

## 1.1 Inspect the bytecode

Find the generated JVM bytecode for `func`.

## Response

```
  static int func(int, int);
         0: iload_0
         1: iconst_2
         2: iadd
         3: iload_1
         4: imul
         5: ireturn

```

Identify:

* how `x` is accessed; `0: iload_0`

* how `y` is accessed; `3: iload_1`
* how the constant `2` is pushed; `1: iconst_2`
* which instruction performs the addition; `2: iadd`
* which instruction performs the multiplication; `4: imul`
* which instruction returns the result. `5: ireturn`

You should be able to identify instructions corresponding to operations such as:

```text
load
constant
add
multiply
return
```

---

## 1.2 Trace the operand stack

Assume:

```text
x = 3
y = 5
```

The expression is:

```text
(3 + 2) * 5
```

Draw the operand stack after every relevant instruction.

For example:

```text
initial:       [...]
load x:        [..., 3]
push 2:        [..., 3, 2]
...
```

Complete the trace until the function returns.

```
         0: iload_0 [..., 3]
         1: iconst_2 [..., 3, 2]
         2: iadd [..., 5]
         3: iload_1 [..., 5, 5]
         4: imul [..., 25]
         5: ireturn [...]
```

---

## 1.3 Compare with the abstract machine

Recall our abstract instructions:

```text
PUSH 2
ADD
MUL
```

Which JVM instructions play approximately the same role?

Construct a table:

| Abstract machine | JVM |
| ---------------- | --- |
| `PUSH 2`         | iconst_2   |
| `ADD`            | iadd   |
| `MUL`            | imul   |
| return           | ireturn   |

---

## 1.4 Investigate constants

You will probably notice that the JVM does not have just one instruction for pushing an integer constant.

Investigate the JVM instructions used for small integer constants.

Why might a real VM provide several different instructions for loading constants instead of having only:

```text
PUSH k
```

?

```
sipush
bipush
ldc
```

---

## 1.5 Documentation

Consult the [**official JVM specification**](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-2.html#jvms-2.5.2) and verify the stack behavior of at least two instructions you identified.
