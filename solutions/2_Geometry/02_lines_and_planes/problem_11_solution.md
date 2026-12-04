# Exercise 11. Plane Containing a Line and a Point

## 1. Problem Statement

Find the equation of the plane containing the line:

\[
(x,y,z)=(1,0,2)+t(1,1,-1)
\]

and the point:

\[
P=(0,2,1)
\]

Check that the entire line and the given point lie in the plane.

## 2. Theoretical Background and Concepts

To construct a plane containing a line and an additional point, we need two linearly independent direction vectors.

The first vector is the direction vector of the line.

The second vector connects a point on the line to the additional point.

Their cross product gives the normal vector:

\[
n=u\times v
\]

The plane equation is:

\[
n\cdot(X-A)=0
\]

## 3. Detailed Step-by-Step Solution

**Step 1. Identify a point and a direction vector on the line.**

\[
A=(1,0,2)
\]

\[
u=(1,1,-1)
\]

**Step 2. Construct a second direction vector.**

Using the additional point \(P=(0,2,1)\):

\[
v=P-A
\]

\[
v=(0-1,2-0,1-2)
\]

\[
\boxed{v=(-1,2,-1)}
\]

**Step 3. Calculate the cross product.**

\[
n=u\times v
\]

\[
n=
\begin{vmatrix}
i&j&k\\
1&1&-1\\
-1&2&-1
\end{vmatrix}
\]

Calculating:

\[
n=(1,2,3)
\]

Therefore:

\[
\boxed{n=(1,2,3)}
\]

**Step 4. Construct the plane equation.**

Using point \(A=(1,0,2)\):

\[
1(x-1)+2(y-0)+3(z-2)=0
\]

Expand:

\[
x-1+2y+3z-6=0
\]

Therefore:

\[
\boxed{x+2y+3z=7}
\]

## 4. Verification and Consistency Checks

**Check the additional point:**

\[
0+2(2)+3(1)=7
\]

\[
7=7
\]

**Check the entire line:**

Substitute:

\[
x=1+t,\quad y=t,\quad z=2-t
\]

into the plane equation:

\[
(1+t)+2t+3(2-t)=7
\]

Simplify:

\[
1+t+2t+6-3t=7
\]

\[
7=7
\]

This identity holds for every real value of \(t\).

Therefore, the entire line lies in the plane.

## Final Answer

Normal vector:

\[
\boxed{n=(1,2,3)}
\]

Plane equation:

\[
\boxed{x+2y+3z=7}
\]

Both the given point and the entire line belong to the plane.
