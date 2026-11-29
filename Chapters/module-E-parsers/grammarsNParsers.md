# Parsers and Grammars

Parsing is the first phase of a compiler: it turns program text into a data structure the rest of the compiler can work with. This chapter introduces the parsing phase, grammars as descriptions of languages, the main families of parsing strategies, and the common ways parsers are implemented: parser generators, parser combinators, and handwritten parsers.

This chapter is deliberately an overview. Parsing is probably the most studied and most analysed part of compilation, and many books cover it in depth. In this course we are mostly _users_ of parsers and grammars: we need the basics to understand where the trees we compile come from, and pointers to go further. The rest of the course concentrates on what happens after parsing.

## About Languages

In these complex times, we increasingly communicate with machines using natural language (think of ChatGPT and other large language models). This is quite new, and we leave it out of scope.

Programming still happens in _programming languages_. Even a language model, when asked to do something, often ends up writing a program in a programming language to get the job done. Programming languages are still there, and understanding them is what lets us manipulate them and build tools around them.

Compared to natural languages, programming languages have:

- simpler rules;
- stricter rules;
- ideally, no ambiguity.

Strictness is something we forget once we are used to programming, but we all met it with our first C program: a missing semicolon, a brace that is never closed, a parenthesis too many, and the compiler refuses the program. A language model is forgiving: make a small syntax error and it fixes it for you. A compiler is not.

Absence of ambiguity matters for two reasons. If a construct is ambiguous, say `+` can mean two different things, the machine has to decide which meaning applies in a given context. This disambiguation has to happen somehow, either statically at compile time or dynamically at run time. And if something is hard for a machine to disambiguate, it is usually hard for a human to understand too. Programming languages are, after all, a way for humans to communicate with machines (and nowadays also for machines to talk to machines). A large part of software work is reading and maintaining existing code rather than starting new projects, so code that is easy to read matters.

Finally, programming languages are typically _textual_. There are exceptions, but most of the time programming means writing text.

## The Parsing Phase

Recall the phases of a modern optimising compiler: a frontend (parser, semantic analysis), a mid-end (lowering and optimisations), and a backend (instruction selection, register allocation, code generation). The usual diagram is drawn on two lines: the top line goes from left to right, and continues on the bottom line, again from left to right.

The frontend takes the source code, written in the language being defined, and turns it into a data structure the compiler can manipulate automatically. Further down the pipeline, the program is represented as a graph of instructions, with data dependencies and control flow between them. The compiler transforms these graphs through a series of optimisations, simplifying them step by step, and finally produces target code for the machine we compile for.

Parsing is the very first step of the frontend. It takes source code and produces an abstract syntax tree (AST), a tree of the kind discussed in the module on Code Representation. A parser can itself be made of several components: it usually includes a scanner or tokeniser, discussed below.

## Why Parsing?

Humans write programs as text (though there are other, cooler ways to code). We need to make this text understandable to machines.

_Parsers_ are programs that interpret the text of a programming language according to predefined rules, the rules imposed by the language. They have two main responsibilities:

- **Matching**: checking that the text follows the rules of the language.
- **Productions**: actions executed when a match happens, typically building a data structure.

We all perform matching in our heads when we listen to someone. When a sentence is spoken, we check whether it follows the usual grammar of the language: is there a subject, a verb, an object? Are the verbs and adjectives correctly agreed? We immediately notice when a non-native speaker makes a mistake. Matching is about deciding whether the text is accepted or not.

A human listener is tolerant: a newcomer asking for a soda and a bread roll in broken French will often still be understood, or at least helped. A parser is not. If the text does not match, it simply says "I do not understand": a semicolon is missing, the program is rejected.

The second responsibility starts once the text matches: transforming it into something we can manipulate. This is done with _production rules_: each time an element of the grammar is matched, something is generated. Typically, production rules generate the nodes of a tree.

The rules of the language are described by a _grammar_.

## Parsers and Grammars: A Kitchen Analogy

Think of it as cooking:

- your **program** is the ingredients;
- the **grammar** is the recipe;
- the **parser** is the cook.

The result is something the machine can eat: a data structure. With the right ingredients and the recipe, the cook produces a ratatouille.

The analogy also says what happens when things go wrong. Give the cook the wrong ingredients, say meat and no vegetables, and the recipe cannot be followed: whatever comes out, it is not a ratatouille. A human cook might improvise and get creative with the recipe. A parser does not. It follows the recipe exactly, and that is all.

In our context, the ingredients are the pieces of text given to the compiler. For example, from the program `(3 / (a + b)).ceiling()` and a recipe such as:

```
expression ::= expression binop expression
expression ::= expression.message(args)
...
```

the parser cooks a tree with `ceiling` at the root, `/` below it, and `3` and `+` (with `a` and `b`) below that (see Figure *@figProgramGrammarTree@*).

![A program (the ingredients) and a grammar (the recipe) are given to the parser (the cook), which produces a tree. %width=80&anchor=figProgramGrammarTree](figures/program-grammar-tree.png)

The recipe says exactly when a program is well formed. Here, an expression is either a binary operation, an expression followed by a binary operator (addition, multiplication, and so on) and another expression, or a message send, an expression on which a method is invoked. We could add more cases, for example that an expression can also be an integer. The grammar must be well defined for the parser to match the text on the left against its rules.

Once the parser and the grammar are in place, each time something in the text matches a grammar rule, a tree node is generated. The resulting AST represents exactly the same code as the text: `a` and `b` are at the bottom; the addition consumes them; the division has `3` and the result of the addition as children; and `ceiling` has the result of the division as its only child.

## Grammars

A grammar is a formal description of a language. Grammars come from formal language theory (take a look at Chomsky's work). There is a large body of books and articles on the theory of formal languages, and on the different kinds of grammars it distinguishes. We do not go into it here.

In practice, what we need to know is that a grammar contains two kinds of things:

- a set of **terminals**, the atomic elements of the language: integers, strings, values that are not ambiguous and cannot be decomposed further;
- a set of **derivation rules** (or production rules) describing how they combine. The rule describing binary expressions is an example. Rules let us build complete elements and compose them.

### An integer number grammar

Here is a grammar for integer numbers:

```
ntNumber --> ntDigit, ntNumber | ntDigit.
ntDigit  --> ($0 - $9).
```

This grammar has two rules, `ntNumber` and `ntDigit`. The notation reads as follows:

- the arrow `-->` introduces the definition of a rule: the name of the rule is on the left, its definition on the right;
- the comma `,` combines elements in sequence;
- the vertical bar `|` separates alternatives.

So the grammar reads:

- a _number_ is either a digit followed by a number, or a single digit;
- a _digit_ is a character ranging from `0` to `9`.

Is `0` a number? Yes: a number can be a single digit, and `0` is a digit. Is `17` a number? Yes: it starts with `1`, which is a digit, followed by `7`, which is a number since it is a digit. This is a _recursive_ definition of a number.

Since a parser works on text, the elements it manipulates are characters. The terminals of this grammar are therefore the characters `0` to `9`. The rules define what a number is and what a digit is.

## Matching Is About Language Rules

With a parser built from this grammar:

```language=pharo
MyParser matches: '0'.     "true: a sequence of digits"
MyParser matches: '99'.    "true: a sequence of digits"
MyParser matches: '+'.     "false: not a digit"
```

`+` is rejected because it matches none of the rules: it is not a character between `0` and `9`, and it is not a digit followed by a number. The parser does not let it through.

Some cases are more subtle:

```language=pharo
MyParser matches: ''.
MyParser matches: '20000000000000000000'.
```

The empty text does not match: a number has at least one digit, and the grammar has no rule for the empty string, so when the parser reaches an empty string no rule applies.

The second string does match: it is a perfectly valid sequence of digits. But it is a 65-bit number. Can we put it in memory? It does not fit in a general-purpose register of the machines we use today. Yet the grammar accepts it without complaint.

The grammar only describes the _syntax_ of the language. Some properties are impossible, or not easy, to capture in a grammar. This is why compilers have other phases after parsing: type checking, or more generally semantic checks, are the places where the compiler would detect that this integer cannot be represented.

## Production Rules

Matching alone only answers yes or no. _Production rules_ attach an action to each match. A typical production is: for each match, generate a parse tree node.

```language=pharo
MyParser parse: '0'.
```

The parser checks whether `0` matches something. It matches the character range of `ntDigit`, so it is a digit, and the parser generates a `digit` node containing `0`.

```language=pharo
MyParser parse: '99'.
```

produces a `number` node containing a `digit` (`9`) and a nested `number` node, itself containing a `digit` (`9`) (see Figure *@figProductionRulesParseTrees@*).

![Parse trees produced for `'0'` and `'99'` by the number grammar with a production rule generating one node per match. %width=80&anchor=figProductionRulesParseTrees](figures/production-rules-parse-trees.png)

With such a production rule, the tree records every derivation: every grammar rule that matched, in the order the parser went through the grammar. If you think about how you would walk through the grammar by hand to recognise `99`, the parse tree is exactly the trace of that walk.

Even for such a small input, the parse tree already becomes complex. Who would want to represent `99` with a tree like that? Parse trees that mirror every grammar rule quickly get large, and compilers look for simplifications.

## Tokenisation and Parsing

Parsing is therefore typically separated into two steps:

- **Lexing, scanning, or tokenisation** breaks the text into small meaningful chunks, called _tokens_.
- **Parsing proper** makes sense of those chunks, following the grammar.

For example, `(37 / (top + bottom)).ceiling()` is first broken into tokens such as `(`, `37`, `/`, `(`, `top`, `+`, `bottom`, `)`, `)`, `.`, `ceiling`, `(`, `)` (see Figure *@figTokenizationExample@*).

![Tokenisation splits the source text into meaningful chunks before parsing. %width=80&anchor=figTokenizationExample](figures/tokenization-example.png)

`37` is meaningful by itself: it is one token, a larger unit than its individual characters. A tokeniser typically splits the program using whitespace and separator characters such as dots, parentheses, and operators. It identifies integers, sequences of characters that could be identifiers, and so on. Once the tokens are identified, the grammar can be expressed in terms of tokens instead of characters.

### Grammars distinguish tokens

The grammar can reflect this split, with token rules on one side and the main grammar rules on the other. Many parser generators can derive the tokeniser automatically from the token rules.

```
"Token rules"
ntNumber --> ntDigit, ntNumber | ntDigit.
ntDigit  --> ($0 - $9).

"Main grammar rules"
ntExpression --> ntNumber ntBinOp ntNumber
ntBinOp      --> '+' | '*'
```

Parsing `'3 * 177 + 27'` now produces a much cleaner tree, whose leaves are whole numbers (`3`, `177`, `27`) combined by `*` and `+` nodes, instead of individual digits.

### Making the expression rule recursive

Look again at the main rules above: something is wrong. The grammar is not exactly wrong, but the example does not match it. The rule `ntExpression --> ntNumber ntBinOp ntNumber` only describes a _single_ binary operation between two numbers, such as `3 * 177`. It does not allow several operations in a row. Nothing in this grammar says that the multiplication node can have an addition node as a child, so the tree shown for `'3 * 177 + 27'` cannot be produced by it.

What is missing is recursion. An expression should be either a number, or a number followed by a binary operator and another _expression_:

```
"Main grammar rules"
ntExpression --> ntNumber
ntExpression --> ntNumber ntBinOp ntExpression
ntBinOp      --> '+' | '*'
```

![The main rules made recursive, so that `'3 * 177 + 27'` can be parsed. %width=80&anchor=figRecursiveExpressionGrammar](figures/recursive-expression-grammar.png)

With this version (see Figure *@figRecursiveExpressionGrammar@*), parsing `'3 * 177 + 27'` goes as follows:

1. The parser finds `3`, which is a number.
2. It then finds `*`, a binary operator. So the second alternative applies: the left part must be a number (it is: `3`) and the right part must be an expression.
3. It continues reading and finds `177`, which matches the number rule, followed by `+`, a binary operator. The second alternative applies again: the left part of `+` is a number (`177`) and its right part must be an expression.
4. It reads `27`, which is a number, and therefore an expression by the first alternative.

Everything matches, and the tree has `*` at the root, `3` on the left, and the `+` node with `177` and `27` on the right.

> TODO(review): with this grammar every binary operator has the same precedence and operations group to the right, so the tree means `3 * (177 + 27)`. Neither the usual arithmetic precedence (`(3 * 177) + 27`) nor Pharo's left-to-right evaluation of binary messages (also `(3 * 177) + 27`) gives this tree. Decide whether to say so here (a good hook to discuss precedence and associativity in grammars) or change the example.

## Common Parsing Strategies

There are two big families of parsing strategies:

- **Top-down parsing**, for example LL parsers and recursive descent parsers:
  - start working from the top of the tree;
  - apply derivation rules left to right.
- **Bottom-up parsing**, for example LR parsers:
  - start by detecting the leaves of the tree;
  - apply derivations upwards, matching the terminals.

A top-down parser starts from the topmost rules of the grammar and works its way down, determining the children of each node. The name _recursive descent_ says exactly that: the parser recurses, descending the tree. A bottom-up parser does the opposite: it first recognises the leaves, then reconstructs the parents according to the rules that match. The algorithms behind the two families are completely different.

### Top-down vs. bottom-up

Each strategy has its advantages and drawbacks.

Top-down parsing:
- is conceptually simple and simple to implement;
- is less efficient when the grammar is ambiguous, requiring lookahead or backtracking;
- suffers from ambiguities: grammars often need to be adapted.

When the language has ambiguous constructs, a top-down parser cannot always tell which rule to apply from the current token alone. It has two options. With _lookahead_, it looks at several tokens ahead to know whether it is in the right rule. With _backtracking_, it tries one rule and, if it does not match, goes back and tries another one, and so on. In practice, when working with top-down parsers, we try to eliminate ambiguities from the grammar itself.

Bottom-up parsing:
- has complex implementations;
- handles a larger set of languages, in particular more complex ones;
- resolves ambiguities better.

## Popular Parser Implementation Strategies

Whether you write a parser at work or look at the parsers of existing projects, you will find three implementation strategies in the wild:

- **Parser generators** generate a standalone parser from a grammar.
- **Parser combinators** follow a functional style: parsers are composed functions.
- **Handwritten recursive descent parsers.** In 2023, 7 of the top 10 languages used one! (See https://kddnewton.com/2023/06/12/rewriting-the-ruby-parser.html.)

Even though there are plenty of tools to generate parsers and libraries to combine them, most parsers used in practice today are written by hand, as top-down recursive descent parsers. The linked post looks at the top languages of the 2023 Stack Overflow survey: most of their main implementations use a handwritten parser.

> TODO(review): the languages named orally are hard to make out in the recording (Java, Python, and possibly Go). Check the list against the linked post before naming any.

Why write parsers by hand? Because in the end it gives much more flexibility. With a handwritten parser we lose an explicit grammar, but we gain the freedom to do what we want: special-case a construct here, take a shortcut there, gain performance, and so on. This is a real practice, not a curiosity.

### Parser generators

Tools such as `yacc` take a grammar as input and produce a parser specialised for that grammar.

In kitchen terms, a parser generator is a master chef who trains a new apprentice cook from a recipe. The apprentice knows how to cook that recipe, and only that one: the generated parser is specialised for one language and is of no use for another grammar.

### Parser combinators

Examples include Haskell parser combinators and PetitParser in Pharo. Small parsers each encode a part of the grammar, and combining them forms a full parser.

Parser combinators were popularised by functional programming, Haskell in particular. Each parser is a function, and each grammar rule is simply a small function. The different ways of combining parsers (sequence, alternative, repetition) are function composition. Those who have done functional programming will feel at home.

In the kitchen, this is a team of small cooks, each good at one task: one cuts the aubergines, another the tomatoes, another the courgettes. Combined, the team makes the whole ratatouille: the combination is a parser specialised for the full language.

### Handwritten parsers

Here the programmer knows the grammar and codes the parser by hand. The result is also a parser specialised for the grammar, but the grammar lives in the programmer's head and in the code.

### Comparing strategies

Parser generators:
- are typically bottom-up;
- only need a grammar;
- are difficult to tweak and adapt to specific needs.

Parser combinators and handwritten parsers:
- are typically top-down, since top-down parsing is the easiest to implement by hand;
- embed the grammar in the code; it is not explicit. The knowledge of the grammar stays hard-coded in the parser;
- are easier to tweak and adapt, with many small local adjustments possible.

## Takeaways

- Grammars and parsers form a large and well-studied topic.
- They are used to recognise languages and, more often, in compilation, to produce data structures representing the code (for example, ASTs).
- Practical solutions are combinators, generators, and handwritten parsers. Each project chooses its own.

In this course, we do not write a parser. A ready-made parser is provided, generated from a grammar with a parser generator. We look at it and use it, but we do not need to modify it.

> TODO(review): the name of the parser generator used for the course parser is not clear in the recording. Name it here (SmaCC?) if relevant.

## Further Reading

- Any compiler book: a large part of a typical compiler book is devoted to parsing.
- Blog posts about the parsers of popular languages, such as the Ruby parser post linked above.
- _The Fuzzing Book_, Grammars chapter, A. Zeller et al. https://www.fuzzingbook.org/html/Grammars.html. Grammars come back later in this course, as a tool to test compilers (see the module on Compiler Testing).
- Laurence Tratt's writing on parsing.
- The compiler books listed in the introduction.
