# Generating Abstract Stack Code from an AST

In this exercise, you will implement a code generator that translates the AST of a program into code for an abstract stack machine.

The parser is already implemented. You do not need to modify it.

You can obtain an AST with:

```smalltalk
SmiParser parse: 'aSmiProgram'
```

The language only allows **functions at the top level**. Therefore, the result of code generation is not a single sequence of instructions.

Instead, your code generator must produce a list of generated functions, with one instruction sequence for each function:

```text
Program
   │
   ├── Function ──→ instruction sequence
   ├── Function ──→ instruction sequence
   └── Function ──→ instruction sequence
```

Your goal is to translate the tree-shaped AST into linear abstract stack code while preserving the structure of the functions.

## 1. Understand the target representation

Before implementing the generator, inspect the AST produced for a program containing several functions.

For example:

```text
function add(a, b) {
    return a + b;
}

function main() {
    return add(1, 2);
}
```

Determine:

* how the program represents its functions;
* how each function represents its name;
* how parameters are represented;
* how the function body is represented;
* where the generated instructions for each function should be stored.

Sketch the expected result:

```text
Program
  │
  ├── add
  │     └── instructions
  │
  └── main
        └── instructions
```

The code generator should preserve this function-level structure.

## 2. Generating code for a function

Start with a function containing a very simple body.

For example:

```text
function answer() {
    return 42;
}
```

Generate the instruction sequence for the function.

Determine:

1. which instruction represents the constant `42`;
2. which instruction represents returning the value;
3. what the stack contains immediately before the return;
4. what the generated instruction sequence should be.

Then test:

```text
function answer() {
    return 1 + 2;
}
```

Trace the stack while executing the generated instructions.

## 3. Generating code for expressions

Implement code generation for the basic expression nodes:

* integer literals;
* variable reads;
* variable assignments;
* binary operators.

For each AST node, determine:

1. which instructions must be emitted;
2. what the stack looks like before the generated code;
3. what the stack looks like afterwards.

For example, for:

```text
a + b
```

the generated code must evaluate `a` and `b` and leave their result on the stack.

Test this with:

```text
1 + 2
```

and then with nested expressions.

Use the AST structure to determine the order in which subexpressions are generated.

## 4. Variables and parameters

Functions can have parameters.

Consider:

```text
function add(a, b) {
    return a + b;
}
```

Determine how the generated code accesses `a` and `b`.

Implement the necessary code generation for variable reads.

Then test assignments:

```text
function compute(a) {
    b := a + 1;
    return b;
}
```

Determine how variables are represented by the abstract machine and how assignments affect the generated code.

## 5. Statements

Implement code generation for:

* expression statements;
* `return`;
* `Print`;
* blocks.

For every statement, determine whether its generated code leaves a value on the stack or consumes the value it produces.

Then test functions containing several statements.

## 6. Binary operators

Implement code generation for all binary operators supported by the language.

Test simple expressions first:

```text
1 + 2
1 - 2
2 * 3
6 / 2
1 < 2
1 <= 2
1 = 2
1 > 2
1 >= 2
```

Then test nested expressions.

For each operator, verify the expected stack transformation.

## 7. Assignments

Implement variable assignment.

Test examples such as:

```text
function f() {
    a := 1;
    return a;
}
```

and:

```text
function f() {
    a := 1;
    a := a + 2;
    return a;
}
```

Trace the stack and variable state through the generated instructions.

## 8. Control flow

Implement code generation for:

```text
if expression then {
    ...
}
```

The generated code must evaluate the condition and execute the body only when the condition has the appropriate value.

Represent the control flow using the abstract machine's conditional and jump instructions.

Draw the resulting instruction sequence for a small example before implementing it.

For example:

```text
function positive(a) {
    if a > 0 then {
        Print "positive";
    }
}
```

Pay attention to where labels or jump targets are needed.

## 9. Arrays

Implement code generation for:

```text
Array[10]
a[3]
a[3] := 42
a.size
```

For each construct, determine the order in which its operands must be evaluated.

For example, for an array read, determine the required stack state before the array-read instruction is executed.

Test each construct independently before combining them.

## 10. Function calls

Implement code generation for function calls.

Start with:

```text
foo()
```

then:

```text
foo(a)
```

and finally:

```text
foo(a, b)
```

Determine the order in which arguments are evaluated and placed on the stack.

Then test calls where arguments are expressions:

```text
foo(1 + 2, a)
```

The generated code for a call should refer to the function by its name and leave the returned value on the stack.

Test calls between functions in the same program.

## 11. Generating a complete program

Once individual AST nodes work, implement code generation for the `Program` node.

The program generator should:

1. traverse the list of functions;
2. generate code independently for each function;
3. produce one generated function for each source-level function;
4. preserve each function's name and parameters;
5. associate each function with its generated instruction sequence.

For example:

```text
function add(a, b) {
    return a + b;
}

function main() {
    return add(1, 2);
}
```

should conceptually produce:

```text
add
    <instructions for a + b and return>

main
    <instructions for 1>
    <instructions for 2>
    <instructions for calling add>
    <instructions for return>
```

There should not be one instruction sequence containing the code of both functions.

## 12. Testing the generator

For each AST node supported by the language, have at least one test that verifies its generated code.

Tests should check not only the final result, but also important properties of the generated stack code.

In particular, verify that:

* each source function produces its own instruction sequence;
* function names and parameters are preserved;
* operands are evaluated in the correct order;
* instructions consume the expected stack values;
* instructions leave the expected result on the stack;
* assignments store the intended value;
* function arguments are passed correctly;
* return values are preserved;
* conditional code executes the correct branch;
* arrays are accessed and modified correctly.

The final objective is to implement the translation:

```text
AST Program
     │
     ├── Function AST ──→ Function + instructions
     ├── Function AST ──→ Function + instructions
     └── Function AST ──→ Function + instructions
```

and, within each function:

```text
Function AST
     │
     ↓
recursive traversal
     │
     ↓
abstract stack instructions
```

The generator should operate entirely on the AST. It should not need to inspect or reconstruct the original source code.
