# Control Flow 101

Programs do not simply execute one instruction after the other. Conditionals skip code, loops repeat it. Everybody knows how to write an `if` or a `while`; the goal of this chapter is to look briefly at how such changes of control flow are _represented_: in trees, and in linear code using the famous jumps and gotos that everybody loves to hate, together with labels and the patching technique used to generate them. The exercises on stack machines rely on these notions.

## Changing the Execution Flow

In a conditional statement, part of the code must _not_ execute:

```
if (cond) {
    // True case
} else {
    // False case
}
```

Depending on `cond`, either the true case or the false case runs, never both. A code representation must therefore model how to _skip_ code, that is, how to avoid doing certain things.

## Tree Representation and Conditionals

Trees represent branching naturally. Consider the Pharo conditional:

```language=pharo
cond
    ifTrue: [ true ]
    ifFalse: [ false ]
```

Its tree has a _conditional node_ `ifTrue:ifFalse:` with three children: the condition `cond` and two branches, the block on the left and the block on the right. The conditional node decides: does it execute one branch, or the other? If the condition is true at run time, the first branch (the second child, the `true` block) is executed; if it is false, the second branch is executed. The tree expresses the idea of conditional execution in a natural way.

The catch is that to _implement_ this node, in an interpreter or in generated code, we still need to branch. If you think about how you would implement the `if` node of a tree interpreter, you will find that you need a lower-level `if` to do it.

## Tree Representation and Loops

Loops inherit the same simplicity:

```language=pharo
[ cond ] whileTrue: [ body ]
```

This is Pharo syntax, but you can translate it to the syntax of your favourite language. The tree has a _loop node_ `whileTrue` with two children, the condition and the body. The condition is executed repeatedly: as long as it is true, the body is executed again and the condition re-evaluated. Once the condition becomes false, execution moves on to the next instruction, which is the parent or the next sibling of the `whileTrue` node. The loop node decides: does it execute the body again, or does it exit?

Note that the repetition itself does not appear in the shape of the tree: the tree has no edge going "back". The looping behaviour lives entirely in the implementation of the loop node. Again, to implement it, we need to branch.

## Linear Code and Conditionals

Linear code has no nesting. To skip code, it must _jump_, both conditionally and unconditionally. The conditional above becomes:

```
    cond
    jumpIfFalse #falseCase
    // True case code
    jumpTo #continue
    label #falseCase
    // False case code
    label #continue
```

The condition is an instruction like any other. If its result is false, `jumpIfFalse` jumps to the false case, identified by the label `#falseCase`, and the false case code is executed. Otherwise, the jump is not taken: execution continues with the true case code, and once that is done, `jumpTo #continue` jumps over the false case to the label `#continue` placed right after it.

Representing conditionals with jumps thus means _linearising_ the control flow and arranging the jumps so that the two cases execute in a mutually exclusive way (see Figure *@figLinearConditional@*).

![A conditional in linear code: conditional and unconditional jumps, jump targets, and label definitions. %width=80&anchor=figLinearConditional](figures/linear-conditional-jumps.png)

The vocabulary is the following, and it will be very important in the rest of the course:

- **Branches** are _conditional jumps_, such as `jumpIfFalse`: whether they jump depends on a condition.
- **Unconditional jumps**, such as `jumpTo`, always transfer control.
- **Jump targets** are where to jump. Each jump has a target. In reality, targets are addresses or pointers into memory: real machine code uses addresses. In our IR we model them through _label definitions_ such as `label #falseCase`, because labels make the code much easier to read. A label instruction generates no machine code in the end; it only marks a destination for us.

## Linear Code and Loops

Loops are modelled in the same way, but they need to jump _back_. Such jumps are called _backjumps_ or _back jumps_:

```
    label #condCheck
    cond
    jumpIfFalse #exit
    body
    jumpTo #condCheck
    label #exit
```

The code starts with a label marking the beginning of the loop, so we can come back to it. The condition is checked; if it is false, we leave the loop by jumping to `#exit`. Otherwise the body is executed and we jump back to the beginning to check the condition again.

This gives two kinds of jumps (see Figure *@figLinearLoop@*):

- `jumpIfFalse #exit` is a _forward jump_: its target is further down in the code, in code that comes later.
- `jumpTo #condCheck` is a _back jump_: its target is above, in code that already exists.

Back jumps are what allow us to loop. Machine code and linear code in general are executed from top to bottom, from the first instruction to the last; the only way to execute something again is to jump back to it.

![A loop in linear code: a forward jump exits the loop, a back jump repeats it. %width=80&anchor=figLinearLoop](figures/linear-loop-jumps.png)

## Producing Control Flow in Linear Code

A code generator usually produces code in some order, typically top to bottom. Back jumps are easy: their target label has already been generated. Forward jumps are the problem. When the generator emits a forward jump such as `jumpIfFalse #falseCase`, the label `#falseCase` has not been emitted yet: its position is unknown.

We therefore need a strategy to generate jumps whose target will only exist later. The most common strategy, which you will find described everywhere and which is widely used in practice, is _patching_.

## Patching Control Flow

The idea is to store the jump when it is created, for example in a variable of the code generator, and to set its target later, once it becomes available (see Figure *@figPatching@*):

```
    cond
    theJump := jumpIfFalse ???
    // True case code
    jumpTo #continue
    theLabel := label #falseCase
    theJump patchTarget: theLabel
    // False case code
    label #continue
```

The jump is first emitted with an unknown target. When the generator reaches the false case and creates the label, it goes back and patches the stored jump with the label's position, in effect telling it: "here is your label". The generator must therefore keep track of pending jumps so that it can patch them later. The same technique applies to `jumpTo #continue`.

![Patching: the jump is stored when emitted and its target is set once the label is generated. %width=80&anchor=figPatching](figures/patching-control-flow.png)

## Takeaways

- Conditionals and loops modify the control flow of the code: the code no longer executes in a simple linear fashion.
- Such control-flow modifications can be modelled in different ways. Trees express them naturally, but implementing them still requires branching.
- Linear representations, the kind we work with the most in this course, usually require gotos plus labels.
- Generating code may require strategies such as patching to resolve forward jumps.

## Further Reading

- _Engineering a Compiler_, chapter on IR design.
- _Crafting Interpreters_.
