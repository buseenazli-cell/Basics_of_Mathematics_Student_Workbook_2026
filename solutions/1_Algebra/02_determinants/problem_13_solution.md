# Exercise 13. Determinant by Elimination

## 1. Problem Statement
Compute the determinant of $A=\begin{pmatrix}1&2&3\\2&5&7\\1&0&2\end{pmatrix}$ using elimination.

## 2. Theoretical Background and Concepts
Adding a multiple of one row to another does not change the determinant. The determinant of a triangular matrix is the product of its diagonal entries.

## 3. Detailed Step-by-Step Solution
1. $R_2\leftarrow R_2-2R_1$ (determinant unchanged)
2. $R_3\leftarrow R_3-R_1$ (determinant unchanged)

$$\begin{pmatrix}1&2&3\\0&1&1\\0&-2&-1\end{pmatrix}$$

3. $R_3\leftarrow R_3+2R_2$ (determinant unchanged)

$$\begin{pmatrix}1&2&3\\0&1&1\\0&0&1\end{pmatrix}$$

$$\det A=1\cdot1\cdot1=1$$

## 4. Verification and Consistency Checks
Cofactor expansion: $\det A=1(10-0)-2(4-7)+3(0-5)=10+6-15=1$.
