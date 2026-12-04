# Exercise 4. Plane Through Three Points

## 1. Problem Statement

Find the equation of the plane passing through:

\[
A=(1,0,0)
\]

\[
B=(0,1,0)
\]

\[
C=(0,0,1)
\]

Construct two vectors lying in the plane and use their cross product. Check the equation on all three points.

## 2. Theoretical Background and Concepts

Two vectors lying in a plane can be constructed by subtracting the coordinates of its points.

The cross product of two non-parallel vectors gives a normal vector:

\[
n=u\times v
\]

The plane equation is then:

\[
n\cdot(X-A)=0
\]

## 3. Detailed Step-by-Step Solution

**Step 1. Construct two vectors in the plane.**

Using points A, B and C:

\[
u=B-A=(-1,1,0)
\]

\[
v=C-A=(-1,0,1)
\]

**Step 2. Calculate the cross product.**

\[
n=u\times v
\]

\[
n=
\begin{vmatrix}
i&j&k\\
-1&1&0\\
-1&0&1
\end{vmatrix}
\]

Calculating each component:

\[
n=(1,1,1)
\]

Therefore:

\[
\boxed{n=(1,1,1)}
\]

**Step 3. Find the plane equation.**

Using point \(A=(1,0,0)\):

\[
1(x-1)+1(y-0)+1(z-0)=0
\]

Simplifying:

\[
x-1+y+z=0
\]

Therefore:

\[
\boxed{x+y+z=1}
\]

## 4. Verification and Consistency Checks

**Check point A:**

\[
1+0+0=1
\]

**Check point B:**

\[
0+1+0=1
\]

**Check point C:**

\[
0+0+1=1
\]

All three points satisfy the equation.

## Final Answer

Two direction vectors:

\[
u=(-1,1,0),\qquad v=(-1,0,1)
\]

Normal vector:

\[
n=(1,1,1)
\]

Plane equation:

\[
\boxed{x+y+z=1}
\]
