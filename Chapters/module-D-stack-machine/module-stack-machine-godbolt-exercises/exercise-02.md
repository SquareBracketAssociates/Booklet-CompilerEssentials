# Exercise 2 — Java → JVM: Control Flow and Special Instructions

**Time: ~25 minutes**

Now consider:

```java
class Main {
    static int abs(int x) {
        if (x < 0)
            return -x;
        else
            return x;
    }
}
```

## 2.1 Identify the control-flow structure

Find the JVM bytecode corresponding to:

```text
if (x < 0)
    ...
else
    ...
```

```
1: ifge          7
```

Identify:

* the comparison; `ifge`
* the conditional branch;  ```4: iload_0``` and ```5: ineg```
* the two branches; ``` 4: iload_0
         5: ineg
         6: ireturn
         ```
* the return instructions; `6: ireturn` and `8: ireturn`

Draw a simplified control-flow graph.

For example:

```text
             [condition]
              /       \
             /         \
          negative    non-negative
             |           |
             v           v
          return       return
```

```text
             [top >= 0]
              /       \
             /         \
 [iload_0](true)    [iload_0, ineg](false)
             |           |
             v           v
          return       return
```

---

## 2.2 Trace both paths

Trace the operand stack for:

```text
x = -5
```

```
[..., -5]         0: iload_0         
[...]             1: ifge          7
[..., -5]         4: iload_0
[..., 5]          5: ineg
[...]             6: ireturn
```

and then for:

```text
x = 5
```

```
[..., 5]         0: iload_0         
[...]            1: ifge          7
[..., 5]         7: iload_0
[...]            8: ireturn
```

At each branch instruction, answer:

> What is on top of the operand stack when the branch is evaluated?

```[...]```
---

## 2.3 Stack consistency at control-flow joins

Consider a bytecode program containing a merge point:

```text
       branch
       /    \
      /      \
   path A   path B
      \      /
       \    /
       merge
```

Why is it important that the operand stack has a valid and compatible shape when control flow reaches the merge point?

Think about what would happen if one path reached the merge with:

```text
[..., value]
```

while another reached it with:

```text
[...]
```

Write a short explanation.

```
To have control over what the stack contains, and get the "merge" contract.
```

---

## 2.4 Bytecode archaeology: `new`, `dup`, and method calls

Now compile:

```java
class Main {
    static String hello() {
        return new String("hello");
    }
}
```

You will probably encounter instructions that are less obvious than:

```text
iload
iadd
imul
ireturn
```

For example, you may encounter instructions related to:

```text
new
dup
invokespecial
areturn
```

Pick **one unfamiliar instruction**.

```invokespecial``` https://docs.oracle.com/javase/specs/jvms/se14/html/jvms-6.html#jvms-6.5.invokespecial

Using the official JVM specification, determine:

```
invokespecial
indexbyte1
indexbyte2
```

1. What does the instruction do? `invoke instance method; direct invocation of instance initialization methods and methods of the current class and its supertypes`
2. What does it consume from the operand stack?
3. What does it produce on the operand stack?
4. Why is the instruction needed here?
5. Why can't this operation be represented simply by `PUSH`?

Record your answer as:

```text
Instruction:
Purpose:

Stack before:
Stack after:

Why is it needed?
```