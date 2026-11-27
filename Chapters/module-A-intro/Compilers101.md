# Compiler Architecture

This chapter introduces the course and its first concepts. We look at what a compiler is, how it differs from an interpreter, and how compilers are organised internally into phases that pass code along in intermediate representations. We also fix the common terminology used in the rest of the book.

## Interpreters

An _interpreter_ is a program that executes a program written in a source language, step by step.

Consider the following Pharo method:

```smalltalk
MyClass >> foo
	^ 1 + 17
```

An interpreter walks over this program and executes it directly: it evaluates `1`, then evaluates `17`, then performs the addition and obtains `18`. At no point does it produce another program. Execution and analysis of the program are interleaved.

## Compilers

A _compiler_ is a program that translates a program written in a _source language_ into a program written in a _target language_.

Taking the same method, a compiler does not compute `18`. Instead it produces a new program, for example the following bytecode sequence:

```
push 1
push 17
send +
returnTop
```

It is this translated program that is later executed, and that execution produces `18`. Compilation and execution are two separate steps.

## Interpreters vs. Compilers: A Light Overview

The two approaches come with different trade-offs.

Interpreters:
- have a high _instruction dispatch_ overhead: jumping from one instruction to the next is done in software, by the interpreter loop;
- have a small optimisation granularity: they see one small chunk of code at a time;
- have a fast startup, since there is nothing to prepare before running.

Compilers:
- have a large optimisation granularity: they can look at whole functions or even entire programs;
- may have an expensive compilation time. This becomes a central concern for just-in-time (JIT) compilers, which we discuss later.

## Target Languages

The target language of a compiler can take several forms:

- **Another programming language.** In this case we speak of _transpilation_. For example, translating Pharo code into C.
- **Binary code for a virtual machine.** For example, Pharo bytecode or JVM bytecode.
- **Binary code for a real machine.** For example, machine code for x86 or ARMv8.

## Inside a Simple Compiler

The simplest compiler has two steps. A _parser_ reads the source code and builds a tree representing the program. A _code generator_ then walks that tree and emits target code.

For `MyClass >> foo ^ 1 + 17`, the parser produces a tree whose root is the method `foo`, containing a return node (`^`), itself containing a `+` node with children `1` and `17`. The code generator traverses this tree and emits bytes such as `16r76 16r20 16rB0 16r7C`.

The tree in the middle is an _intermediate representation_ (IR): a representation of the program that is neither the source text nor the final target code.

## Compiler Phases

Real compilers are organised into a sequence of _phases_, each transforming one representation into another:

1. **Parsing** (including scanning or tokenising) turns source code into an _abstract syntax tree_ (AST).
2. **Semantic analysis** (name resolution, type checking) turns the AST into an _annotated AST_.
3. **Code generation** turns the annotated AST into target code.

The phases are grouped into two large parts:

- the **frontend**, which ideally depends only on the source language;
- the **backend**, which ideally depends only on the target machine.

This separation is what allows a compiler infrastructure to support several languages and several machines while sharing work.

### Modern Optimising Compilers

Modern optimising compilers add a third part between the two, the **mid-end**, which ideally is independent of both the language and the machine. The pipeline then looks like this:

- Frontend: parser, semantic analysis.
- _Lowering_ from the annotated AST into a lower-level IR.
- Mid-end: a series of optimisations, _Optimisation 1_ to _Optimisation N_.
- Backend: instruction selection, register allocation, and code generation, finally producing target code.

## Real Examples: The Pharo Compilers

### The old Pharo compiler

The old Pharo compiler followed the simple scheme described above: parse the source into an AST, then generate bytecode directly from the AST.

### The Opal compiler

The current Pharo compiler, Opal, introduces a second, _linear_ intermediate representation. Compilation goes through two IRs:

1. **IR 1: the AST**, produced by parsing.
2. **IR 2: a linear, bytecode-like IR**, generated from the AST, for example:

   ```
   push 1
   push 17
   send #+
   returnTop
   ```

The final bytecode is then generated from this linear IR. Having a linear IR in the middle makes some transformations easier than on trees, and decouples tree traversal from the exact byte encoding.

## Modern Languages: Compilers *and* Interpreters

Modern language implementations rarely choose one approach. They typically combine several compilers and an interpreter.

For example, a program such as:

```
a := 1;
if (condition) {
    a := a + 7;
}
return a + 2;
```

is first compiled by a _bytecode compiler_ (for example `javac`) into bytecode, which looks like machine code for a virtual machine. Inside the virtual machine, a _bytecode interpreter_ executes this bytecode, and a _machine code compiler_ (the JIT) translates hot parts of it into real machine code.

### Example: JavaScriptCore and V8

Industrial JavaScript engines push this further. Apple's JavaScriptCore has multiple execution tiers, each with its own compiler and its own code representation. Google's V8, with its TurboFan optimising compiler, follows a similar multi-tier architecture. This brings performance, but at a significant engineering cost.

For in-depth descriptions, see:
- https://webkit.org/blog/10308/speculation-in-javascriptcore/
- https://ponyfoo.com/articles/an-introduction-to-speculative-optimization-in-v8

## Frontends vs. Mid- and Backends

Compiler frontends have been extensively studied in books. Parsers, lexers and scanners make up more than 80% of the _Dragon Book_, and the Dragon Book is not the only book on the subject.

Mid- and backends are covered by fewer books. Much of the knowledge lives in research papers, and this remains an active area of research.

## What This Course Covers

This is a dense and practical course. It covers:

- an overview of parsing;
- stack machines vs. register machines;
- assembly and bytecode;
- code representations;
- code translation and transformation;
- code analysis;
- interpreters and compilers;
- call stack representation;
- optimisations;
- name analysis;
- register allocation;
- control flow representation;
- fuzzing and testing;
- and languages, lots of languages.

## What This Course Does Not Cover

Some topics exist in real compilers but are out of scope here:

- **Complex optimisations and complex implementations**, such as loop parallelisation. Each would require several lectures, or we would never finish the course.
- **LLVM.** We will not touch it.
- **Different programming models**, such as SIMD, tensors, or GPUs.
- **Static type checking and type systems.** They require a course of their own.

## Further Reading

Books:
- _Compilers: Principles, Techniques, and Tools_ (the Dragon Book)
- _Advanced Compiler Design and Implementation_
- _Engineering a Compiler_

Blogs:
- The V8 and JavaScriptCore blogs referenced above.
