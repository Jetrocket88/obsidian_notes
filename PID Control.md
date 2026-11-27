[[Mechatronics]]

Diagram:
![[Pasted image 20261105151500.png]]
# Flashcards 
#flashcards/eee/mechatronics

If digital pins cannot output intermediate voltages, what do we do?
?
Use PWM (Pulse Width Modulation) to vary the amount of time the component proportionally runs for to achieve the same effect.
<!--SR:!2026-11-28,9,250-->

What is the duty cycle?
?
The percentage output from the PWM, expressed as a percentage
$$ = \frac{PW}{T} \times 100\% $$
<!--SR:!2026-12-15,18,250-->

Why does PWM work? Why can't we see thing flickering, or stopping and starting?
?
PWM works because the (eye, motor inertia) is too slow to follow the switching, so it becomes blurred and steady
<!--SR:!2026-11-29,10,270-->

What does $K_p$ do in PID control? What is the formula for the output?
?
Handles present error
$$ o = K_p \times e $$
<!--SR:!2026-11-28,9,250-->

Why can't $K_p$ handle the error correction all on it's own?
?
Because of it's exponential nature, it's likely to overshoot on large errors and undershoot on small
errors, causing oscillation and overshooting.
<!--SR:!2026-12-18,21,250-->

What does $K_i$ do in PID control? What is the formula for the output?
?
$K_i$ is a running total of error over time. This solves the problem faced by only having $K_p$ because if an error persists, the sum keeps growing, so the output keeps rising until the error is driven to zero.
$$
o  = K_i \times \int e \mathrm{d}t
$$
<!--SR:!2026-12-02,5,230-->

What does too much $K_i$ cause?
?
Oscillation
<!--SR:!2026-12-16,19,250-->

What does $K_d$ do in PID control? What is the formula for the output?
?
$K_d$ responds to how much the error is changing, not how big it is. This means that if the error is shrinking quickly, the derivative goes negative, smoothing out the output so we don't overshoot. This stops us flying past the set point.
<!--SR:!2026-12-17,20,250-->

What is one of the downsides of a large $K_d$?
?
This causes jitters and jumps as encoder reading and sensor noise can make the output twitch.
We usually have a pretty small value for $K_d$
<!--SR:!2026-12-15,18,250-->

What are the three variables that we use in a PID system?
?
$K_p$
$K_i$
$K_d$
<!--SR:!2026-12-16,19,250-->