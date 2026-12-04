# Exercise 2. A Line in Space

## 1. Problem Statement

Given the line:

\[
L:(x,y,z)=(2,-1,3)+t(1,2,-2)
\]

Find a point on the line and its direction vector. Check whether \(P=(4,3,-1)\) belongs to the line and find the point corresponding to \(t=-1\).

## 2. Theoretical Background and Concepts

A line in three-dimensional space can be represented as:

\[
L=p+tv
\]

where:
- \(p\) is a point on the line.
- \(v\) is the direction vector.
- \(t\) is a real parameter.

A point belongs to the line if all three coordinate equations are satisfied by the same value of \(t\).

## 3. Detailed Step-by-Step Solution

**Step 1. Identify the point and direction vector.**

From the given equation:

\[
\boxed{p=(2,-1,3)}
\]

\[
\boxed{v=(1,2,-2)}
\]

**Step 2. Write the coordinate equations.**

\[
\begin{cases}
x=2+t\\
y=-1+2t\\
z=3-2t
\end{cases}
\]

**Step 3. Check whether \(P=(4,3,-1)\) belongs to the line.**

Using the first coordinate:

\[
4=2+t \Rightarrow t=2
\]

Using the second coordinate:

\[
3=-1+2(2)=3
\]

Using the third coordinate:

\[
-1=3-2(2)=-1
\]

All three coordinates give \(t=2\).

Therefore:

\[
\boxed{P\in L}
\]

**Step 4. Find the point for \(t=-1\).**

\[
x=2+(-1)=1
\]

\[
y=-1+2(-1)=-3
\]

\[
z=3-2(-1)=5
\]

Thus:

\[
\boxed{(1,-3,5)}
\]

## 4. Verification and Consistency Checks

Substitute \(t=-1\) into the original vector equation:

\[
(2,-1,3)+(-1)(1,2,-2)
\]

\[
=(2,-1,3)+(-1,-2,2)
\]

\[
=(1,-3,5)
\]

The result matches the coordinate calculation.

## Final Answer

- Point: \(\boxed{p=(2,-1,3)}\)
- Direction vector: \(\boxed{v=(1,2,-2)}\)
- \(P=(4,3,-1)\) belongs to the line.
- Point for \(t=-1\): \(\boxed{(1,-3,5)}\)
