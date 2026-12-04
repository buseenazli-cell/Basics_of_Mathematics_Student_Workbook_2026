# Exercise 8. Two Systems with the Same Coefficient Matrix

## 1. Problem Statement
Solve $2x+y=b_1$, $x-y=b_2$ for $b=(5,1)$ and $b=(1,4)$.

## 2. Theoretical Background and Concepts
Row operations are chosen from the coefficient matrix, not from the right-hand side.

## 3. Detailed Step-by-Step Solution
Both systems at once:
$$\left[\begin{array}{cc|cc}2&1&5&1\\1&-1&1&4\end{array}\right]$$
$R_2\leftarrow R_2-\frac12R_1$:
$$\left[\begin{array}{cc|cc}2&1&5&1\\0&-\frac32&-\frac32&\frac72\end{array}\right]$$
- System 1: $y=1$, $x=2$.
- System 2: $y=-\frac73$, $x=\frac53$.

The row operation and the changes to the coefficient matrix are the same. Only the right-hand side values differ.

## 4. Verification and Consistency Checks
System 1: $4+1=5$, $2-1=1$. System 2: $\frac{10}3-\frac73=1$, $\frac53+\frac73=4$.
