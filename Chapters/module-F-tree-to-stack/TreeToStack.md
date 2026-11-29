# From Trees to Stack Code

The parser gives us a tree. A stack machine wants a linear list of instructions. This chapter shows how to bridge the two: how tree traversals relate to execution semantics, and how translation to stack code is itself a tree traversal.

We now have both ends of the bridge. The module on Parsers and Grammars showed how to go from text to trees. The module on Stack Machines showed how stack machines work, and how to read the bytecode of real ones. Once we can translate trees into stack code, we can put everything together: text to tree, tree to stack code, stack code to result. This is already a small compiler.

The chapter relies on the tree traversal algorithms usually seen in a first course on data structures: depth-first, breadth-first, and post-order traversals. If these are not fresh, revise them before going on. Here they are not studied for themselves; they are applied.

## Previously: Parsers and Grammars

In the previous chapter, the parser (the cook) used a grammar (the recipe) to turn a program (the ingredients) into a data structure the machine can work with: a _parse tree_. For `(3 / (a + b)).ceiling()`, this tree has `ceiling` at the root, `/` below it, and `3` and `+` (with children `a` and `b`) below that.

## Modelling Code with Parse Trees

Parse trees are tree data structures that model code. They are typically the result of a parsing stage. Modelling code as a tree has an obvious advantage: trees are a well-known data structure. We know how to traverse them, and we know many algorithms to manipulate them.

As we saw in the module on Code Representation, code can be represented in different ways. For trees, two flavours exist:

- **Concrete syntax trees** contain source code information, such as the position of each token in the text.
- **Abstract syntax trees** contain only the minimal information needed for compilation.

Real implementations vary and are often hybrid.

In general, compilers work with abstract syntax trees. Fine syntactic details, such as parentheses, spaces, and the semicolons here and there, are ignored. Once the code is parsed, all we want is the minimum needed to execute it, or to generate code that can be executed. The parentheses of `(3 / (a + b))` do not appear in the tree: they have done their job, which was to tell the parser that `+` is a child of `/`.

## Executing Parse Trees

There are two ways to execute a parse tree (see Figure *@figExecutingParseTrees@*).

**Build a tree-walking interpreter.** The interpreter executes the tree directly and produces the result (here, `1`). It does so by traversing the tree: walking over the nodes in the right order, it simulates the execution of the code until it has the result. This approach is simple to implement and to understand, but slow to execute.

**Translate the tree into (virtual) machine code**, then execute that code. This is the core topic of this course. The translated code runs natively on a (virtual) machine and offers lots of optimisation opportunities. For our example, the translation produces:

```
push 3
push a
push b
send +
send /
send ceiling
```

which, when executed, also produces `1`.

Why does stack code make some optimisations easier? Because it is linear and sequential. For certain transformations, manipulating a list of instructions is much simpler than manipulating a tree, with its pointers going in all directions.

![Two ways to execute a parse tree: walk it with an interpreter (top), or translate it into stack code and execute that code (bottom). %width=80&anchor=figExecutingParseTrees](figures/executing-parse-trees.png)

## Execution Overview

We now have the same code in three different representations: the source text, the parse tree, and the stack code that corresponds to this tree. Whichever representation we start from, executing the code manipulates the stack in the same way (see Figure *@figThreeRepresentations@*).

![The same code as a tree, as stack code, and as text. `push b` has just been executed: the three operands are on the stack. %width=80&anchor=figThreeRepresentations](figures/execution-three-representations.png)

Executing this bytecode with `a = 17` and `b = 42` gives the following stack states:

| Instruction    | Stack after   |
|----------------|---------------|
| `push 3`       | `3`           |
| `push a`       | `3, 17`       |
| `push b`       | `3, 17, 42`   |
| `send +`       | `3, 59`       |
| `send /`       | `0.05…`       |
| `send ceiling` | `1`           |

Each instruction corresponds to exactly one node of the tree.

The two structured representations are executed differently, though. In the tree, we go down and then climb back up: we push `3`, `a`, and `b`, climb to the addition, climb again to the division, and finally reach `ceiling`. Since a parent is executed after its children, this is a depth-first, post-order traversal, from left to right. The stack code, on the other hand, is executed linearly, from top to bottom. This is easier to implement: moving to the next instruction only takes incrementing a pointer.

## Goal: Translate a Tree into Stack Code

Our goal is to write a _bytecode compiler_ that takes the tree and produces the list of instructions above.

As a first step, this mini-compiler does not need to generate executable code. Generating the list of instructions as strings is a good intermediate step. How to generate something that a machine can execute comes later.

## Translation Insights

- We should traverse the tree in the same order as we would execute it: depth-first, post-order, left to right (if the language semantics say so).
- We generate the instruction for a node when visiting it, that is, _after_ visiting its children. This is post-order.
- Order is important: to evaluate an instruction, its operands must already be available on the stack.

Each time the traversal visits a node, it generates the instruction, or the instructions, that correspond to this node. The moment matters: code is generated after the children have been visited, not before, and not in between. The last point explains why. All the operands of an instruction must be available when it executes, so the code of the children must come before the code of their parent.

### Evaluation order is decided by the language

The traversal goes from left to right only because the semantics of the language say so. Another language may define another order.

Some languages do not define the order at all. In C, the standard does not specify the order in which the arguments of a function call are evaluated. If each argument is a complex expression, one compiler may evaluate them from left to right and another from right to left: each compiler does as it wants. This is not very practical. If the arguments have side effects, the same program may behave differently from one compiler to another, so it becomes very easy to write buggy programs.

The language we compile in this course has clear and well-defined rules: evaluation goes from left to right.

## Translation Step by Step

We traverse the tree depth-first, in post-order, i.e., bottom up:

1. We start from the bottom: the leftmost leaf `3`. Emit `push 3`.
2. We move to the next leaf, `a`. We cannot translate the `/` yet, because its second operand, the `+`, has not been evaluated. Emit `push a`.
3. Repeat for `b`. Emit `push b`.
4. All operands of `+` are ready. Emit `send +`.
5. All operands of `/` are ready. Emit `send /`.
6. The receiver of `ceiling` is ready. Emit `send ceiling`.
7. When the root has been visited, we are finished.

Let us look more closely at what happens between two steps. The node `3` is a leaf: it has no children, so we can generate its instruction as soon as we reach it.

The traversal does not jump from `3` to `a`, however. After `3`, we climb back to the division. The division still has a child that has not been evaluated, so we go down into the addition. The addition also has children that have not been evaluated, so we go down into `a`, and only there do we generate an instruction. Then we climb back to the addition, which still needs `b`, so we go down again. Once both `a` and `b` have been visited, we climb back to the addition, and this time all its operands are available: its instruction can be generated (see Figure *@figTranslationSendPlus@*). We then climb to the division, and finally to `ceiling`.

During this walk we pass through the division and the addition several times, but we generate code for each of them only once: when leaving the node, on the way up, never on the way down.

![Translating the `+` node: both operands have been visited (orange border), so `send +` can be emitted for the node being visited (red border). %width=80&anchor=figTranslationSendPlus](figures/translation-send-plus.png)

## A Simple Compiler

A simple compiler generates code directly during the traversal:

- it does a case analysis per type of node, using either a `switch` or the Visitor pattern;
- each node encodes one or more instruction objects.

_Case analysis_ simply means that for each type of node, we decide which instructions to generate:

- for a literal, generate an instruction that pushes its value on the stack;
- for a variable, generate an instruction that pushes the value of the variable on the stack;
- for an addition, generate the addition instruction;
- and so on.

For example:

```language=pharo
Compiler >> visitLiteralNode: aLiteralNode
	self generatePushLiteral: aLiteralNode value
```

A literal node contains a value, here an integer. When visiting it, the compiler asks the node for its value and generates the instruction that pushes it.

### Visiting the nodes

In an object-oriented language, the case analysis is naturally written with the Visitor design pattern. If this pattern is not clear to you, this is a good moment to revisit it.

The nodes produced by the parser of this course already support it. Every node class implements the method `acceptVisitor:`, which sends to the visitor the message corresponding to its type of node (see Figure *@figAcceptVisitor@*):

```language=pharo
SmiBinaryOperatorNode >> acceptVisitor: anAbstractVisitor
	^ anAbstractVisitor visitBinaryOperator: self
```

```language=pharo
SmiArrayNode >> acceptVisitor: anAbstractVisitor
	^ anAbstractVisitor visitArray: self
```

![The node classes of the course parser, and the method `acceptVisitor:` of `SmiBinaryOperatorNode`. %width=80&anchor=figAcceptVisitor](figures/smi-accept-visitor.png)

The visitor then implements one small method per case: `visitArray:` for arrays, `visitBinaryOperator:` for binary operators, and so on. This is the same case analysis as with a `switch`, except that each case is a method.

A natural question is whether a visitor that performs the traversal is provided too. The answer is no: the nodes only offer the API to be visited. `acceptVisitor:` tells the visitor which type of node it is facing, and nothing more. Deciding which children to visit, and in which order, is the work of the visitor, that is, of the compiler we write. This is where the post-order, left-to-right traversal has to be implemented.

> TODO(review): the voice says that no visitor is provided, but the System Browser shown during the lecture lists a class `SmiAbstractNodeVisitor` in the package `SmiParser`, next to `SmiAbstractNode`. Check whether it already implements a (generic) traversal, and whether students should subclass it.

## Generating Binary Code Directly

Instead of building instruction objects, the compiler can also directly emit binary opcodes. For our example tree, the traversal could emit a sequence of bytes such as `17 32 33 55 56 48`, one opcode per node.

Nothing changes in the traversal itself. Once we know how the traversal works, we can use it to generate whatever we want.

## A First Translator

Before writing a translator, we should be able to do its work ourselves: if we do not know which code should be generated for a given tree, we cannot write a compiler that generates it for us. This section starts on paper, and then moves to code.

### Translating by hand

Take the expression `1 + 2`. Its tree has the operator `+` at the root, with `1` on the left and `2` on the right. Going from left to right and from the bottom up, we write `push 1`, then `push 2`, and then the addition (see Figure *@figHandTranslation@*):

```
push 1
push 2
+
```

![Translating `1 + 2` by hand: from the expression to its tree, and from the tree to stack code. %width=60&anchor=figHandTranslation](figures/hand-translation-one-plus-two.png)

This is exactly what a compiler does, except that we run it in our head.

### Looking at the tree to translate

The programs to translate are written in the small language of this course and parsed with `SmiParser`. In this language, a program is a list of functions, so an expression cannot appear alone at the top level. To look at the tree of an expression, we put it in the body of a function, without forgetting the semicolon required by the grammar:

```language=pharo
SmiParser parse: '
function foo(){
	3+4 * 12;
}
'
```

Inspecting the result shows a `SmiProgramNode`, which represents the whole program and contains a list of functions. Its only element is a `SmiFunctionNode` with the name `foo`. The body of the function is a `SmiBlockNode`, which contains a list of statements, here only one (see Figure *@figSmiAst@*):

```
SmiProgramNode
  SmiFunctionNode            foo
    SmiBlockNode
      SmiBinaryOperatorNode  +
        left:  SmiNumberNode 3
        right: SmiBinaryOperatorNode  *
          left:  SmiNumberNode 4
          right: SmiNumberNode 12
```

![Inspecting the tree of `3+4 * 12`: the right operand of the `+` node (left pane) is the `*` node (right pane). %width=80&anchor=figSmiAst](figures/smi-ast-inspector.png)

Notice that the operators are shown as `{+(20,20,#(9))}` and `{*(23,23,#(11))}`: the node does not keep only the operator but the whole token, with its position in the text (characters 20 and 23). This is an example of the hybrid trees mentioned at the beginning of the chapter.

### Generating strings

The translator takes the program, which is a tree, and returns the instructions. The class `SmiStackGenerator` does not exist yet: it is a visitor, and it is what we have to write.

```language=pharo
program := SmiParser parse: '
function add(a, b) {
	return a + b;
}
'.

SmiStackGenerator new
	generate: program
```

For the expression `a + b`, the generated code should look like:

```
PUSH A
PUSH B
+
```

> TODO(review): on screen the expected result for the function `add` is only these three instructions, while its body is `return a + b`. The exercise file (`exercises - writing a translator.md`, section 2) also asks for the instruction that represents the return. Decide whether to add a return instruction here, or to say that it is left out of this first version.

The exact representation is a free choice. The result can be one single string in which everything is concatenated, or a list with one string per instruction, which comes close to a list of instructions:

```language=pharo
#(
	'PUSH A'
	'PUSH B'
	'+'
)
```

Start with a program made of a single function: function calls need instructions that we have not seen yet (see the module on Functions). And develop the translator with tests: create a package for it, with a class for the translator and, next to it, a subclass of `TestCase` with the tests.

## Conclusion

- We typically start the translation process from a parse tree, in general an abstract syntax tree.
- Generating stack code requires the same tree traversal as interpreting the tree: here depth-first, in post-order, from left to right.
- The translation can generate binary code directly, or another intermediate data structure, or a textual representation (for example, assembly code).

The last point deserves a few words. Assembly code is nothing more than one big string, which is then passed to an assembler. And generating another data structure is precisely what the phases of an optimising compiler do (see the module on Parsers and Grammars): instead of going directly from the tree to the final code, the same kind of traversal can produce a structure that is much easier to optimise than the final binary code.

## Further Reading

- _Crafting Interpreters_, a good book to get started with interpreters. A free version is available online.
- Tree traversals from other lectures: revise the different algorithms.
- The Visitor and Interpreter patterns in the _Design Patterns_ book (GoF), the reference on the topic.
- The Pharo MOOC, https://mooc.pharo.org, to learn how to program and write tests in Pharo, and the MOOC _Advanced Object-Oriented Design and Development with Pharo_, in particular its videos on the Visitor pattern.
