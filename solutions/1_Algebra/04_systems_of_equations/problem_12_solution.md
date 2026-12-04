# Exercise 12. Homogeneous System

## 1. Problem Statement
Solve $x+2y-z=0$, $2x+4y-2z=0$, $x-y+2z=0$.

## 2. Theoretical Background and Concepts
A homogeneous system $Ax=0$ is always consistent because $A0=0$.

## 3. Detailed Step-by-Step Solution
$R_2\leftarrow R_2-2R_1$ gives a zero row. $R_3\leftarrow R_3-R_1$ gives $-3y+3z=0$, so $y=z$. Then $x=-z$. With $z=s$:
$$(x,y,z)=s(-1,1,1),\quad s\in\mathbb{R}$$
$(0,0,0)$ is a solution because every left-hand side becomes $0$.

## 4. Verification and Consistency Checks
$-s+2s-s=0$, $-2s+4s-2s=0$, $-s-s+2s=0$.
