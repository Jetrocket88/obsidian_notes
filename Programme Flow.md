[[Microprocessors & Microcontrollers]]


The program counter
Register which stores the next instruction to be executed
Usually increases incrementally (one at a time)
Manipulating this allows us to control loops and repeated blocks in the program
Fetch execute cycle 
We overlap these instruction which halves the time it takes to do the instructions
This relies on the idea that the program counter is predictable.
Jmp, branch and goto change the program counter.
Jmp and goto are unconditional
branch is how we make loops n shi
Some instructions take more cycles, this could be because the program counter is being modified during the instruction.
This can cause the CPU to fetch a redundant instruction, so that needs to be cleared before continuing.
Absolute or relative addressing?
We have a large number of addresses in the program data so we can:
	Restrict range (limit distance of program data to jump)
	Reduce resolution (Word address in byte addresses memory)
	Load addresses with multiple instructions (MIPS)
	Use additional registers

Subroutines 
Using jumps but remembering where you've jumped from
CALL - branch and put the return address on the stack
RETURN - restore the return address from the stack

Interrupts interrupt the normal program flow with something that needs attention
Once an interrupt is triggered, the interrupt vector is added to PC which then starts running
the Interrupt Service Routine.
The ISR is basically just what we want to do when the interrupt happens
Then, we call return and jump back to the normal part of the program before the interrupt.
We also reset the interrupt flags which were set when the interrupt happened.

When this happens, we also need to save the current state of the registers so that they can be reinstated to what they were before the interrupt occurred.

Common exceptions
	Division by zero
	Memory access failure
		Wrong address
		Write to read only		



