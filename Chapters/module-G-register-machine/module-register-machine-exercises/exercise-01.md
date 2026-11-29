##

### Questions 1
- How is the value 42 introduced?

    ```mov     eax, 42```
- Which register contains the return value?

    ```eax```
- Is there an instruction that explicitly moves 42 into a register?

    ```
    mov     eax, 42
    ```
- How many instructions are required?

    ```1```
- Are the three architectures using the same instruction format?

    ```
    no
    ```

|                        | x86-64 | ARM64 | RISC-V |
| ---------------------- | ------ | ----- | ------ |
| Instruction(s)         |    mov     eax, 42    |   mov     w0, 42    |        |
| Return-value register  |    eax    |       |        |
| Number of instructions |     1   |   1    |        | infinite