# Exercise 10. Projection of a Point onto a Plane

## 1. Problem Statement

Find the orthogonal projection of:

\[
P=(2,1,3)
\]

onto the plane:

\[
x+y+z=3
\]

Then find the reflection of \(P\) across this plane. Check that the midpoint of the segment joining the original point and its reflection lies on the plane.

## 2. Theoretical Background and Concepts

The orthogonal projection of a point onto a plane is the closest point on the plane.

The normal vector determines the direction of the perpendicular projection.

For a plane:

\[
n\cdot X=d
\]

the projection is calculated using:

\[
H=P-\frac{n\cdot P-d}{\|n\|^2}n
\]

The reflection of the point across the plane is:

\[
P'=2H-P
\]

where \(H\) is the projection point.

## 3. Detailed Step-by-Step Solution

**Step 1. Identify the normal vector.**

The plane is:

\[
x+y+z=3
\]

Therefore:

\[
n=(1,1,1)
\]

The given point is:

\[
P=(2,1,3)
\]

**Step 2. Calculate the dot product.**

\[
n\cdot P=(1)(2)+(1)(1)+(1)(3)
\]

\[
n\cdot P=6
\]

Also:

\[
\|n\|^2=1^2+1^2+1^2=3
\]

**Step 3. Calculate the orthogonal projection.**

\[
H=P-\frac{6-3}{3}(1,1,1)
\]

\[
H=(2,1,3)-(1,1,1)
\]

Therefore:

\[
\boxed{H=(1,0,2)}
\]

**Step 4. Calculate the reflection.**

Using:

\[
P'=2H-P
\]

\[
P'=2(1,0,2)-(2,1,3)
\]

\[
P'=(2,0,4)-(2,1,3)
\]

Therefore:

\[
\boxed{P'=(0,-1,1)}
\]

## 4. Verification and Consistency Checks

**Check the projection point:**

\[
1+0+2=3
\]

Therefore, \(H\) belongs to the plane.

**Check the midpoint:**

The midpoint between \(P\) and \(P'\) is:

\[
M=\frac{P+P'}{2}
\]

\[
M=\frac{(2,1,3)+(0,-1,1)}{2}
\]

\[
\boxed{M=(1,0,2)}
\]

Substitute into the plane:

\[
1+0+2=3
\]

The midpoint lies on the plane.

The segment from \(P\) to \(H\) is:

\[
H-P=(-1,-1,-1)
\]

This vector is parallel to the normal vector \((1,1,1)\), confirming perpendicularity.

## Final Answer

Orthogonal projection:

\[
\boxed{H=(1,0,2)}
\]

Reflection:

\[
\boxed{P'=(0,-1,1)}
\]

The midpoint belongs to the plane, as expected.
