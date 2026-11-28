[[Information Theory]]

Information is only information if it tells us something we didn't already know.
Difference between our knowledge at one time instant and the next.
bit -> specifying or learning the choice between two equally likely alternatives.
Bit is the fundamental unit of information
Signal -> is the actual entity that is transmitted from the sender to the receiver
Message -> is the knowledge transmitted
Information is a mathematical, descriptive characteristic of the message that can be defined
as the "average amount of surprise or unexpectedness" involved in receiving a long stream
of messages from a source with particular, known characteristics.
I.e. Something that is more surprising, contains more information
We can measure the information content of the event with relation to the probability
P -> 1, Message information content -> 0
P -> 0, Message information content -> $\infty$
I.e. If we had a coin with two heads and flipped it, the information content is 0 because we knew that the result would be heads no matter what

This suggests the relationship:
$$
f(\frac{1}{prob.}) \\[13pt]
kf(\frac{1}{prob.})
$$

In the case of Q equiprobable symbols to transmit and sends messages of length N
The number of possible length N messages M = $Q^N$, each with probability P = 1/M
As the number of possible messages, M, increases, there will be more uncertainty or unexpectedness at the receiver as to which message will arrive and thereby more information will be obtained
$$
I = kf(M) = kf(Q^N)
$$

Consider that R symbols are transmitted each second, therefore in T seconds the total number transmitted is RT(=N)

Information transmitted is
$$
I = kRT\log(Q) = kN\log(Q)
$$
The unit of information can be defined such that k = 1, but which base should be used in the logarithm?
If base 2, unit of information is in terms of binary units; base 10, unit is decit or hartley;
natural logs, unit is nat
The most usual measure of information is
$$
I = N\log_2Q  \\[13pt]
I = N\log_2(\frac{1}{p}) \\[13pt]
I = \log_2(\frac{1}{p}) \\[13pt]
$$

