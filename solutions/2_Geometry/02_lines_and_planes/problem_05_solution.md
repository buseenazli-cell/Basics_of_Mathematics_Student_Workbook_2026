# Exercise 5. Relative Position of Two Lines

## 1. Problem Statement

Analyze the relative position of the following lines:

\[
L_1:(x,y,z)=(1,1,0)+t(1,2,1)
\]

\[
L_2:(x,y,z)=(2,0,1)+s(0,1,-1)
\]

Determine whether they intersect, are parallel, or are skew.

## 2. Theoretical Background and Concepts

Two lines in three-dimensional space can have three different relationships:

- Intersecting: they share one point.
- Parallel: their direction vectors are proportional.
- Skew: they do not intersect and are not parallel.

To check intersection, their coordinate equations must have a common solution.

## 3. Detailed Step-by-Step Solution

**Step 1. Write the coordinate equations.**

For the first line:

\[
\begin{cases}
x=1+t\\
y=1+2t\\
z=t
\end{cases}
\]

For the second line:

\[
\begin{cases}
x=2\\
y=s\\
z=1-s
\end{cases}
\]

**Step 2. Check whether the lines intersect.**

Equate the x-coordinates:

\[
1+t=2
\]

\[
t=1
\]

Equate the y-coordinates:

\[
1+2(1)=s
\]

\[
s=3
\]

Now check the z-coordinates:

\[
t=1
\]

\[
1-s=1-3=-2
\]

Since:

\[
1\neq -2
\]

the system has no solution.

Therefore, the lines do not intersect.

**Step 3. Check whether the lines are parallel.**

Their direction vectors are:

\[
v_1=(1,2,1)
\]

\[
v_2=(0,1,-1)
\]

These vectors are not proportional because the first coordinate of \(v_1\) is 1 while the first coordinate of \(v_2\) is 0.

Therefore, the lines are not parallel.

## 4. Verification and Consistency Checks

The intersection equations require:

\[
t=1,\qquad s=3
\]

However, their z-coordinates are different:

\[
z_1=1,\qquad z_2=-2
\]

There is no common point.

Since their direction vectors are not proportional, the lines cannot be parallel.

## Final Answer

\[
\boxed{\text{The lines are skew.}}
\]

They do not intersect and are not parallel.
