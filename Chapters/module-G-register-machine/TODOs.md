- We need to explain how comparisons work in register based machines => It's VERY IMPORTANT. Otherwise they cannot do control flow exercises on machine code

There is the `condition code register`, a register that captures lots of info as flags, in particular about conditions.
In most machines, conditional jumps will implicitly check the status of those flags to jump.

Other machines chose to make it an explicit operand of the jump. E.g., RISC-V

compare.EQ R1 0 => sets the zero flag in the cc register if equal, otherwise unsets it
jumpZero label => jumps if the zero flag is set

Be careful, some instructions may override those flags, so you should avoid conflicts.

compare.EQ R1 0 => sets the zero flag in the cc register if equal, otherwise unsets it
Add R1 R2 => if overflow, this changes the cc register flags too. This is ok, the overflow and the zero flag do not conflict
jumpZero label => jumps if the zero flag is set

compare.EQ R1 0 => sets the zero flag in the cc register if equal, otherwise unsets it
Sub R1 R2 => sets the zero flag if the result is zero!
jumpZero label => jumps if the zero flag is set. OUPS! The sub can change the semantics!

- It would be nice to have some examples about 
 - how floating point and general purpose registers do not talk to each other
