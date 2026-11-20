[[Digital Electronics]]

## Flashcards
#flashcards/eee/digital_electronics 

What is the canonical form of a function?
?
The fully expanded form of a function
For example:
$$
f = B + A\bar{C}\\[13pt]
f = \bar{A}B\bar{C} + \bar{A}BC + A\bar{B}\bar{C} + AB\bar{C} + ABC
$$
<!--SR:!2026-11-23,11,230-->

What are the two properties about the canonical form?
?
The form is unique for each boolean function
All terms and expressions contain all variables
<!--SR:!2026-11-27,15,250-->

What are the two examples of the canonical form that we care about?
?
Sum of Products (SoP)
Product of Sums (PoS)
<<<<<<< HEAD
<!--SR:!2026-12-04,19,250-->
=======
<!--SR:!2026-12-10,21,250-->
>>>>>>> origin/master

What are the terms in the SoP expression referred to as?
?
Minterms
<<<<<<< HEAD
<!--SR:!2026-12-05,20,250-->
=======
<!--SR:!2026-12-09,20,250-->
>>>>>>> origin/master


What are the terms in the PoS expression referred to as?
?
Maxterms
<<<<<<< HEAD
<!--SR:!2026-12-08,23,250-->
=======
<!--SR:!2026-12-13,24,250-->
>>>>>>> origin/master

Each term in SoP represents {} in the truth table, and each term in PoS represents {} in the truth table?
?
1, 0
<<<<<<< HEAD
<!--SR:!2026-12-09,24,250-->
=======
<!--SR:!2026-12-11,22,250-->
>>>>>>> origin/master


How do we find the PoS from the truth table?
?
1. Find the all the terms where the function output was 0
2. Find the DeMorgan's inverse of these terms
3. Multiply those terms together
<<<<<<< HEAD
<!--SR:!2026-11-27,12,230-->
=======
<!--SR:!2026-12-04,15,250-->
>>>>>>> origin/master

How do we convert between SoP and PoS?
?
1. First convert to the short form equivalent
2. Replace the indexes with the indexes that are missing
3. (Optionally) Convert back to long form from shorthand
<<<<<<< HEAD
<!--SR:!2026-12-07,22,250--> 
=======
<!--SR:!2026-12-12,23,250--> 
>>>>>>> origin/master


What is one of the strange properties of K-maps that we must take into consideration while solving?
?
That we can wrap around the edges
<<<<<<< HEAD
<!--SR:!2026-12-06,21,250-->
=======
<!--SR:!2026-12-09,20,250-->
>>>>>>> origin/master

Up to how many variables are K-maps useful?
?
4
<<<<<<< HEAD
<!--SR:!2026-12-12,27,270-->
=======
<!--SR:!2026-12-16,27,270-->
>>>>>>> origin/master
