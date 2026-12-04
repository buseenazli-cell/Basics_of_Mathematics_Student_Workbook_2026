# Exercise 8. Sphere

## 1. Problem Statement

Reduce the equation:

\[
x^2+y^2+z^2-4x+2y-6z-2=0
\]

to canonical form. Find the center and radius. Give two points on the sphere and verify them.

## 2. Theoretical Background and Concepts

The canonical equation of a sphere is:

\[
(x-a)^2+(y-b)^2+(z-c)^2=r^2
\]

where:

- \((a,b,c)\) is the center.
- \(r\) is the radius.

Completing the square in all three variables transforms the general equation into canonical form.

## 3. Detailed Step-by-Step Solution

**Step 1. Group the variables.**

\[
(x^2-4x)+(y^2+2y)+(z^2-6z)=2
\]

**Step 2. Complete the square.**

For x:

\[
x^2-4x=(x-2)^2-4
\]

For y:

\[
y^2+2y=(y+1)^2-1
\]

For z:

\[
z^2-6z=(z-3)^2-9
\]

**Step 3. Substitute and simplify.**

\[
(x-2)^2-4+(y+1)^2-1+(z-3)^2-9=2
\]

\[
(x-2)^2+(y+1)^2+(z-3)^2=16
\]

Therefore:

\[
\boxed{(x-2)^2+(y+1)^2+(z-3)^2=16}
\]

The center is:

\[
\boxed{C=(2,-1,3)}
\]

The radius is:

\[
\boxed{r=4}
\]

## 4. Verification and Consistency Checks

Choose two points on the sphere.

**First point:**

\[
P_1=(6,-1,3)
\]

Substitute into the canonical equation:

\[
(6-2)^2+(-1+1)^2+(3-3)^2=16
\]

\[
16=16
\]

Check the original equation:

\[
36+1+9-24-2-18-2=0
\]

\[
0=0
\]

**Second point:**

\[
P_2=(2,3,3)
\]

Canonical equation:

\[
(2-2)^2+(3+1)^2+(3-3)^2=16
\]

\[
16=16
\]

Original equation:

\[
4+9+9-8+6-18-2=0
\]

\[
0=0
\]

Both points satisfy both equations.

## Final Answer

Canonical form:

\[
\boxed{(x-2)^2+(y+1)^2+(z-3)^2=16}
\]

- Center: \(\boxed{(2,-1,3)}\)
- Radius: \(\boxed{4}\)
- First point: \((6,-1,3)\)
- Second point: \((2,3,3)\)
