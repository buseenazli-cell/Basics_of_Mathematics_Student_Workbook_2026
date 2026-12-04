# Exercise 15. Comparing Directions Using the Cosine of the Angle

## 1. Problem Statement
Compare the angles between the pairs of $a=(1,2,1)$, $b=(2,4,2)$, $c=(2,0,3)$.

## 2. Theoretical Background and Concepts
$\cos\theta=\dfrac{u\cdot v}{\|u\|\|v\|}$. On $[0^\circ,180^\circ]$, a larger cosine means a smaller angle.

## 3. Detailed Step-by-Step Solution
$\|a\|=\sqrt6$, $\|b\|=2\sqrt6$, $\|c\|=\sqrt{13}$.

- $(a,b)$: $\dfrac{12}{\sqrt6\cdot2\sqrt6}=1$, angle $0^\circ$
- $(a,c)$: $\dfrac{5}{\sqrt{78}}\approx0.566$, angle $\approx55.5^\circ$
- $(b,c)$: $\dfrac{10}{2\sqrt{78}}=\dfrac5{\sqrt{78}}$, angle $\approx55.5^\circ$

Increasing angle: $(a,b)<(a,c)=(b,c)$.

For $a,b$ the value is 1 because $b=2a$: same direction and orientation. Length cancels in the formula.

## 4. Verification and Consistency Checks
Since $b$ is a positive multiple of $a$, both must make the same angle with $c$, which they do.
