[[Circuit Theory]]

#flashcards/eee/circuit_theory 
What is the equation for the half power frequency?
?
$$
f_c = \frac{1}{2 \pi R C}
$$


What is the advantage of using a bode diagram compared to a regular frequency response diagram?
?
It allows us to visualize the frequency response and the half power frequency cutoff as two straight lines on the graph.

What is the different between a normal frequency response circuit diagram and a bode diagram?
?
The bode diagram uses a logarithmic y axis scale (dB), to make visualization of cut off frequency easier


What is the bandwidth in a band pass filter circuit?
?
The bandwidth is the frequency difference between the cut off frequency going higher and the cutoff frequency going lower
![[Pasted image 20261128205211.png]]


What can we do to get a steeper roll off in our frequency response circuits?
?
Add in another circuit element with the same cut off frequency connected via a buffer amplifier
![[Pasted image 20261128205724.png | 500]]

What is frequency response roll-off measured in?
?
dB per decade
For example: -20dB per decade of frequency change

Why does cascading another circuit element in a frequency response circuit sum the roll off?
?
Because, for example, if we had a linear gain, we would do 
$$
V_o = V_{in} \times A_{gain1} \times A_{gain2}
$$
But, it is important to note that in bode diagrams, we are logarithmic, which means the multiplication becomes an addition instead.
Logarithmic version:
$$
V_o = V_{in} \times (A_{gain1} + A_{gain2})
$$
Note: this is the same case for the phase change response, we sum the phase changes

Compared to cascading circuits, what kind of circuit can we use to get an even steeper roll off?
?
Resonant circuits (second order circuits)

What kind of order is a resonator circuit?
?
Second order circuit
Equations given by second order differentials

What are resonant circuits characterised by?
?
Characterised by an oscillatory change when you suddenly change the operating conditions
For example, connect a different source, or change voltage suddenly.
![[Pasted image 20261128211100.png | 500]]


What happens if you increase the value of resistance in a resonator circuit compared to the other energy storage components?
?
The resonating will be "dampened" by the resistor. High enough values of resistance can completely eliminate any resonating. This is called being critically damp

What is the resonant frequency of a resonator circuit?
?
The specific frequency where the inductor impedance and capacitor impedance perfectly cancel each other out, leaving a gain of 1. 
![[Pasted image 20261128211710.png]]


What is one of the main uses of a resonator circuit?
?
Being able to filter out a very specific narrow band of frequencies 

How do we change the frequency that the resonant circuit will block / pass?
?
By changing the value of the capacitor
Larger capacitor -> moves it to the left
Smaller capacitor -> moves it to the right
![[Pasted image 20261128212536.png | 400]]

What is the inverse of the impedance?
?
The admittance: $Y$
