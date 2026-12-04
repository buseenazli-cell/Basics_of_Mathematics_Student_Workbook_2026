# Exercise 15. Combining Determinant Properties

## 1. Problem Statement
Let $A,B$ be invertible $2\times2$ matrices with $\det A=-2$, $\det B=3$. Compute $\det(B^{-1}A^TB)$.

## 2. Theoretical Background and Concepts
$\det(XY)=\det X\det Y$, $\det(B^{-1})=\frac1{\det B}$, $\det(A^T)=\det A$.

## 3. Detailed Step-by-Step Solution
1. Product rule: $\det(B^{-1}A^TB)=\det(B^{-1})\det(A^T)\det B$
2. Inverse rule: $\det(B^{-1})=\frac13$
3. Transpose rule: $\det(A^T)=-2$
4. Result: $\frac13\cdot(-2)\cdot3=-2$

The factors involving $B$ cancel because determinants are numbers, which commute, and $\frac1{\det B}\cdot\det B=1$.

## 4. Verification and Consistency Checks
Take $B=\mathrm{diag}(1,3)$ and $A=\mathrm{diag}(1,-2)$. These diagonal matrices commute, so $B^{-1}A^TB=A$, whose determinant is $-2$.
