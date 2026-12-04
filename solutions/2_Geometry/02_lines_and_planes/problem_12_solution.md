# Exercise 12. Intersection Line of Two Planes

## 1. Problem Statement

Find the parametric equation of the intersection line of the planes:

\[
x+y+z=3
\]

\[
x-y+z=1
\]

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

## 2. Theoretical Background and Concepts

The intersection of two non-parallel planes in three-dimensional space is a line.

The direction vector of the intersection line must be perpendicular to both normal vectors.

It can be calculated using:

\[
v=n_1\times n_2
\]

Alternatively, the direction vector can be found by solving the system of plane equations.

## 3. Detailed Step-by-Step Solution

**Step 1. Write the system of equations.**

\[
\begin{cases}
x+y+z=3\\
x-y+z=1
\end{cases}
\]

Subtract the second equation from the first:

\[
2y=2
\]

\[
\boxed{y=1}
\]

Substitute into the first equation:

\[
x+1+z=3
\]

\[
x+z=2
\]

Therefore:

\[
x=2-z
\]

Let:

\[
z=t
\]

Then:

\[
x=2-t
\]

The parametric equation is:

\[
\boxed{
\begin{cases}
x=2-t\\
y=1\\
z=t
\end{cases}
}
\]

In vector form:

\[
\boxed{(x,y,z)=(2,1,0)+t(-1,0,1)}
\]

**Step 2. Find the direction vector using the system.**

From the parametric equation:

\[
\boxed{v=(-1,0,1)}
\]

**Step 3. Find the direction vector using the cross product.**

The normal vectors are:

\[
n_1=(1,1,1)
\]

\[
n_2=(1,-1,1)
\]

Calculate:

\[
v=n_1\times n_2
\]

\[
v=
\begin{vmatrix}
i&j&k\\
1&1&1\\
1&-1&1
\end{vmatrix}
\]

\[
v=(2,0,-2)
\]

Simplifying:

\[
\boxed{v=(1,0,-1)}
\]

This vector is the opposite of the direction vector obtained from the system. Both describe the same line.

## 4. Verification and Consistency Checks

Use the parametric equation:

\[
(x,y,z)=(2-t,1,t)
\]

Substitute into the first plane:

\[
(2-t)+1+t=3
\]

\[
3=3
\]

Substitute into the second plane:

\[
(2-t)-1+t=1
\]

\[
1=1
\]

Both equations hold for every value of \(t\).

The two direction vectors:

\[
(-1,0,1)
\]

and:

\[
(1,0,-1)
\]

are scalar multiples of each other.

Therefore, they describe the same direction.

## Final Answer

Intersection line:

\[
\boxed{(x,y,z)=(2,1,0)+t(-1,0,1)}
\]

Direction vector from the system:

\[
\boxed{(-1,0,1)}
\]

Direction vector from the cross product:

\[
\boxed{(2,0,-2)}
\]

Both methods give equivalent direction vectors.
