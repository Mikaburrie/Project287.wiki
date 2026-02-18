Designing a processor from the ground up is a daunting task. Luckily for me, this wasn't my first time doing this. I had previously built a 2 bit (very impressive) processor with redstone in Minecraft, so I already had an understanding of the modules I needed. I came up with five - a controller, an alu, registers, memory, and a program counter.

The first thing I did was try to make a diagram for the processor, but I didn't very far with that. It quickly became apparent that designing with a top down approach wasn't going to get me very far. I changed to a bottom up approach, focusing on building the modules independent of each other and connecting them later.

The first module I finished was the ALU. Implementing and testing this part was quite straight forward since it is basically a multiplexer.

After the ALU, I created the program registers. This was done using a tool provided by Quartus.

With the ALU and registers complete, there was enough functionality in the design to implement the LUI instruction along with all arithmetic instructions that had immediates. This is where I made the biggest design error. I implemented the state machine in a nonstandard way which created an unanticipated limitation that I discovered later in the design process.

At this point, only one instruction could be executed in a program. The next goal was to be able to execute multiple instructions. For this, the program counter was needed. For the initial implementation, I created a counter that would add one of the controller's outputs to itself. I used this counter to select hard-coded instructions and send them from the program counter to the controller.

With the counter finished, I next implemented jumping and branching. This was surprisingly easy.

The only missing piece at this point was memory. This is where I realized the aforementioned design error. I hadn't considered how vastly different the LB, LBU, LH, LHU, LW and SB, SH, SW instructions were from eachother. I didn't see a reasonable way to implement all load/store instructions, so I decided to make a simplification, implementing LW/SW as the only load/store instructions. Also, the program counter was still hard-coded, so I connected the counter to memory for reading instructions. As far as I was aware, the design was basically done at this point.

This was the turning point in the project. Before this point, everything I did was on my own computer at my apartment, and all testing was done with simulated test benches. Now it was time to put the design on physical hardware. I had to encapsulate the processor in another module to provide an interface between the board and processor. This module added debouncing to the inputs, an adjustable clock speed, and radix selection for the output display. It was at this point that I mapped memory address 255 to the input/output.

Finally, it was time to put a program on the board. I ended up writing assembly code from scratch and translated that into instructions by hand. Not fun. Even less fun to debug.