# Exercise 12. A Parameter Revealed by a Row Operation

## 1. Problem Statement
Find the values of $t$ for which $A(t)=\begin{pmatrix}1&2&3\\2&4&t\\0&1&1\end{pmatrix}$ is not invertible, first using $R_2\leftarrow R_2-2R_1$.

## 2. Theoretical Background and Concepts
A matrix is not invertible if and only if its determinant is zero. Adding a multiple of one row to another does not change the determinant.

## 3. Detailed Step-by-Step Solution
$R_2\leftarrow R_2-2R_1$:
$$\begin{pmatrix}1&2&3\\0&0&t-6\\0&1&1\end{pmatrix}$$
Expanding along the first column:
$$\det A(t)=\det\begin{pmatrix}0&t-6\\1&1\end{pmatrix}=6-t$$
So $A(t)$ is not invertible if and only if $t=6$.

For $t=6$, $R_2=(2,4,6)=2R_1$: the rows are linearly dependent.

## 4. Verification and Consistency Checks
Expanding the original matrix along the first row:
$$\det A(t)=1(4-t)-2(2-0)+3(2-0)=6-t$$
