# Exercise 11. A Parameter in a System of Three Equations

## 1. Problem Statement
Analyze $x+y+z=1$, $x+ty+z=2$, $x+y+tz=3$ depending on $t$.

## 2. Theoretical Background and Concepts
Division by an expression containing a parameter is allowed only if it is nonzero.

## 3. Detailed Step-by-Step Solution
$R_2\leftarrow R_2-R_1$, $R_3\leftarrow R_3-R_1$:
$$(t-1)y=1,\qquad (t-1)z=2$$
**$t\neq1$:** one solution,
$$y=\frac1{t-1},\quad z=\frac2{t-1},\quad x=\frac{t-4}{t-1}$$
**$t=1$:** the equations become $0=1$ and $0=2$, so there is no solution.

Infinitely many solutions never occur.

## 4. Verification and Consistency Checks
$x+y+z=\frac{t-4+1+2}{t-1}=1$. The other equations give $\frac{t-4+t+2}{t-1}=2$ and $\frac{t-4+1+2t}{t-1}=3$.
