[[Circuit Theory]]

Cut off frequency -> half power frequency
Found at $\frac{1}{\sqrt{2}}$  = 0.707 times pass-band level

Deisgn equation for ___ pass filter
$$
\omega_c = \frac{1}{RC} \\[13pt]
f_c = \frac{1}{2{\pi}RC} \\[13pt]
$$
Frequency response (imaginary part)
$$
\omega RC = 1
$$
hence 
$$
\theta = 45\degree
$$


Bandwidth = $f_{c2}$ - $f_{c1}$ , distance between the bandwidths 

In a band pass filter configuration, the low pass and high pass can affect each other
And the source resistance

To minimise interaction between low pass and high pass we can use a buffer amplifiers between each.

Remember that the half power is based off of what value the pass band is held at, not some absolute value of $\frac{1}{\sqrt{2}}$ 

Bode diagram -> use dB on the vertical axis. This makes the graph easier to represent.

Power ratio is measured in bels
$$
\log_{10}\frac{P_{out}}{P_{In}}
$$
Bels is the same as writing % next to a number.
Bels are too large -> use decibels. (dB)
$$
10\log_{10}\frac{P_{out}}{P_{In}}
$$
After further simplification
$$
20\log_{10}\frac{V{o}}{V{i}}
$$
Conversion method
$$
\frac{V_o}{V_I} = 10^\frac{(GdB)}{20}
$$


#flashcards/eee/circuit_theory 
What does the cutoff frequency mean in a frequency filter circuit?
?
Cut off frequency => half power frequency
Found at $\frac{1}{\sqrt{2}}$  = 0.707 times pass-band level

How might we minimise the interaction between a low pass and a high pass filter in a circuit?
?
Using buffer amplifiers between them

What is the key thing to remember about what the half power level is at?
?
Remember that the half power is based off of what value the pass band is held at, not some absolute value of $\frac{1}{\sqrt{2}}$ 
