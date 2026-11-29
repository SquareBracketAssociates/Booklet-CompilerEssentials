
## Exercise 1 — Literals

Draw the AST for:

```smalltalk
42
```

Program -> Sequence -> Statement -> Expression -> MessageExpression -> KeywordMessage -> BinaryMessage KeywordMessagePart -> UnaryMessage -> UnaryMessagePart -> Primary -> Literal -> Integer

---

## Exercise 2 — Variables and Unary Messages

Draw the AST for:

```smalltalk
answer factorial
```

Program -> Sequence -> Statement -> Expression -> MessageExpression -> KeywordMessage -> BinaryMessage KeywordMessagePart -> UnaryMessage -> UnaryMessagePart -> Primary -> Variable -> 'answer'

Sequence new statements: {
    Statement new expression: ( Cascade
        receiver: MessageExpression new messageExpression:
        messages: ( OrderedCollection new: (
            KeywordMessage new selector: 'factorial';
                argument: ( Primary new variable: 'answer' )
        ) )
    )
}

---

## Exercise 3 — Binary Messages

Draw the AST for:

```smalltalk
3 + 4
```

Pay attention to the fact that `+` is a **binary message**, not an arithmetic operation built into the grammar.

---

## Exercise 4 — Unary and Binary Messages

Draw the AST for:

```smalltalk
3 factorial + 2
```

Determine which expression is the receiver of `+`.

---

## Exercise 5 — Keyword Messages

Draw the AST for:

```smalltalk
array at: 3
```

Identify the receiver, selector, and argument of the message.

---

## Exercise 6 — Multiple Keyword Arguments

Draw the AST for:

```smalltalk
array at: 3 put: 42
```

The selector of the message is:

```text
at:put:
```

The message has two arguments.

---

## Exercise 7 — Message Precedence

Draw the AST for:

```smalltalk
object size + 1
```

Use the grammar to determine whether this is parsed as:

```text
object size
```

followed by `+ 1`, or as something else.

---

## Exercise 8 — Parentheses

Draw the AST for:

```smalltalk
(1 + 2) * 3
```

Compare the structure with what you would obtain from:

```smalltalk
1 + 2 * 3
```

The grammar, rather than conventional arithmetic precedence, determines the structure.

---

## Exercise 9 — Assignment

Draw the AST for:

```smalltalk
result := 3 + 4
```

The left-hand side is a variable, while the right-hand side is an expression.

---

## Exercise 10 — Blocks

Draw the AST for:

```smalltalk
[ 1 + 2 ]
```

The expression inside the brackets is the body of a block.

---

## Exercise 11 — Blocks with Arguments

Draw the AST for:

```smalltalk
[ :x | x + 1 ]
```

Your AST should represent:

* the block argument `x`;
* the body of the block;
* the binary message `+`.

---

## Exercise 12 — Cascades

Draw the AST for:

```smalltalk
stream
    nextPut: $A;
    nextPut: $B;
    flush
```

Treat the cascade as a single expression.

Identify:

* the cascade receiver;
* each message in the cascade;
* the arguments of the keyword messages;
* the unary message `flush`.
