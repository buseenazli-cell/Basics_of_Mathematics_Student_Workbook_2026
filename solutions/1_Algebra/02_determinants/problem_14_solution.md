# Exercise 14. A System of Equations and the Determinant

## 1. Problem Statement
For $A=\begin{pmatrix}1&2\\k&4\end{pmatrix}$, find the $k$ for which $Ax=b$ has exactly one solution for every $b$. For the remaining value, give $b$ with infinitely many solutions and with no solution.

## 2. Theoretical Background and Concepts
$Ax=b$ has a unique solution for every $b$ if and only if $\det A\neq0$.

## 3. Detailed Step-by-Step Solution
$$\det A=4-2k$$
The solution is unique for every $b$ if and only if $k\neq2$.

For $k=2$, $R_2\leftarrow R_2-2R_1$ gives $0=b_2-2b_1$.

- $b=(1,2)^T$: infinitely many solutions, $x=(1-2s,\;s)^T$, $s\in\mathbb{R}$.
- $b=(1,3)^T$: the second row gives $0=1$, so there is no solution.

## 4. Verification and Consistency Checks
$(1-2s)+2s=1$ and $2(1-2s)+4s=2$ for every $s$.
