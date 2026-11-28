[[Digital Electronics]]

These are combinatorial.
Sequential logic circuits depend on the latest inputs and the values of the earlier inputs
(internal state).
This inherently means that they have internal memory. These are usually implemented using
latches and flip-flops
We often need to verify that the output is valid.
We need a clock to control when to check the output. A circuit using a clock is called
synchronous (only if every part of the circuit relies on the clock).
Circuit blocks can be controller independently of the clock, this makes them event driven (asynchronous)
Latches stay at a value for a long time using feedback.
If both inputs are the same on a latch then we need high-z logic (logic that can be driven to 1, 0 or float) for this circuit to work correctly.
High Z (high impedence)
So we can use a NAND gate for our latch which separates the feedback from the input. This makes it impossible to short.
We hold the NANDs at one input as 1 to achieve this behaviour
We can use a set-reset to control the internal state of the latch.
S means set. Temporarily pulling S low sets Q = 1
R means reset. Temporarily pulling R low sets Q = 0
When both S and R are low, we are simultaneously trying to set and reset the latch.
This is an invalid state so we have a problem.
Default state for S and R is 1, 1 which will hold whatever the output is. 
Latches are asynchronous and sequential.

SR Flip flops are the synchronous versions of latches
This means that we only set or reset the signal when the clock allows
We achieve this via two not gates with E going between S and R
![[Pasted image 20261109182740.png]]
This makes it and active high compared to before
Instead of setting it by setting S low, we set it when S is high. Which makes more intuitive sense

Data flip flops solve the problem of S and R being the same and short circuiting. ![[Pasted image 20261109183046.png]]

This means that if D is low, we RESET and if D is high, we SET
It would be great to remove the invalid input $Q = \bar{Q}$
JK flip flops route the output back into the inputs to remove the invalid feedback.

![[Pasted image 20261109183318.png]]
	![[Pasted image 20261109183556.png]]
	
JK flip-flops are universal so they can become any other kind of flip-flop.
JK flip-flops the toggle condition causes uncontrolled toggling while CLK = 1
So we delay the feedback until after the clock has gone low. The way we do this is a Main-secondary JK flip-flop. Only one of the flip flops can be on at any time.
![[Pasted image 20261109184239.png]]

## Flashcards

#flashcards/eee/digital_electronics

What are sequential logic circuits usually implemented with?
?
Latches and flip-flops
<!--SR:!2026-11-27,5,230-->

What is a synchronous circuit?
?
A circuit that uses a clock, but only if every part of the circuit relies on the clock
<!--SR:!2026-11-30,8,250-->

What is an asynchronous (event-driven) circuit?
?
A circuit whose blocks are controlled independently of the clock
<!--SR:!2026-11-29,7,250-->

How does a latch hold a value for a long time?
?
Using feedback
<!--SR:!2026-11-29,7,250-->

What does the set-reset control?
?
The internal state of the latch
<!--SR:!2026-12-01,9,250-->

What does S mean, and what does temporarily pulling S low do?
?
S means set; pulling S low sets Q = 1
<!--SR:!2026-11-29,7,250-->

What does R mean, and what does temporarily pulling R low do?
?
R means reset; pulling R low sets Q = 0
<!--SR:!2026-12-01,9,250-->

What happens when both S and R are low?
?
The latch is simultaneously trying to set and reset, which is an invalid state
<!--SR:!2026-12-01,9,250-->

What is the default state of S and R, and what does it do?
?
1, 1 — it holds whatever the output currently is
<!--SR:!2026-11-30,8,250-->

Are latches synchronous or asynchronous?
?
Asynchronous and sequential
<!--SR:!2026-12-01,9,250-->

What is an SR flip-flop?
?
The synchronous version of a latch
![[Pasted image 20261109182740.png]]
<!--SR:!2026-11-27,5,230-->

What does synchronous mean for an SR flip-flop?
?
The signal is only set or reset when the clock allows
<!--SR:!2026-11-30,8,250-->

Is the synchronous SR flip-flop active high or active low?
?
Active high — S is set when high, instead of when low
<!--SR:!2026-11-23,1,190-->

What problem does a data (D) flip-flop solve?
?
S and R being the same and short circuiting
![[Pasted image 20261109183046.png]]
<!--SR:!2026-11-23,1,190-->

How does a D flip-flop behave?
?
If D is low it RESETs; if D is high it SETs
<!--SR:!2026-11-27,5,230-->

What problem do JK flip-flops solve?
?
The invalid input $Q = \bar{Q}$
<!--SR:!2026-11-24,2,170-->

How do JK flip-flops remove the invalid feedback?
?
By routing the output back into the inputs
![[Pasted image 20261109183318.png]]
<!--SR:!2026-11-27,5,230-->

Why are JK flip-flops called universal?
?
They can become any other kind of flip-flop
<!--SR:!2026-11-29,7,250-->

What problem does the JK toggle condition cause?
?
Uncontrolled toggling while CLK = 1
<!--SR:!2026-11-27,5,230-->

How is the uncontrolled toggling in JK flip-flops solved?
?
Delay the feedback until after the clock has gone low, using a master-slave JK flip-flop
<!--SR:!2026-11-24,2,230-->

In a master-slave JK flip-flop, how many flip-flops can be on at any time?
?
Only one
<!--SR:!2026-11-30,8,250-->