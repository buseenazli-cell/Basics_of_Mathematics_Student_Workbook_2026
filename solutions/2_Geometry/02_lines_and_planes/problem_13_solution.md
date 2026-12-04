# Exercise 13. Closest Point on a Plane

## 1. Problem Statement

Find the point on the plane:

\[
x+2y+2z=4
\]

that is closest to:

\[
P=(3,0,0)
\]

Calculate the distance and check that the segment joining the two points is perpendicular to the plane.

## 2. Theoretical Background and Concepts

The closest point on a plane is the orthogonal projection of the given point onto the plane.

The projection formula is:

\[
H=P-\frac{n\cdot P-d}{\|n\|^2}n
\]

where:
- \(P\) is the original point.
- \(n\) is the normal vector.
- \(d\) is the constant in the plane equation.
- \(H\) is the closest point on the plane.

The distance formula is:

\[
D=\frac{|ax_0+by_0+cz_0-d|}{\sqrt{a^2+b^2+c^2}}
\]

## 3. Detailed Step-by-Step Solution

**Step 1. Identify the normal vector.**

From the plane:

\[
x+2y+2z=4
\]

The normal vector is:

\[
n=(1,2,2)
\]

The given point is:

\[
P=(3,0,0)
\]

**Step 2. Calculate the dot product.**

\[
n\cdot P=(1)(3)+(2)(0)+(2)(0)
\]

\[
n\cdot P=3
\]

Calculate the squared length of the normal vector:

\[
\|n\|^2=1^2+2^2+2^2
\]

\[
\|n\|^2=9
\]

**Step 3. Calculate the projection.**

\[
H=P-\frac{3-4}{9}(1,2,2)
\]

\[
H=P+\frac19(1,2,2)
\]

Therefore:

\[
\boxed{H=\left(\frac{28}{9},\frac29,\frac29\right)}
\]

**Step 4. Calculate the distance.**

\[
D=\frac{|3-4|}{\sqrt{1+4+4}}
\]

\[
D=\frac{1}{3}
\]

Therefore:

\[
\boxed{D=\frac13}
\]

## 4. Verification and Consistency Checks

**Check whether H belongs to the plane.**

\[
\frac{28}{9}+2\left(\frac29\right)+2\left(\frac29\right)=4
\]

\[
\frac{28+4+4}{9}=4
\]

\[
\frac{36}{9}=4
\]

The point belongs to the plane.

**Check perpendicularity.**

Calculate the vector from P to H:

\[
H-P=
\left(
\frac19,\frac29,\frac29
\right)
\]

This is a scalar multiple of the normal vector:

\[
H-P=\frac19(1,2,2)
\]

Therefore, the segment is perpendicular to the plane.

## Final Answer

Closest point:

\[
\boxed{H=\left(\frac{28}{9},\frac29,\frac29\right)}
\]

Distance:

\[
\boxed{D=\frac13}
\]

The segment joining P and H is perpendicular to the plane.
