# Exercise 13. Intersection of a Sphere and a Plane

## 1. Problem Statement

Given the sphere:

\[
x^2+y^2+z^2=25
\]

and the plane:

\[
z=3
\]

Find the intersection curve and its radius. Describe what happens for a general plane \(z=c\).

## 2. Theoretical Background and Concepts

A sphere centered at the origin has the equation:

\[
x^2+y^2+z^2=r^2
\]

A horizontal plane \(z=c\) intersects the sphere in a circle, provided that the plane passes through the sphere or touches it.

Substituting \(z=c\) gives:

\[
x^2+y^2=r^2-c^2
\]

The radius of the intersection circle is:

\[
\rho=\sqrt{r^2-c^2}
\]

## 3. Detailed Step-by-Step Solution

**Step 1. Substitute the plane equation into the sphere.**

The sphere is:

\[
x^2+y^2+z^2=25
\]

Since:

\[
z=3
\]

we obtain:

\[
x^2+y^2+3^2=25
\]

\[
x^2+y^2+9=25
\]

Therefore:

\[
\boxed{x^2+y^2=16}
\]

**Step 2. Find the radius.**

Compare with the circle equation:

\[
x^2+y^2=\rho^2
\]

Thus:

\[
\rho^2=16
\]

\[
\boxed{\rho=4}
\]

The intersection is a circle centered at \((0,0,3)\).

**Step 3. Analyze a general plane \(z=c\).**

Substitute:

\[
x^2+y^2+c^2=25
\]

Rearrange:

\[
\boxed{x^2+y^2=25-c^2}
\]

The possible cases are:

- If \(|c|<5\), the intersection is a circle.
- If \(|c|=5\), the intersection is a single point.
- If \(|c|>5\), there is no real intersection.

For \(|c|<5\), the radius is:

\[
\boxed{\rho=\sqrt{25-c^2}}
\]

## 4. Verification and Consistency Checks

For \(c=3\):

\[
\rho=\sqrt{25-9}
\]

\[
\rho=\sqrt{16}=4
\]

This agrees with the intersection equation:

\[
x^2+y^2=16
\]

At \(c=0\), the circle has the maximum radius:

\[
\rho=5
\]

At \(c=5\), the radius is zero and the intersection is the north pole:

\[
(0,0,5)
\]

The same occurs at \(c=-5\).

## Final Answer

Intersection equation:

\[
\boxed{x^2+y^2=16,\quad z=3}
\]

Intersection radius:

\[
\boxed{\rho=4}
\]

For a general plane \(z=c\):

\[
\boxed{x^2+y^2=25-c^2}
\]

The intersection is a circle for \(|c|<5\), a point for \(|c|=5\), and empty for \(|c|>5\).
