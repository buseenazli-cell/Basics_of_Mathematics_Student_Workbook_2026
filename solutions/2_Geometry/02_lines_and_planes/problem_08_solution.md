# Exercise 8. Intersection Point of a Line and a Plane

## 1. Problem Statement

Find the intersection point of the line:

\[
(x,y,z)=(1,0,2)+t(1,2,-1)
\]

with the plane:

\[
x+y+z=4
\]

Check the result by substituting it into both descriptions.

## 2. Theoretical Background and Concepts

To find the intersection of a line and a plane, substitute the parametric coordinates of the line into the plane equation.

Solving the resulting equation gives the parameter value corresponding to the intersection point.

## 3. Detailed Step-by-Step Solution

**Step 1. Write the coordinate equations.**

From the line:

\[
\begin{cases}
x=1+t\\
y=2t\\
z=2-t
\end{cases}
\]

**Step 2. Substitute into the plane equation.**

\[
x+y+z=4
\]

\[
(1+t)+2t+(2-t)=4
\]

Simplify:

\[
3+2t=4
\]

\[
2t=1
\]

\[
\boxed{t=\frac12}
\]

**Step 3. Calculate the intersection point.**

\[
x=1+\frac12=\frac32
\]

\[
y=2\cdot\frac12=1
\]

\[
z=2-\frac12=\frac32
\]

Therefore:

\[
\boxed{P=\left(\frac32,1,\frac32\right)}
\]

## 4. Verification and Consistency Checks

**Check the line:**

Using \(t=\frac12\):

\[
(1,0,2)+\frac12(1,2,-1)
\]

\[
=\left(\frac32,1,\frac32\right)
\]

**Check the plane:**

\[
\frac32+1+\frac32=4
\]

\[
4=4
\]

The point satisfies both equations.

## Final Answer

The intersection point is:

\[
\boxed{P=\left(\frac32,1,\frac32\right)}
\]

The line intersects the plane at exactly one point.
