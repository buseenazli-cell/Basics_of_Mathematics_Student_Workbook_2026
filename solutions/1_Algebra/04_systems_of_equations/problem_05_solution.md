# Exercise 5. Row Echelon Form and Number of Solutions

## 1. Problem Statement
Determine the solutions of
$$\left[\begin{array}{ccc|c}1&2&-1&3\\0&1&2&1\\0&0&0&0\end{array}\right]$$

## 2. Theoretical Background and Concepts
The number of free variables equals the number of unknowns minus the number of pivots, for a consistent system.

## 3. Detailed Step-by-Step Solution
There are 3 unknowns and 2 pivots, so there is 1 free variable and infinitely many solutions. Let $z=s$. Then $y=1-2s$ and $x=3-2y+z=1+5s$.
$$(x,y,z)=(1+5s,\;1-2s,\;s),\quad s\in\mathbb{R}$$

## 4. Verification and Consistency Checks
$(1+5s)+2(1-2s)-s=3$ and $(1-2s)+2s=1$.
