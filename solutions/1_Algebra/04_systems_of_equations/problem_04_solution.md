# Exercise 4. Infinitely Many Solutions

## 1. Problem Statement
Solve $x+y+z=2$, $2x+2y+2z=4$, $x-y+z=0$.

## 2. Theoretical Background and Concepts
A consistent system with a free variable has infinitely many solutions.

## 3. Detailed Step-by-Step Solution
$R_2\leftarrow R_2-2R_1$, $R_3\leftarrow R_3-R_1$:
$$\left[\begin{array}{ccc|c}1&1&1&2\\0&0&0&0\\0&-2&0&-2\end{array}\right]$$
So $y=1$ and $x+z=1$. Let $z=s$ (free variable):
$$(x,y,z)=(1-s,\;1,\;s),\quad s\in\mathbb{R}$$

## 4. Verification and Consistency Checks
For $s=2$ the point is $(-1,1,2)$: $-1+1+2=2$, $-2+2+4=4$, $-1-1+2=0$.
