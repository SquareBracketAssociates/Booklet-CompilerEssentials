# Code Representation 101

Compilers never manipulate source text directly for long. They convert it into data structures that are easier to analyse and transform. This is, in fact, most of what a compiler does: it builds representations of code, manipulates them, and turns one into another. This chapter presents the three most common and simplest ways to represent code (lists, trees and graphs) and the typical instructions such representations contain.

## Data Structures to Represent Code

Take the expression:

```
b + foo(a);
```

You could find this line in almost any programming language. We usually read it as: compute the sum of the value of `b` and the value returned by calling the function `foo` with the argument `a`.

The meaning is clear to a human reader, but a compiler needs a data structure. The same expression can be represented in at least three ways:

- **As a list** of instructions. Here we load the value of `b` into a register, move it to another register, load `a`, call the function `foo`, and finally add the two values:

  ```
  LOAD R1, b
  MOV  R2, R1
  LOAD R1, a
  CALL foo
  ADD  R1, R1, b
  ```

- **As a tree**, with `+` at the root, `b` as its left child, and a call to `foo` with argument `a` as its right child.
- **As a directed acyclic graph (DAG)** or a more general graph, where shared sub-computations are represented once. An example of this is the Graal IR (_Graal IR: An Extensible Declarative Intermediate Representation_, APPLC'13). The graph shown on the slide is taken from that paper and does not exactly correspond to our expression. What matters is the idea: some compilers use directed graphs with different kinds of edges, and such representations are not necessarily trees. We come back to graph-based representations later in the course.

> TODO(review): The lecture mentions a bug in the list example on this slide ("bug, slide 3") without saying which. The last instruction `ADD R1, R1, b` adds `b` again instead of the copy saved in `R2`; it should probably read `ADD R1, R1, R2`. Please confirm and fix the slide.

The point to remember is that there are several ways to represent code, and different compilers make different choices.

## Lists Representing Code

Linear lists of instructions are close to machine code. Machine code is nothing more than a flow of binary codes: an array of encoded instructions that is handed to the CPU.

Since everybody knows how to manipulate lists, lists of instructions are simple to manipulate: replacing an element, inserting an instruction in the middle, removing or reordering instructions are all easy operations on a well-known data structure.

However, relations between instructions become _implicit_. In the source code `b + foo(a)`, we clearly see that `a` is the argument of `foo`. In the list above, the `CALL foo` instruction does not mention its argument at all. How many arguments does `foo` take? The list does not say. To answer, we sometimes need to read the code of `foo` itself.

The closer a representation gets to machine code, the more such relations become implicit and are replaced by _conventions_ between the caller and the callee. Calling conventions, which define how arguments are passed, are studied in the module on Calling Conventions.

## Trees Representing Code

Trees are close to source code. They are what a parser usually produces: a parser takes a piece of text and generates a tree from it. Parsers are the topic of the module on Grammars and Parsers.

Because they are built from the source code, trees make the _syntactic dependencies_ explicit. How many arguments does `foo` take? Just look at the children of the `foo` node: the call has one argument, and that argument is `a`. There is no need to interpret anything with respect to a machine model.

Lists and trees therefore serve different purposes:

- lists are easier to use for _generating machine code_;
- trees are much easier to use for _analysing_ code, for example to compute dependencies or to perform other small analyses.

## Abstract Syntax Trees

There are different kinds of trees. We usually distinguish _abstract syntax trees_ from _concrete syntax trees_.

An _abstract syntax tree_ (AST) is a tree that represents code. It is called _abstract_ because it does not represent all the elements of the grammar. Parentheses, statement terminators, and indentation do not appear in the tree.

For instance, the following three pieces of source code:

```
b + foo(a);

b + (foo(a));

b +
    foo(a)
```

all produce the same AST: a `+` node with children `b` and a `foo` call node whose child is `a`. The first line is the original expression, the second adds redundant parentheses, and the third adds a line break and indentation. All three do exactly the same thing. Redundant parentheses, spaces, and line breaks are there for humans, to make the code easier to read. From the point of view of compilation we do not care about these syntactic details, and we work with abstract trees.

_Concrete_ syntax trees keep these details. They are useful for tools that must manipulate source code precisely, such as refactoring engines and IDE tools, which need to know where the parentheses are and where each element sits in the source text.

In practice, you rarely find a purely abstract or a purely concrete syntax tree. Engineers who build such tools make compromises and choose something in between, which solves their problem in the simplest way.

## Pharo ASTs

Throughout the course we use Pharo as an example language. In Pharo, the expression `1 + a foo` contains a literal `1`, a variable `a`, a unary message `foo` sent to `a` (a method invocation), and a binary message `+`. It produces the following AST (see Figure *@figPharoAstExample@*):

- a _message_ node `+`, the root of the tree, whose
  - _receiver_ (its first operand, on the left) is the _literal_ node `1`, and whose
  - _argument_ is a _message_ node `foo`, whose _receiver_ is the _variable_ node `a`.

![The AST of the Pharo expression `1 + a foo`. %width=80&anchor=figPharoAstExample](figures/pharo-ast-example.png)

### Trees are evaluated bottom-up

When a tree is executed, it is executed from the bottom up: the leaves are evaluated first, and evaluation climbs back towards the root step by step. The reason is simple: to execute the `+` operator, its operands must already have been evaluated. In our example, `a` is evaluated first, then `foo` is sent to it, and only then is the result added to `1`. We will see in the module on Stack Machines that this order is exactly a depth-first, post-order traversal.

### Precedence is in the tree

In an AST, operator precedence is encoded by the shape of the tree: what is _executed first is lower_ in the tree. In Pharo, unary messages bind tighter than binary messages, which bind tighter than keyword messages:

> unary < binary < keyword

So in `1 + a foo`, the unary message `foo` sits below the binary `+`. The tree already "knows" that `a` must be evaluated before `foo`, and `foo` before the addition. This is resolved once and for all by the parser; later phases do not need to know about precedence rules.

Parentheses take precedence over everything:

> parentheses < unary < binary < keyword

In `(1 + a) foo`, the `+` node is now lower in the tree: the root is `foo`, whose receiver is the `+` node with children `1` and `a` (see Figure *@figPharoAstParentheses@*). Parentheses exist precisely to change the evaluation order of the code, and this change is directly reflected in the tree.

![The AST of `(1 + a) foo`: the parentheses push the addition down the tree. %width=80&anchor=figPharoAstParentheses](figures/pharo-ast-precedence-parentheses.png)

### Comparing precedence

Placing the two trees side by side makes the difference clear:

| Source         | Root  | Child of root                 |
|----------------|-------|-------------------------------|
| `1 + a foo`    | `+`   | `1` and `foo` (receiver `a`)  |
| `(1 + a) foo`  | `foo` | `+` (with `1` and `a`)        |

The two pieces of source code are almost identical, yet a small syntactic detail completely changes the way the same code is represented as a tree. The parentheses have disappeared from the tree, but their effect is preserved in its structure.

## Other Code Representation Flavours

Several other representations exist. Most of them come from the idea, mentioned above, of representing code as a graph. We will meet some of them later in the course:

- **Control flow graphs (CFGs).** Nodes represent uninterrupted sequences of instructions (basic blocks) and edges represent control flow.
- **Sea of nodes.** A flat representation in which control flow and instructions live at the same level of the graph.
- **Static single assignment (SSA) form** and its variants. Each variable is assigned at most once.

## Instruction Sets Depend on the Machine

Lists, trees, and graphs all have one thing in common: they are made of nodes. A list is a sequence of nodes, a tree is made of nodes nested in one another, and a graph is made of nodes connected by edges. Each of these nodes is an _instruction_. It is therefore important to agree on what an instruction is and what it gives us.

The available instructions depend on the targeted machine, that is, the machine on which we want to execute the code.

Basic instructions found in almost every machine (you may remember them from a computer architecture course where you wrote some assembly):
- write data to memory;
- read data from memory;
- arithmetic (`+`, `-`, `*`, …);
- bit instructions (shift, bitAnd, …);
- control flow (jump, jump-if).

Machine-specific instructions, especially on virtual machines. An object-oriented virtual machine, for example, provides instructions such as:
- messages and method invocations;
- casts and type checks;
- memory allocation;
- garbage collection;
- …

Depending on the language we are compiling and on the machine we are targeting, we therefore end up with quite a mixed bag of instructions.

## Takeaways

- Compilers are organised in phases.
- Compilers represent code using intermediate representations (IRs).
- Compilers are designed with different IRs to achieve different trade-offs: lists are close to the machine and easy to manipulate, trees are close to the source and make relations explicit.
- A phase either:
  - _modifies_ a code representation (for example, an optimisation), or
  - _changes_ a code representation into another (for example, a parser).

## Further Reading

- _Engineering a Compiler_, chapter on IR design.
