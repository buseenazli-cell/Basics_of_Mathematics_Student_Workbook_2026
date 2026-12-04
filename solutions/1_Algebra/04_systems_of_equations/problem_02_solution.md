# Exercise 2. Gaussian Elimination — One Solution

## 1. Problem Statement
Solve $x+y+z=6$, $2x-y+z=3$, $x+2y-z=2$.

## 2. Theoretical Background and Concepts
Row operations preserve the solution set. Echelon form is solved by back substitution.

## 3. Detailed Step-by-Step Solution
$$\left[\begin{array}{ccc|c}1&1&1&6\\2&-1&1&3\\1&2&-1&2\end{array}\right]$$
$R_2\leftarrow R_2-2R_1$, $R_3\leftarrow R_3-R_1$:
$$\left[\begin{array}{ccc|c}1&1&1&6\\0&-3&-1&-9\\0&1&-2&-4\end{array}\right]$$
$R_3\leftarrow R_3+\frac13R_2$: $-\frac73z=-7$, so $z=3$. Then $-3y-3=-9$ gives $y=2$, and $x=6-2-3=1$.

$$(x,y,z)=(1,2,3)$$

## 4. Verification and Consistency Checks
$1+2+3=6$, $2-2+3=3$, $1+4-3=2$.
