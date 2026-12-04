# Exercise 6. Projection and Perpendicular Component

## 1. Problem Statement
Project $u=(4,2)$ onto $v=(1,1)$, compute $r=u-\mathrm{proj}_{v}u$, verify that $r\cdot v=0$ and explain the result geometrically.

## 2. Theoretical Background and Concepts
The projection of $u$ onto a nonzero vector $v$ is

$$\mathrm{proj}_{v}u=\frac{u\cdot v}{v\cdot v}\,v$$

## 3. Detailed Step-by-Step Solution
$$u\cdot v=4\cdot1+2\cdot1=6,\qquad v\cdot v=1^2+1^2=2$$

$$\mathrm{proj}_{v}u=\frac{6}{2}(1,1)=(3,3)$$

$$r=u-\mathrm{proj}_{v}u=(4,2)-(3,3)=(1,-1)$$

Geometrically, $u$ splits into a part $(3,3)$ parallel to $v$ and a part $(1,-1)$ perpendicular to $v$.

## 4. Verification and Consistency Checks
$$r\cdot v=1\cdot1+(-1)\cdot1=0$$

$$(3,3)+(1,-1)=(4,2)=u$$
