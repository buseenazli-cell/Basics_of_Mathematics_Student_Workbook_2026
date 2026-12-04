# Exercise 14. Contrast: Intersection and Parallelism

## 1. Problem Statement

Given the point:

\[
P=(0,0,1)
\]

and two direction vectors:

\[
v_1=(2,1,-1)
\]

\[
v_2=(2,1,0)
\]

Analyze the position of each line relative to the plane:

\[
z=0
\]

Find the intersection point for the line that intersects the plane and explain why the other line is parallel to it.

## 2. Theoretical Background and Concepts

The plane:

\[
z=0
\]

has the normal vector:

\[
n=(0,0,1)
\]

The dot product between a line's direction vector and the plane's normal vector determines whether the line is parallel to the plane.

- If \(v\cdot n\neq 0\), the line intersects the plane at one point.
- If \(v\cdot n=0\), the line is parallel to the plane or contained in it.

The initial point determines which of the last two cases applies.

## 3. Detailed Step-by-Step Solution

### Part 1. First line

The first line is:

\[
L_1=(0,0,1)+t(2,1,-1)
\]

Its coordinate equations are:

\[
\begin{cases}
x=2t\\
y=t\\
z=1-t
\end{cases}
\]

The normal vector is:

\[
n=(0,0,1)
\]

Calculate the dot product:

\[
v_1\cdot n=(2)(0)+(1)(0)+(-1)(1)
\]

\[
v_1\cdot n=-1
\]

Since the dot product is not zero, the line intersects the plane at one point.

Set \(z=0\):

\[
1-t=0
\]

\[
t=1
\]

Substitute into the line:

\[
x=2,\quad y=1,\quad z=0
\]

Therefore:

\[
\boxed{P_1=(2,1,0)}
\]

### Part 2. Second line

The second line is:

\[
L_2=(0,0,1)+t(2,1,0)
\]

Its coordinate equations are:

\[
\begin{cases}
x=2t\\
y=t\\
z=1
\end{cases}
\]

Calculate the dot product:

\[
v_2\cdot n=(2)(0)+(1)(0)+(0)(1)
\]

\[
v_2\cdot n=0
\]

The direction vector is perpendicular to the normal vector.

Therefore, the line is parallel to the plane or contained in it.

The initial point is:

\[
P=(0,0,1)
\]

Since:

\[
z=1\neq 0
\]

the initial point does not belong to the plane.

Therefore, the entire line is parallel to the plane and does not intersect it.

## 4. Verification and Consistency Checks

For the first line, substitute \(t=1\):

\[
(2,1,0)
\]

Check the plane:

\[
z=0
\]

The intersection point satisfies the plane equation.

For the second line, the z-coordinate is always:

\[
z=1
\]

It can never equal zero.

Therefore, the second line has no intersection with the plane.

## Final Answer

**First line:**

\[
\boxed{\text{Intersects the plane at }(2,1,0)}
\]

**Second line:**

\[
\boxed{\text{Parallel to the plane, with no intersection}}
\]

The dot product identifies the direction relationship without requiring the full intersection calculation.
