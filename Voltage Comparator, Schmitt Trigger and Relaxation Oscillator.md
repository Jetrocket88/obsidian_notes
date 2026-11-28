[[Circuit Theory]]

# Flashcards
#flashcards/eee/circuit_theory 

What is $wt$ equal to in a circuit when doing frequency analysis?
?
$$
wt = 2\pi f t
$$
$f$ = frequency
$t$ = time 

What is the impedance equation of a capacitor?
?
$$
Z = -j\frac{1}{\omega C}
$$

What is the impedance of an inductor?
?
$$
Z = j\omega L
$$

What is this impedance formula in polar form?
$$
Z = j \omega L
$$
?
$$
Z = \omega L e^{j90}
$$

What is this impedance formula in polar form?
$$
Z = j\omega L
$$
?
$$
Z = \frac{1}{\omega C} e^{-j90}
$$


What does a schmitt trigger do and how does it work?
?
It's a an op-amp with one of the connections to ground, and the other connected to a AC source. When the AC source flips positive, the op-amp saturates positively, and same for vice versa. This means that we can easily translate a AC sinusoidal wave into a square wave. By wiring up the AC source to the inverting input, we can make an inverted trigger, which only flips positive when the AC source is negative.  

![[Pasted image 20261128202505.png | 500]]
## Output graph
![[Pasted image 20261128202618.png | 500:]]

What happens if we add two resistors like this to the a schmitt trigger? And what are the implications?
![[Pasted image 20261128202704.png]]
?
It changes the output to switch only when the AC source voltage exceeds $V_s / 2$
![[Pasted image 20261128202736.png]]
## Implications
This allows us to control when the trigger switches 

What happens to a schmitt trigger circuit when we remove the AC source and replace it with a capacitor instead?
![[Pasted image 20261128202958.png]]
?
This will become an oscillator circuit, which will switch whenever we cross the threshold voltage (In this case, $V_s / 2$)


What is the period of oscillation given by in this oscillator circuit?
![[Pasted image 20261128203426.png | 400]]
?
$$
T = \frac{1}{f_{osc}} = 2 \times R_2 C_1 \ln3
$$