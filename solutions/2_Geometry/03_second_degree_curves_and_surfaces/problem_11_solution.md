# Exercise 11. Two Similar Surfaces

## 1. Problem Statement

Compare the surfaces:

\[
x^2+y^2-z^2=1
\]

and:

\[
x^2+y^2-z^2=-1
\]

For several values \(z=c\), determine whether the cross-section exists and calculate its radius. Describe the differences between the surfaces.

## 2. Theoretical Background and Concepts

A three-dimensional surface can be analyzed by fixing one coordinate.

For horizontal cross-sections, substitute:

\[
z=c
\]

A circle has the equation:

\[
x^2+y^2=r^2
\]

The value on the right-hand side determines whether the cross-section is a circle, a point, or has no real points.

## 3. Detailed Step-by-Step Solution

### Surface 1

\[
x^2+y^2-z^2=1
\]

**Step 1. Calculate the horizontal cross-section.**

Set:

\[
z=c
\]

Then:

\[
x^2+y^2-c^2=1
\]

Rearrange:

\[
\boxed{x^2+y^2=1+c^2}
\]

This is a circle with radius:

\[
\boxed{r=\sqrt{1+c^2}}
\]

**Step 2. Check several values.**

For \(c=0\):

\[
r=\sqrt1=1
\]

For \(c=1\):

\[
r=\sqrt2
\]

For \(c=2\):

\[
r=\sqrt5
\]

For \(c=-1\):

\[
r=\sqrt2
\]

Every real value of \(c\) produces a circle.

Therefore, the surface has circular cross-sections at every height.

### Surface 2

\[
x^2+y^2-z^2=-1
\]

**Step 1. Calculate the horizontal cross-section.**

Set:

\[
z=c
\]

Then:

\[
x^2+y^2-c^2=-1
\]

Rearrange:

\[
\boxed{x^2+y^2=c^2-1}
\]

A real circle exists only when:

\[
c^2-1>0
\]

Therefore:

\[
|c|>1
\]

Its radius is:

\[
\boxed{r=\sqrt{c^2-1}}
\]

**Step 2. Check several values.**

For \(c=0\):

\[
r^2=-1
\]

There are no real points.

For \(c=1\):

\[
r=0
\]

The cross-section is a single point.

For \(c=2\):

\[
r=\sqrt3
\]

A circle exists.

For \(c=-2\):

\[
r=\sqrt3
\]

A circle also exists.

For \(-1<c<1\), there are no real points.

## 4. Verification and Consistency Checks

The first surface has a circular cross-section for every real value of \(z\). Its smallest circle occurs at \(z=0\), with radius 1.

The second surface has no cross-sections for \(-1<z<1\). It has single points at \(z=-1\) and \(z=1\), and circular cross-sections outside this interval.

This demonstrates that the two surfaces have fundamentally different shapes.

## Final Answer

**First surface:**

\[
\boxed{x^2+y^2-z^2=1}
\]

- One-sheet hyperboloid.
- Every horizontal cross-section is a circle.
- Minimum radius: 1 at \(z=0\).
- Radius increases as \(|z|\) increases.

**Second surface:**

\[
\boxed{x^2+y^2-z^2=-1}
\]

Equivalently:

\[
z^2-x^2-y^2=1
\]

- Two-sheet hyperboloid.
- No cross-sections for \(-1<z<1\).
- Single points at \(z=\pm1\).
- Circular cross-sections for \(|z|>1\).

The first surface is connected, while the second consists of two separate parts.
