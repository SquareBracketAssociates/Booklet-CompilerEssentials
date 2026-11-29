# Stack Machines

Stack machines are one of the simplest and most popular execution models for programming languages. This chapter explains how they work, how stack operations consume and produce values, and how stack machines execute both trees and linear lists of instructions: a stack machine is not necessarily about bytecode. Real examples include the JVM, Python, WebAssembly, and Pharo, and the end of the chapter shows how to explore them.

## What Is a Stack Machine?

A _stack machine_ is a simple execution model in which:

- data is shared between operations through a _stack_ (the _operand stack_);
- operations _consume_ values from the stack and _produce_ values onto the stack. Consuming means _popping_ values from the stack; producing means _pushing_ values onto it.

There are no named registers: an operation finds its operands on the top of the stack and leaves its result there.

This is in contrast with _register machines_, studied in the module on Register Machines. If you have written some assembly, you have used a register machine: instructions share data through registers. You put a value in a register, and other instructions use that register as an operand. In a stack machine, every exchange of data goes through the stack.

Why start the course with stack machines? First, they are simple to implement. Second, they are very popular, as we will see below.

## An Execution Example

Consider the expression:

```
(3 / (a + b)).ceiling()
```

It divides `3` by the sum of `a` and `b`, then rounds the result of the division up (this is what `ceiling` does). Let `a = 17` and `b = 42` (the answer to the ultimate question of life, the universe, and everything). Its execution on a stack machine proceeds as follows, starting from an empty stack:

1. **Literal values are pushed.** Every time we meet a literal value, we push it on the stack. `3` is pushed. Stack: `3`.
2. **Variable values are pushed.** The next thing to evaluate is `a`. We cannot compute the division yet, since we do not know the result of the addition. When we evaluate `a`, we do not push the variable itself: we push its _value_. Stack: `3, 17`.
3. We still cannot compute the addition, because the value of `b` is missing. The value of `b` is pushed. Stack: `3, 17, 42`.
4. **Arithmetic operations** pop their operands, compute the result, and push it. Both operands of the addition, `17` and `42`, are now on the stack, so `+` pops `42` and `17` and pushes `59`. Stack: `3, 59`.
5. Both operands of the division are now on the stack. `/` works in exactly the same way: it pops `59` and `3` and pushes `3 / 59 = 0.05…`. Stack: `0.05…`.
6. **Method or function invocations** pop their arguments (here, just the receiver), compute the result, and push it. A method invocation behaves exactly like an arithmetic operation. `ceiling` pops `0.05…`, rounds it up, and pushes `1`. Stack: `1`.

At the end, the result of the whole expression is the single value left on the stack (see Figure *@figStackExecution@*).

![Executing `(3 / (a + b)).ceiling()` on a stack machine: the division has just pushed its result. %width=80&anchor=figStackExecution](figures/stack-execution-example.png)

Notice that to execute this piece of source code, we had to jump around in the text all the time: left, right, right, left, left, right. This is what an interpreter working directly on the source text would have to do, if it could. The code representations of the previous modules help us execute the same code on a stack machine in a much better way.

## Stack Machines and Trees

The same expression can be represented as a tree: `ceiling` at the root, with child `/`; `/` has children `3` and `+`; `+` has children `a` and `b`.

As we saw in the module on Code Representation, a tree is usually evaluated from the leaves upwards. Executing this tree on a stack machine means traversing it _depth first, in post order_, from left to right: a node is evaluated only after all its children have been evaluated. _Post_ means "after the children".

We start with the leftmost leaf, `3`, and push it, following the same rule as before since it is a literal. We cannot do the division yet, so we go down into `+`, then into `a`, and push its value. We cannot do the addition yet, so we go down into `b` and push its value. Now that the leaves have been evaluated, we climb back up: the `+` node has all its children evaluated, so it can be evaluated in turn by popping its operands and pushing the result (see Figure *@figTreePostOrder@*). The division then has all its operands on the stack, and finally `ceiling` can be applied.

![Depth-first post-order evaluation of the tree: the `+` node has just been evaluated, leaving `3` and `59` on the stack. %width=80&anchor=figTreePostOrder](figures/tree-depth-first-post-order.png)

The traversal visits `3`, `a`, `b`, `+`, `/`, `ceiling`, and at each node the stack evolves exactly as in the example above:

| Node visited | Action                         | Stack after       |
|--------------|--------------------------------|-------------------|
| `3`          | push literal                   | `3`               |
| `a`          | push variable                  | `3, 17`           |
| `b`          | push variable                  | `3, 17, 42`       |
| `+`          | pop 2, add, push               | `3, 59`           |
| `/`          | pop 2, divide, push            | `0.05…`           |
| `ceiling`    | pop receiver, invoke, push     | `1`               |

## Stack-Based Bytecode

Another way to represent the same code is a list of linear instructions. The post-order traversal can be written down once and for all as a linear sequence of instructions, a _stack-based bytecode_:

```
push 3
push a
push b
send +
send /
send ceiling
```

This is a compact linear representation. Instead of jumping around in the text or traversing a tree, execution simply "falls" from one instruction to the next: the first instruction at the top is executed, then the second, then the third, and so on. No tree traversal is needed at runtime. This sequential execution is also what makes CPUs efficient: a processor simply fetches machine code one instruction after the other.

Executing this bytecode instruction by instruction produces exactly the same sequence of stack states as the table above: after `push 3`, `push a`, and `push b`, `send +` pops `42` and `17` and pushes their sum, `send /` performs the division, and `send ceiling` rounds the result, ending with `1` on the stack.

## Special Stack Manipulation Instructions

In the module on Code Representation, we saw that some machines provide instructions specific to the language they implement, such as memory allocation, casts, or message sends. In the same way, the design of a stack machine sometimes requires instructions that exist only to manipulate the stack itself:

- `pop` removes the top of the stack;
- `fetch [n]` pushes (a copy of) the n-th element from the top of the stack;
- `dup` pushes the top of the stack again. It is equivalent to `fetch 0`.

These are only three examples; real machines offer many more. Discovering them by looking at real stack machines is precisely the goal of the exercises below.

## Stack Machines Are Popular

Stack machines are simple to implement, which explains their popularity. Well-known examples include:

- the JVM, the Java virtual machine;
- Python;
- WebAssembly;
- Pharo.

Learning how one of them works pays off quickly. If you know how JVM bytecode works, you can already read the code that the Java compiler generates, at least up to a certain level. Moreover, languages such as Scala or Kotlin are simply implemented as compilers that generate JVM bytecode. Without ever touching assembly or real machine code, there are many interesting uses for this knowledge.

## Exploring Real Stack Machines

The practical part of this module consists of three kinds of exercises: exploring the bytecode generated by real compilers with Compiler Explorer, exploring Pharo bytecode, and programming an abstract stack machine on paper.

### Compiler Explorer

_Compiler Explorer_ (https://godbolt.org) is an online tool, not developed by us, to explore what compilers generate. You type source code on the left; it is recompiled as you edit it, and the generated code is shown on the right. The tool tries to map source and generated code with colours. Sometimes this works and sometimes it does not, and the precision of the mapping varies between languages (with C, for example, it behaves differently than with Java).

Take the following Java class:

```
class Square {
    static int square(int num) {
        return num * num;
    }
}
```

The method `square` takes an integer argument and returns that number multiplied by itself. Compiler Explorer shows the following bytecode (see Figure *@figCompilerExplorer@*):

```
class Square {
  Square();
       0: aload_0
       1: invokespecial #1   // Method java/lang/Object."<init>":()V
       4: return

  static int square(int);
       0: iload_0
       1: iload_0
       2: imul
       3: ireturn
}
```

![Compiler Explorer showing the Java source of `Square` (left) and its JVM bytecode (right). %width=100&anchor=figCompilerExplorer](figures/compiler-explorer-java-square.png)

The class definition (in green) generated a default constructor that invokes the initialiser of the superclass; we can ignore it here. The highlighted instructions are the body of the method `square`.

Interestingly, even though the JVM is a stack machine, the names of its instructions, at least as printed by the disassembler, do not tell us that they push or pop. We have to understand the underlying model:

- `iload_0` loads temporary 0, here the parameter `num`, and pushes its value on the stack. It is executed twice, so the value is pushed twice.
- `imul` pops the two values on top of the stack, multiplies them, and pushes the result.
- `ireturn` returns the value on top of the stack.

The idea of this exercise is to read the code generated by the Java compiler, or by other compilers, and to understand each instruction. When you meet a strange instruction you do not understand, investigate in the JVM documentation what it does and why. The exercises cover conditionals and branches, more complex instructions such as `new`, comparisons between Java and Kotlin, and WebAssembly. If you are curious, also look at what Scala, Clojure, or other languages generate.

### Pharo Bytecode

The second exercise is similar, but uses Pharo. Download the Pharo Launcher from the Pharo web site. In the launcher, create a new image from the official distributions (a Pharo 13 template), give it a name, and launch it. Then open a Playground from the Browse menu.

From the Playground, ask the compiler to compile a method, and inspect the result, a `CompiledMethod`:

```language=pharo
(OpalCompiler new
    compile: 'answer
        ^42') inspect
```

The _Bytecode_ tab of the inspector shows two bytecodes (see Figure *@figPharoInspector@*):

```
33 <20> pushConstant: 42
34 <5C> returnTop
```

Even without knowing the Pharo syntax, the bytecode tells us a lot. Selecting an instruction highlights the corresponding source. `pushConstant: 42` corresponds to the literal `42`. `returnTop` corresponds to `^`, the little caret, which is the return statement of Pharo: it returns the value on top of the stack.

![The Pharo inspector showing the bytecode of the method `answer` next to its source. %width=80&anchor=figPharoInspector](figures/pharo-inspector-bytecode.png)

The exercise proposes many small pieces of Pharo code to compile and inspect, so you can understand how Pharo bytecode works. Pharo is a dynamically typed language: unlike Java, where you will see that types influence the compiled code, Pharo's bytecode does not depend on types and is much cleaner as a result.

### An Abstract Stack Machine

The third exercise is a real programming exercise, but on a machine that does not exist. You are given the definition of an abstract stack machine and its instruction set, with the meaning of each instruction:

```
PUSH k
POP
DUP
SWAP

ADD
SUB
MUL
MOD

EQ
LT

LABEL L
JUMP L
JUMP_IF_ZERO L
```

It provides stack manipulation (push, pop, duplicate, swap), arithmetic, comparisons, and conditional and unconditional jumps, using the labels and jumps of the module on Control Flow. With this instruction set, you write programs that solve problems. The first exercise, for example, asks for a program computing:

```
(a+b) * (c-2)
```

starting from an empty stack `[]`, where `a`, `b`, and `c` are variables. With `a = 1`, `b = 4`, and `c = 3`, the final stack must contain the single result `5`: the program must leave the result of the whole expression on the stack. The first exercises are very simple; they then increase in complexity, up to conditionals and loops.

## Takeaways

- Stack machines are a simple way to implement languages.
- They are very popular: the JVM, Python, WebAssembly, and Pharo all use them, and knowing them lets you read what real compilers generate.
- Operations share values through an operand stack:
  - they consume values (popping);
  - they produce values (pushing).
- Stack machines can execute trees (by a depth-first, post-order traversal) as well as linear bytecode.
- Some implementations require special stack manipulation operations, such as `pop`, `fetch`, and `dup`.
