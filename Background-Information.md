So what exactly is a computer? In simple terms, a computer is a machine that executes instructions. In this context, instructions are binary strings that specify an operation, its inputs, and where its outputs will go. The instructions that a computer can perform are referred to as its 'instruction set'.

For computers to be useful, they need to have programs written for them. Unfortunately, programming is a very complex and time consuming process. If two computers have different instruction sets, a program that runs on one computer won't run on the other. As a result, two different programs would have to be written to solve the same problem, and that is just unnecessary work. To deal with this, ISA (instruction set architecture) specifications exist, which define an instruction set and how it should function.

For this project, I implemented a subset of the [RV32I base integer instruction set](https://www.cse.cuhk.edu.hk/~byu/CENG3420/2022Spring/doc/RV32-reference-2.pdf), which is part of the [RISC-V ISA](https://riscv.org/technical/specifications/). A table of the RV32I instructions is shown below.

![Instruction table](https://book.rvemu.app/img/2-1-1.png)