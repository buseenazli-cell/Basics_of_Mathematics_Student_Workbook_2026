# Exercise 6. A System with a Parameter

## 1. Problem Statement
Analyze $x+y=2$, $ax+ay=4$ depending on $a$.

## 2. Theoretical Background and Concepts
The number of solutions is determined by the echelon form.

## 3. Detailed Step-by-Step Solution
$R_2\leftarrow R_2-aR_1$ gives $0=4-2a$.
- $a=2$: infinitely many solutions, $(2-s,\;s)$.
- $a\neq2$: no solution.

Exactly one solution never occurs: the coefficient rows $(1,1)$ and $(a,a)$ are always dependent, so there is at most one pivot for two unknowns.

## 4. Verification and Consistency Checks
$\det\begin{pmatrix}1&1\\a&a\end{pmatrix}=0$ for every $a$. For $a=0$ the second equation is $0=4$, which is indeed impossible.
