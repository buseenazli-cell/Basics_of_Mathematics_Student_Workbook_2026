# Exercise 1. From a System to a Matrix

## 1. Problem Statement
Write the system $2x-y+z=4$, $x+3y-2z=1$, $3x+y+z=7$ in the form $Ax=b$.

## 2. Theoretical Background and Concepts
In $Ax=b$, $A$ contains the coefficients, $x$ the unknowns and $b$ the right-hand sides.

## 3. Detailed Step-by-Step Solution
$$A=\begin{pmatrix}2&-1&1\\1&3&-2\\3&1&1\end{pmatrix},\quad x=\begin{pmatrix}x\\y\\z\end{pmatrix},\quad b=\begin{pmatrix}4\\1\\7\end{pmatrix}$$
Row $i$ of $A$ contains the coefficients of equation $i$. Its product with the unknown vector equals $b_i$.

## 4. Verification and Consistency Checks
$$Ax=\begin{pmatrix}2x-y+z\\x+3y-2z\\3x+y+z\end{pmatrix}$$
This reproduces the three left-hand sides.
