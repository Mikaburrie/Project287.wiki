Designing a processor is a daunting task. The logic of a processor is complex, so there are plenty of opportunities to make mistakes and shoot yourself in the foot. Luckily for me, this wasn't my first rodeo. I have previously built a 2 bit (very impressive) processor with redstone in Minecraft, so I already had a good understanding of what components I needed. I came up with five - a controller, an alu, registers, memory, and a program counter.

The first thing I did was try to make a diagram for the processor, but I didn't very far with that. It quickly became apparent that designing with a top down approach wasn't going to get me very far. I changed to a bottom up approach, focusing on building the modules independent of each other and connecting them later.

The first module I finished was the ALU. Implementing and testing this part was quite straight forward since the ALU is mostly combination logic.

After the ALU, I created the program registers. This was quick.

With the ALU and registers complete, there was enough in the design to implement LUI along with all arithmetic instructions that had immediates. This is where I would say I made the biggest design error. I implemented the state machine in an odd way, which had an unanticipated limitation later in the design.

At this point, only one instruction could be executed. The next goal was to be able to execute multiple instructions. For this, the program counter was needed. For the initial implementation, I created a counter that would add one of the controller's outputs to itself. I used this counter to feed hard-coded instructions from the program counter to the controller.

Now that the counter existed, it was time to implement jumping and branching. This went surprisingly quick.

The only missing piece at this point was memory. This was where I realized my previous design error. I hadn't considered how vastly different the LB, LBU, LH, LHU, LW and SB, SH, SW instructions were from eachother. I didn't see a reasonable way to implement all load/store instructions, so I decided to make a simplification, implementing LW/SW as the only load/store instructions. Also, the program counter was still hard-coded, so I connected the counter to memory for reading instructions. As far as I was aware, the design was basically done at this point.

This was the turning point in the project. Before this point, everything I did was on my own computer at my apartment, and all testing was done with test benches. Now it was time to put the design on physical hardware. I had to encapsulate the processor in another module to provide an interface between the board and processor. This added debouncing to the inputs, an adjustable clock speed, and radix selection for the output display. It was at this point that I mapped memory address 255 to the input/output.

Finally, it was time to put a program on the board. I ended up writing assembly code from scratch and translated that into instructions by hand. Not fun. Even less fun to debug.