Processor Diagram:
![Processor diagram](https://github.com/Mikaburrie/Project287/blob/main/report_images/processor_diagram.png)
The above diagram shows how the processor works. It is based on Von Neumann architecture, which uses a shared bus to send data between the different modules. Instructions are fetched and executed one at a time in sequence. Clock and reset signals are not shown in the diagram. The modules each have their own function:
- ALU - Outputs binary math operation based on func
- REGISTERS - Stores 32 32-bit values for use in instructions (designed to prevent writing to address zero, but is not shown to simplify diagram)
- MEMORY - Stores program and program data in 256 32-bit words. Address 255 is mapped to external input/output, so loading/storing to address 255 will get input/set output (memory mapped I/O, is not shown to simplify diagram)
- PROGRAM COUNTER - Keeps track of current instruction address
- CONTROLLER - The brain of the processor. This is a finite state machine that sets the output signals according to the instruction being executed

Controller FSM Diagram:
![Controller FSM](https://github.com/Mikaburrie/Project287/blob/main/report_images/controller.png)
The controller doesn't implement every instruction defined in RV32I. The main cause of this is described on the Design Process page. The table below outlines which instructions are/aren't supported. For the last three instructions, I choose to omit them since they mostly deal with system functionality that isn't present in a design as simple as mine.

![Instruction table of implemented instructions](https://github.com/Mikaburrie/Project287/blob/main/report_images/instructions_impl.png)

The machine is programmed through a memory initialization file located at [./modules/memory/meminit.mif](https://github.com/Mikaburrie/Project287/blob/main/modules/memory/meminit.mif). The program that is loaded has a selector that allows the user to run a couple of different numerical algorithms. A demonstration of the program can be found on the Results & Demo page.