# Register Machines

Stack machines pass values through an implicit stack. Register machines name their operands explicitly. This chapter introduces register machines, compares two-address and three-address code, distinguishes machine code from assembly code, explains how comparisons and conditional jumps work, and presents instruction sets (the RISC and CISC models) and their encoding.

The chapter covers many topics, some of them only on the surface. They form the general culture needed to read the output of real compilers and to follow the next chapters, even though the exercises practice only a small part of them.

## Register Machines

In a stack machine, instructions share data through a stack: one instruction pushes a value, a later one pops it. In a register machine, operands are exchanged through explicit _registers_:

```
A := B + 1
```

In any programming language this reads as an assignment. In a register machine, `A` and `B` are registers. The instruction adds the value held in register `B` to the constant `1` and stores the result of the operation in register `A`.

Each machine defines its own set of registers, which can be:

- fixed in number or infinite;
- physical (real CPU registers) or virtual/symbolic.

An abstract register machine can offer an infinite number of registers, in the same way as the stack machine we studied earlier was abstract. Physical registers are the ones that really exist in a CPU, such as `rax` on x86-64 or `r1` on ARM. A machine can also propose virtual or symbolic registers, possibly with a semantics different from the one of physical registers.

## Register Instruction Sets

Many different machines exist: x86, ARM, abstract machines, and so on. x86 processors equip most of the computers around us. ARM processors propose a completely different set of instructions. Other machines exist to teach, to serve as an intermediate step in a compiler, or to build formal models.

Each machine defines a programming model called its _instruction set architecture_ (ISA): the set of instructions that the machine offers, and how we use them to manipulate the machine and perform operations on it. Instruction sets differ along several design dimensions:

- **operand design**: three-address code (3AC) vs. two-address code (2AC);
- **set complexity**: RISC vs. CISC;
- **encoding**: fixed-size vs. variable-size instructions.

In `A := B + 1`, `A` is the _destination_ and `B` and `1` are the _sources_, as shown in *@figRegisterInstructionOperands@*.

![Destination and source operands of a register instruction. %width=40&anchor=figRegisterInstructionOperands](figures/register-instruction-operands.png)

These dimensions are not strict categories. RISC-V, for example, is an open-source architecture designed to be extended. Its base instructions all have the same size, and one of its extensions adds a subset of compressed, shorter instructions. A RISC-V program can therefore mix fixed-size and variable-size encodings.

## Two-Address Code

In _two-address code_ (2AC), an instruction has two operands: a register and a constant, a register and a memory address, or two registers. One register is both a source and the destination. Warning: one operand register gets overwritten! The value it held before the instruction is lost.

Two notations coexist for real assembly code. The destination can be written on the left (Intel notation):

```
ADD A, B      ; equivalent to A := A + B
```

or on the right (AT&T notation):

```
ADD B, A      ; equivalent to A := B + A
```

In both cases `A` is a source, because its value takes part in the addition, and it is also the destination, because the result is stored in it. Many machines and tools use one or the other of these notations, so it is important to be able to read both.

### Two-address code example

The expression `(3 / (a + b)).ceiling()`, with `a = 17` and `b = 42`, becomes:

```
LOAD t1 a
LOAD t2 b
ADD t1 t2
LOAD t2 3
DIV t2 t1
CEILING t2
```

This is pseudo-assembly: `t1` and `t2` are two virtual registers of a machine that does not exist. Before reading such a listing, we have to determine on which side the destination is. The `LOAD` instructions put their destination register on the left, so we assume that `ADD` and `DIV` follow the same convention: `ADD t1 t2` stores its result in `t1`, and `DIV t2 t1` divides `t2` by `t1` and stores the result in `t2`.

Executing it, the registers evolve as follows:

| Instruction  | t1   | t2    |
|--------------|------|-------|
| `LOAD t1 a`  | 17   |       |
| `LOAD t2 b`  | 17   | 42    |
| `ADD t1 t2`  | 59   | 42    |
| `LOAD t2 3`  | 59   | 3     |
| `DIV t2 t1`  | 59   | 0.05… |
| `CEILING t2` | 59   | 1     |

Note how `ADD t1 t2` overwrites `t1` and how `DIV` overwrites `t2`.

The computation is very similar to the one of a stack machine, with one important difference. With a stack we only push and pop. With registers, each write replaces the previous value, and the replaced value is gone: here we lose `17` when executing `ADD t1 t2`, and `42` when executing `LOAD t2 3`. The program is correct only because neither value is needed afterwards. In a high-level programming language we create as many temporary variables as we want. In a register machine we usually have a small number of registers, so we have to take care not to overwrite a value that is still needed.

## Three-Address Code

In _three-address code_ (TAC or 3AC), instructions generally have three operands: one destination and two sources. The two operands of the operation are there, and the destination is explicit too. Many notations can be found in the wild:

```
A := B + C
ADD A, B, C     ; destination on the left (Intel notation)
ADD B, C, A     ; destination on the right (AT&T notation)
```

The first notation is infix: the operator is between its two operands. The other two are prefix: the operator comes first, and the `+` is replaced by the word `ADD`. As with two-address code, the destination can be on the left or on the right. Having it on the left is usually more natural in three-address code, but some compilers produce the other form.

In this course we write three-address code with `:=`, because it is easier to read. We do not always have the choice: when we read the assembly code produced by a C compiler, we have to read the notation that this compiler uses.

### Three-address code example

The same expression in three-address code:

```
t1 := LOAD a
t2 := LOAD b
t1 := ADD t1 t2
t2 := 3
t2 := t2 / t1
t2 := CEILING t2
```

The register states are the same as in the two-address version, ending with `t2 = 1`. The difference is that the destination is now explicit, so it may differ from both sources.

## The CISC and RISC Models

- **CISC** (Complex Instruction Set Computer) denotes a machine with lots of instructions and a complex encoding. Examples: x86, AMD.
- **RISC** (Reduced Instruction Set Computer) denotes a machine with few instructions and a simple encoding. Examples: ARM, RISC-V.

A RISC machine offers fewer instructions and fewer choices. To obtain the effect of one CISC instruction we may have to combine several RISC instructions: a small number of basic instructions is combined to do complex things. A CISC machine, on the contrary, offers instructions that are themselves combinations of other instructions and that serve one particular task.

The frontier is blurred in practice. The R of ARM stands for RISC (_Advanced RISC Machines_), and the first ARM processors were clearly RISC. Today's ARM is somewhere between the two families: the manual describes many variants of the addition alone. RISC-V is usually presented as a reduced set. Knowing the two families remains useful to understand the choices behind an instruction set.

## Conditional Jumps and Status Registers

In most stack machines, a comparison leaves a boolean on the stack, and a conditional jump consumes this boolean to decide whether to jump. Where does the result of the comparison go when there is no such stack?

Register machines store the result of comparisons in a special register, called the _status register_ or the _flag register_. Other names exist for the same thing, for example the _condition code register_.

A status register contains _binary flags_: each bit of the register is a flag that gives one piece of information about a previous operation. One bit says whether the first compared value was greater than the second one, another whether it was lower, another whether they were equal, another whether the operation overflowed, and so on. *@figStatusRegisterFlags@* shows a simplified status register: the last comparison was not "greater than", it was "lower than", the operands were not equal, and there was an overflow.

![A simplified status register made of binary flags. %width=35&anchor=figStatusRegisterFlags](figures/status-register-flags.png)

Instructions fall into three groups with respect to these flags:

- some instructions _set_ or _unset_ some flags, typically comparisons;
- other instructions _read_ the flags to take a decision, typically conditional jumps;
- **most instructions neither modify nor read them**.

### Status registers in different ISAs

In some architectures, such as x64 and ARM64, the status register is a special register that is _used implicitly_:

```
CMP A, B
JumpIfGreaterThan targetLabel
```

`CMP` compares `A` and `B`, and the jump goes to `targetLabel` if `A` is greater than `B`. Nothing in this code mentions a status register, nor how the two instructions communicate. The comparison implicitly writes the flags, and the jump implicitly reads them. The price of this conciseness is that the programmer, or the compiler, has to keep this hidden link in mind.

In other architectures, such as RISC-V and MIPS, the result of the comparison is _explicit_, stored in a general purpose register:

```
RESULT := CMP A, B
JumpIfGreaterThan RESULT targetLabel
```

Here the result of the comparison goes to the register `RESULT`, and the jump reads this register: if it says that `A` was greater than `B`, the jump is taken. Otherwise execution continues with the next instruction. The link between the two instructions is visible in the code, as *@figStatusRegisterImplicitExplicit@* shows. This makes the code easier to understand, and also easier to analyze for a tool.

![Implicit and explicit uses of the result of a comparison. %width=80&anchor=figStatusRegisterImplicitExplicit](figures/status-register-implicit-explicit.png)

> TODO(review): the voice says that implicit status registers are typical of CISC architectures and explicit ones of RISC architectures. The slide gives ARM64 (listed as RISC in this chapter) among the implicit ones, so the text above follows the slide and does not repeat the CISC/RISC association.

> TODO(review): the pseudo-code above is generic. Real RISC-V branches (`blt`, `beq`, …) compare two registers directly, and `slt` produces 0 or 1 in a register. Decide whether the text should say it.

### Be careful: comparisons are not the only instructions that write the flags

Additions and subtractions can write the status register too. An addition or a subtraction can overflow: registers have a fixed size, and the result of the operation may not fit. The machine then sets the overflow flag. A subtraction whose result is zero, which means that its two operands were equal, sets the zero flag, and a conditional jump can use this flag to know whether the operands were equal.

This is useful, but it is also a source of mistakes. In the following code, the comparison sets or unsets the zero flag, and the addition may change the overflow flag. The two flags do not conflict, so the jump still depends on the comparison:

```
CMP R1, 0
ADD R1, R2          ; may change the overflow flag
JumpIfZero label    ; reads the zero flag set by CMP
```

If we replace the addition by a subtraction, the subtraction also writes the zero flag. The jump now depends on the result of the subtraction, not on the comparison:

```
CMP R1, 0
SUB R1, R2          ; overwrites the zero flag!
JumpIfZero label    ; reads the zero flag set by SUB
```

> TODO(review): this pair of examples comes from `TODOs.md`, not from the voice. On real machines an addition often writes the zero flag as well (x86 `add`, ARM64 `adds`), and plain ARM64 `add`/`sub` write no flag. The first example may need to be adapted.

## Machine Code and Physical Machines

_Machine code_ is the binary representation of code: bytes executed by a machine, such as a CPU or a GPU. Think of CPUs as very fast interpreters of machine code. They are fast because they are made of hardware. Apart from this, there is little difference with an interpreter: a CPU reads the next instruction and performs the corresponding operations.

Each physical machine has its own ISA and its own binary encoding of it. The definition of the architecture specifies how each instruction is encoded in binary. Thanks to it, humans and programs can write code in a textual representation, such as assembly, and leave to another program the task of encoding it into the bytes that the CPU understands.

Physical machines are typically register machines, although they support some stack operations. Real code mixes the two, so what we learned about stack machines is still useful to work with real register machines.

For example, the bytes `#[31 32 3 213 76 1 0 88]` are two ARMv8 instructions.

## Machine Code vs. Assembly Code

Assembly is a programming language: it is _not_ machine code. It is a very low-level one, and some people would argue that it is not a programming language at all, as others do for HTML. What matters here is that when we write assembly we write a text, a program, and not the binary machine code itself.

Assembly is translated into machine code by a compiler called an _assembler_. The bytes above correspond to the assembly:

```
nop
ldr x12, #40
```

As *@figMachineCodeVsAssembly@* shows, the first four bytes encode the `nop` and the last four encode the `ldr`.

![The same two ARMv8 instructions in assembly and in machine code. %width=80&anchor=figMachineCodeVsAssembly](figures/machine-code-vs-assembly.png)

The words are close and easily confused: _assembly_ is the code, and the _assembler_ is the program that translates it into binary. Many texts and blog posts exchange them and call the language "assembler". The vocabulary is not the important part. The important part is to know whether we talk about the program we write, the program that translates it, or the result of the translation.

For simplicity, in this course we use assembly examples to represent machine code: only machines read the binary form comfortably. In practice we read a lot of assembly, and write a few small pieces of it, to get used to this level of instructions.

## Machine Code Instructions

Instructions are written as a mnemonic followed by operands:

```
mnemonic op1 op2 op3 …
```

The mnemonic is the name of the instruction, that is, the operation to perform. Two-address machines typically have two operands, and three-address machines three. Some instruction sets are irregular: some instructions take two operands, others three.

For example:

```
load  r2 [r1, #40]
add   r3 r2 r1
store [r1, #40] r3
```

> TODO(review): the slide "Machine Code Instructions" and the slide-based chapter write `load r1 [r1, #40]`. The slide "Machine Code Instruction Operands" writes `load r2 [r1, #40]`, and the voice explains that version. We use `r2` here, since with `r1` the address needed by the `store` would be overwritten. Fix the slide?

Basic instructions include:
- writing data to memory;
- reading data from memory;
- arithmetic (`+`, `-`, `*`, …);
- bit instructions (shift, bitAnd, …);
- control flow (jump, jump-if).

Most machines offer these instructions in one form or another. Their names change from one machine to the other, so we have to learn to recognize them: this instruction reads data from memory, so it is a load, and that one writes data to memory, so it is a store, even if it is not written that way.

### Operands

The basic operand types are:

- **immediate numbers**, encoded directly in the instruction bytes, e.g., `#40`;
- **registers**, small memories inside the CPU, e.g., `r1`, `r2`, `r3`;
- **memory addresses**, computed from registers and/or immediates, e.g., `[r1, #40]`.

Most instruction sets work with these three types of operands, with some variations. Reading and writing memory requires a way to represent addresses. An address can be given by a register, by an integer, or by a combination of both. In the notation used here, everything between square brackets is a memory address.

Let us read the previous example again, one instruction at a time:

1. `load r2 [r1, #40]` takes the value of `r1`, adds an offset of 40 bytes to it, interprets the result as a memory address, reads the memory at this address, and stores the value read in `r2`.
2. `add r3 r2 r1` adds the values of `r2` and `r1` and stores the result in `r3`.
3. `store [r1, #40] r3` writes the value of `r3` to memory, at the address `r1 + 40`.

Readers used to C pointers will recognize the first instruction:

```language=c
r2 = *(r1 + 40);   /* 40 counted in bytes */
```

### Registers

Registers are small memories inside the CPU, of a fixed size:

- some are for general use;
- some are specific, for example for floating-point numbers;
- some are for the CPU itself, not for us.

And there are very few of them! Old machines had 4, 8 or 16 registers. Their number grew little by little, and more modern machines have 32 or 64.

> TODO(review): the audio is ambiguous here and mixes the number of registers and their size ("8, 4, 8, 16 […] 32, 64 registres"). x86-64, for example, has 16 general purpose registers.

Most registers are _general purpose_: we can use them for anything, for example as temporary variables. Others have a specific use. Floating-point numbers can only be stored in specific registers, because the instructions that manipulate them only work on those registers. Finally, some registers serve the internal management of the CPU, and we usually do not touch them. For example, a CPU has a register that counts the cycles executed since it started. It is useful to write profilers and other tools that observe the CPU, and we ignore it otherwise.

## Binary Encoding

Each ISA has its manual describing how instructions are encoded in binary. For ARM, this is the _Arm Architecture Reference Manual for the Armv8-A architecture profile_. This manual has more than a thousand pages. It describes the architecture of the CPU and all the instructions it provides, and it tells compiler and assembly developers how each instruction is encoded.

*@figArmAddEncoding@* shows the encoding of one of the many additions of ARMv8, the addition of a register and an optionally shifted register.

![Encoding of the ADD (shifted register) instruction in the Arm manual. %width=80&anchor=figArmAddEncoding](figures/arm-add-encoding.png)

An instruction occupies 32 bits, that is, 4 bytes. The diagram gives the meaning of each bit, from bit 31 on the left to bit 0 on the right:

```
 31  30  29  28      24  23 22  21  20  16  15    10  9   5  4   0
 sf   0   0  0 1 0 1 1   shift   0    Rm      imm6      Rn     Rd
```

- `Rm`, `Rn` and `Rd` are registers: the two sources and the destination. Each takes 5 bits, which is enough to designate 32 registers.
- `imm6` is a small immediate integer encoded on 6 bits in the instruction itself.
- `sf` selects the variant of the instruction: 32-bit when it is 0, 64-bit when it is 1.
- The constant bits identify the instruction.

Anyone who has inspected network traffic will find this familiar: it looks like the description of a network frame, where each bit has a position and a meaning.

The job of the assembler is now clear. It reads a program in assembly, and each time it finds an `add` that matches this form, it encodes it as described in the manual.

## Reading the Output of a C Compiler

The tool Compiler Explorer ([https://godbolt.org](https://godbolt.org)) shows the assembly code that a compiler produces for a small program. The same C code can be compiled for different ISAs, with different compilers and versions, which makes it a good way to observe the notions of this chapter in real code. The listings below were obtained with clang, without optimization (`-O0`).

### Returning a constant

```language=c
int get_value(void)
{
    return 42;
}
```

For x86-64, the compiler produces:

```
get_value:
        push    rbp
        mov     rbp, rsp
        mov     eax, 42
        pop     rbp
        ret
```

The interesting instruction is `mov eax, 42`: it copies the constant 42 into the register `eax`. The instructions around it (`push`, `mov rbp, rsp`, `pop`) manage the call stack, the subject of a later chapter.

Note that `ret` has no operand. The source code says `return 42`, while `ret` only says "return". The returned value must therefore be somewhere else, and we can infer where: the result of a function is stored in `eax`.

With optimizations enabled (`-O3`), the instructions that manage the call stack disappear, since they are not needed here.

> TODO(review): during the demo the `-O3` output was described as a single `ret`, the rest being removed as dead code. In the recording the output pane is scrolled and shows only its third line, `ret`. The first two lines are hidden, and the expected output still contains `mov eax, 42`. To be checked on Compiler Explorer.

### Using the result of a call

```language=c
int toto(void){
    return 1 / get_value();
}
```

For x86-64:

```
toto:
        push    rbp
        mov     rbp, rsp
        call    get_value
        mov     ecx, eax
        mov     eax, 1
        cdq
        idiv    ecx
        pop     rbp
        ret
```

After the `call`, the value returned by `get_value` is in `eax`, which confirms our inference. But `eax` is also needed for something else: the dividend `1`. The compiler therefore first moves the result from `eax` to `ecx`, then puts `1` in `eax`. Without this first move the result of the call would be overwritten, exactly the danger we saw with two-address code. `cdq` is a sign extension required by the division. The division itself, `idiv ecx`, names only one operand: the others are implicit. *@figGodboltX86Division@* shows the source code and the output side by side.

![Division of a constant by the result of a call, compiled for x86-64. %width=80&anchor=figGodboltX86Division](figures/godbolt-x86-division.png)

### Multiplication and addition: two forms in the same ISA

If we replace the division by `1 * get_value()`, the body becomes a shift. The compiler tries to be clever even without optimizations:

```
        call    get_value
        shl     eax, 0
```

With `17 * get_value()`, we obtain a real multiplication, shown in *@figGodboltX86Multiplication@*:

```
        call    get_value
        imul    eax, eax, 17
```

![Multiplication compiled for x86-64: three operands. %width=80&anchor=figGodboltX86Multiplication](figures/godbolt-x86-multiplication.png)

And with `17 + get_value()`, an addition, shown in *@figGodboltX86Addition@*:

```
        call    get_value
        add     eax, 17
```

![Addition compiled for x86-64: two operands. %width=80&anchor=figGodboltX86Addition](figures/godbolt-x86-addition.png)

The multiplication is three-address code: `eax := eax * 17`. The addition is two-address code: it takes the value of `eax`, adds 17 to it, and puts the result back in `eax`. The two forms coexist in the same instruction set. In all these listings the destination is on the left, so this is the Intel notation.

> TODO(review): the voice calls this notation AT&T while describing a destination on the left. The slides, and the listings on the screen, say that the destination on the left is the Intel notation.

### The same program for ARM

Compiled for ARM (armv8-a clang), the last version of the program becomes:

```
get_value:
        mov     w0, #42
        ret

toto:
        stp     x29, x30, [sp, #-16]!
        mov     x29, sp
        bl      get_value
        add     w0, w0, #17
        ldp     x29, x30, [sp], #16
        ret
```

![Addition compiled for ARM: three operands. %width=80&anchor=figGodboltArmAddition](figures/godbolt-arm-addition.png)

The code of `get_value` is similar: it puts 42 in a register, named `w0` here, and returns. It contains no instruction to manage the call stack. In `toto` (*@figGodboltArmAddition@*), the addition is now three-address code, since the destination and the source are separate operands. `add w0, w0, #17` takes the value of `w0`, adds 17, and stores the result in `w0`. The result is again on the left.

> TODO(review): the voice supposes that the compiler optimized the stack management away in the ARM version of `get_value`. The listing is compiled with `-O0`. A simpler explanation could be that `get_value` calls no other function, so it does not need to save `x29` and `x30`.

These small readings always follow the same steps: find which registers are used, find which instruction does the computation, and decide which model it follows (two or three operands, destination on the left or on the right). Some instructions remain mysterious at first, and it is fine to ignore them.

A natural question is whether we can choose the notation. Compilers offer options for this. When compiling C on our own machine, we can ask the compiler to output assembly in the flavour we prefer.

## Generating Machine Code from Pharo

The `SmiCodeGenerator` used in the exercises lets us do the reverse: write instructions ourselves, and look at the machine code they become. Its assembly language is neither the one of Intel nor the one of ARM. It is an abstract one, and the generator translates it for a given architecture, `aarch64` (64-bit ARM) or `x64`.

```language=pharo
program := SmiCodeGenerator aarch64
	assemble: [ :asm |
		asm MoveCq: 10 R: R0.
		asm MoveCq: 20 R: R1.
		asm RetN: 0
	].
```

We ask a code generator for a given architecture to assemble a block. The block receives an assembler as argument and uses it to generate instructions. `MoveCq: 10 R: R0` moves the constant 10 to the register `R0`. This is yet another convention to learn: here the destination is on the right.

The result is a `SmiProgram`. Inspecting it (*@figSmicProgramInspector@*) shows its architecture and the generated machine code, a real sequence of bytes starting with `64 1 128 210 129 2 128 210 …`.

![Inspecting the machine code of a program. %width=80&anchor=figSmicProgramInspector](figures/smic-program-inspector.png)

### Disassembling

Bytes are hard to read, so we ask for the opposite translation, from machine code to assembly. The argument is the number of instructions to disassemble:

```language=pharo
program disassemble: 10
```

```
'00001000': mov x0, #10
'00001004': mov x1, #20
'00001008': ret
'0000100C': nop
'00001010': msr S0_3_C2_C0_0, x0
'00001014': msr S0_3_C2_C0_0, x0
…
```

![Disassembling the program generated for aarch64. %width=80&anchor=figSmicDisassembleAarch64](figures/smic-disassemble-aarch64.png)

Each line gives the address of an instruction in memory, in hexadecimal, and its assembly (*@figSmicDisassembleAarch64@*). `MoveCq: 10 R: R0` became `mov x0, #10`: the destination is on the right in our abstract assembly and on the left in the ARM one.

We wrote three instructions and asked for ten. What are the seven others? Everything after the `ret` is not part of our program. As in C when we read memory past the end of an array, there is always something to read, and the disassembler interprets these meaningless bytes as instructions. They can be ignored.

### Changing the architecture

If we replace `aarch64` by `x64` and generate the program again, the same abstract instructions give a completely different code:

```
'00001000': movq $10, %rax
'00001007': movq $20, %rcx
'0000100E': retq
'0000100F': addb %al, (%rax)
…
```

![Disassembling the program generated for x64. %width=80&anchor=figSmicDisassembleX64](figures/smic-disassemble-x64.png)

Comparing *@figSmicDisassembleAarch64@* and *@figSmicDisassembleX64@*, we find most of the design dimensions of this chapter:

- **Encoding.** On aarch64 the addresses grow by 4: all the instructions occupy 4 bytes. On x64 the two `movq` occupy 7 bytes each (from `1000` to `1007`, then to `100E`), and `retq` only one. One ISA has fixed-size instructions, the other variable-size ones.
- **Registers.** The abstract `R0` and `R1` are mapped to `x0` and `x1` on aarch64, and to `rax` and `rcx` on x64.
- **Notation.** The x64 disassembly uses the AT&T notation: the destination is on the right, whereas the x86-64 listings of the previous section had it on the left.

### Running the program

A `SmiRunner` executes the program and gives access to the values of the registers (*@figSmicRunnerRegisters@*):

```language=pharo
runner := SmiRunner new.
runner run: program.
runner r0.   "10"
runner r1.   "20"
```

![Running the program and reading its registers. %width=80&anchor=figSmicRunnerRegisters](figures/smic-runner-registers.png)

If we change the constant 20 to 27, evaluating `runner r1` again is not enough. The variable `program` still contains the old machine code: we have to generate the program again, and run it again, before `r1` answers 27. Behind the runner there is a machine code simulator that keeps the state of the registers.

## To Go Deeper

What we described is the tip of the iceberg.

Some CPUs have special registers that are used with specific instructions: floating-point (FP) registers, SIMD registers, and others. Other types of machines have yet other models. The registers we saw in this chapter are called _general purpose_ (GP) registers, and, with rare exceptions, they are the only ones we use in this course. Special registers add a lot of complexity, and few new concepts. Moving data between general purpose registers and FP or SIMD registers, for example, requires specific instructions.

Remember also that not only comparisons modify the status register. Check additions, subtractions, and so on, as explained above.

## Takeaways

- In register-based machines, operands are explicit.
- Registers represent variables, with a fixed size and, on real machines, in a fixed number.
- Different machines present different designs: infinite or fixed, physical or symbolic registers.
- Three-address code has an explicit destination.
- Two-address code has an implicit destination.
- In both, the destination can be on the left or on the right: determine the convention before reading the code.
- Comparisons write a status register, implicit in some architectures and explicit in others.
