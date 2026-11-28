[[Digital Electronics]]

A multiplexer is an electronically controllable switch that allows us to selectively connect our input line to another from a set of possible lines.
The selector lines are used to select which input is fed to the output.
A MUX with 4 inputs requires 2 select lines.
This configuration allows us to form a SoP circuit for this device.

![[Pasted image 20261109172553.png]]

Mux's can be used to implement any function by just using the selector lines as the inputs
and the outputs as the outputs.
Although it is more costly in terms of gates.

The multiplexer can switch at an even rate and this is called time-division multiplexing.
![[Pasted image 20261109173104.png]]


In order to decode a MUX's output we need to use a DEMUX to separate the outputs again.
Demultiplexer is the opposite (scary dangerous evil) multiplexer.

DEMUX's have only one input that is then switched between multiple others.
The selector lines are also used to define the number (address) where the output is sent

Full diagram
![[Pasted image 20261109173530.png]]


Encoders look similar to MUXs, but are functionally different
Used to convert data from one format to another
Decoder is just a decoder brother, welcome to digial electonrics

The encoded form is typically a more "suitable" data representation. 

One-Hot
Priority
Rotary
	Absolute
	Incremental	


One-Hot convert between binary and one-hot-coded values
One-hot means that one of the inputs is always active at one time 
You can use this to turn 4 inputs into 2 output lines (for example) (address extractor)
Assumed you are not pressing multiple buttons at the same time

Priority takes multiple inputs and returns a value to indicate the value that is the most
important. In this case, D is the highest priority input.
![[Pasted image 20261109174504.png]]

Rotary is used to measure the position of a shaft
Often seen in volume controls or measuring position and speed of a rotating machine.
Absolute rotary encoder measures the absolute angle at any moment in time.
Incremental rotary encoder measures changes in shaft position with respect to time.

![[Pasted image 20261109174750.png]]

These are unreliable as at very small time scales, certain sensors could detect something before another and cause a jump in the output.
We can fix their temperamental with grey coding
![[Pasted image 20261109175053.png]]


Incremental Rotary Encoders

![[Pasted image 20261109175521.png]]

If the shaft turns faster than the sensors can detect then it can look like we are rotating backwads

 7 Segment Displays

 Take a number from 0-9 and turn it into the display 

