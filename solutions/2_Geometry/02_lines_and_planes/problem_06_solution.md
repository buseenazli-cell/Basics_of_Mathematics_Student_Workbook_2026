# Exercise 6. Angle Between Planes

## 1. Problem Statement

Given two planes:

\[
\Pi_1:x+y+z=1
\]

\[
\Pi_2:x-y=2
\]

Determine whether the planes are parallel. If not, calculate the angle between them.

## 2. Theoretical Background and Concepts

The normal vector of a plane is obtained from the coefficients of its equation.

The angle between two planes is the acute angle between their normal vectors.

The formula is:

\[
\cos\theta=
\frac{|n_1\cdot n_2|}
{\|n_1\|\|n_2\|}
\]

Two planes are parallel if their normal vectors are proportional.

## 3. Detailed Step-by-Step Solution

**Step 1. Find the normal vectors.**

For the first plane:

\[
n_1=(1,1,1)
\]

For the second plane:

\[
n_2=(1,-1,0)
\]

**Step 2. Determine whether the planes are parallel.**

The vectors are not proportional.

Therefore, the planes are not parallel.

**Step 3. Calculate the dot product.**

\[
n_1\cdot n_2
=(1)(1)+(1)(-1)+(1)(0)
\]

\[
=1-1+0=0
\]

**Step 4. Calculate the angle.**

\[
\cos\theta=
\frac{|0|}{\sqrt{3}\sqrt{2}}
\]

\[
\cos\theta=0
\]

Therefore:

\[
\boxed{\theta=90^\circ}
\]

## 4. Verification and Consistency Checks

The dot product of the normal vectors equals zero.

This means that the normal vectors are perpendicular. Consequently, the planes are also perpendicular.

The calculation only requires normal vectors because they completely determine the orientation of their respective planes.

## Final Answer

The planes are not parallel.

The angle between them is:

\[
\boxed{\theta=90^\circ}
\]

The planes are perpendicular.
