# Exercise 13. Does Every Equation Add New Information?

## 1. Problem Statement
Solve $x_1+x_2=10$, $x_2+x_3=8$, $x_1-x_3=2$ and check for redundancy.

## 2. Theoretical Background and Concepts
An equation that is a linear combination of the others adds no new information.

## 3. Detailed Step-by-Step Solution
Subtracting equation 2 from equation 1:
$$x_1-x_3=2$$
This is equation 3, so it is redundant. With $x_3=s$:
$$(x_1,x_2,x_3)=(2+s,\;8-s,\;s),\quad s\in\mathbb{R}$$
Any one of the three equations follows from the other two, so two are enough, but not all three can be removed or reduced to one.

## 4. Verification and Consistency Checks
$(2+s)+(8-s)=10$, $(8-s)+s=8$, $(2+s)-s=2$.
