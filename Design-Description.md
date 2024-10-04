The diagram below shows how the processor works. It is based on Von Neumann architecture which uses a single shared bus to send data between the different modules. Instructions are fetched and executed one at a time in sequence. Clock and reset signals are not shown in the diagram. Each module has its own function:
- ALU - Calculates the result of a binary math operation selected by func
- REGISTERS - Stores 32 32-bit values for use in instructions (cannot write to address zero; not shown to simplify diagram)
- MEMORY - Stores the program and data in 256 32-bit words. Address 255 is mapped to IO, so loading/storing to address 255 will get input/set the display (not shown to simplify diagram)
- PROGRAM COUNTER - Stores and increments the current instruction address
- CONTROLLER - The brain of the processor. This is a finite state machine that coordinates the modules to execute an instruction

Processor Diagram:
![Processor diagram](https://github.com/Mikaburrie/Project287/blob/main/report_images/processor_diagram.png)

Controller FSM Diagram:
![Controller FSM](https://github.com/Mikaburrie/Project287/blob/main/report_images/controller.png)

The controller doesn't implement every instruction defined in RV32I. This is due to a poor design decision made early in the project. The table below outlines which instructions aren't supported. For the last three instructions, I choose to omit them since they mostly deal with system functionality that isn't present in a design as simple as mine.

![Instruction table of implemented instructions](https://github.com/Mikaburrie/Project287/blob/main/report_images/instructions_impl.png)

The machine is programmed through a memory initialization file located at [./modules/memory/meminit.mif](https://github.com/Mikaburrie/Project287/blob/main/modules/memory/meminit.mif). The program has a selector that allows the user to execute a couple of different numerical algorithms. A demonstration of the program can be found on the Results & Demo page.