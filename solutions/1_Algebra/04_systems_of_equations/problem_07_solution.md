# Exercise 7. Choosing a Method Deliberately

## 1. Problem Statement
Choose a suitable method for three situations and solve case 1.

## 2. Theoretical Background and Concepts
The best method depends on the matrix structure and the number of right-hand sides.

## 3. Detailed Step-by-Step Solution
**Case 1: back substitution.** The matrix is already triangular. From $4y=8$ we get $y=2$. From $2x-2=3$ we get $x=\frac52$.

**Case 2: use the known inverse.** Compute $x_i=A^{-1}b_i$ for $i=1,2,3$. The same $A^{-1}$ is reused and no new elimination is needed.

**Case 3: Gaussian elimination.** Reduce $[A\mid b]$ and use back substitution. Computing $A^{-1}$ is unnecessary because only one solution vector is needed.

## 4. Verification and Consistency Checks
Case 1: $2\cdot\frac52-2=3$ and $4\cdot2=8$.
