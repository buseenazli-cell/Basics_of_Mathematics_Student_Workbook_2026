# Exercise 7. A Line Relative to a Plane

## 1. Problem Statement

Given:

\[
L:(x,y,z)=(1,1,0)+t(1,-1,0)
\]

and:

\[
\Pi:x+y+z=2
\]

Determine whether the line intersects the plane at one point, is parallel to it, or lies entirely in it.

## 2. Theoretical Background and Concepts

A line has a point \(p\) and a direction vector \(v\).

A plane has a normal vector \(n\).

The dot product:

\[
v\cdot n
\]

determines whether the line's direction is parallel to the plane.

- If \(v\cdot n\neq 0\), the line intersects the plane at one point.
- If \(v\cdot n=0\), the line is parallel to the plane or lies in it.

To distinguish the last two cases, check whether the line's initial point belongs to the plane.

## 3. Detailed Step-by-Step Solution

**Step 1. Identify the direction vector and normal vector.**

From the line:

\[
v=(1,-1,0)
\]

From the plane:

\[
n=(1,1,1)
\]

**Step 2. Calculate the dot product.**

\[
v\cdot n=(1)(1)+(-1)(1)+(0)(1)
\]

\[
=1-1+0=0
\]

Therefore, the line is parallel to the plane or contained in it.

**Step 3. Check whether the initial point belongs to the plane.**

The initial point is:

\[
p=(1,1,0)
\]

Substitute into the plane equation:

\[
1+1+0=2
\]

The point belongs to the plane.

Therefore, the entire line lies in the plane.

## 4. Verification and Consistency Checks

Substitute the parametric equations into the plane:

\[
x=1+t,\quad y=1-t,\quad z=0
\]

\[
(1+t)+(1-t)+0=2
\]

\[
2=2
\]

This identity is true for every real value of \(t\).

Therefore, every point of the line belongs to the plane.

## Final Answer

\[
\boxed{L\subset\Pi}
\]

The line lies entirely in the plane because:

\[
v\cdot n=0
\]

and its initial point satisfies the plane equation.
