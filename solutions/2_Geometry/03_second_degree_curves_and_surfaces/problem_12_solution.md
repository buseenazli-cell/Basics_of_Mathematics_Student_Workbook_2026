# Exercise 12. Recognizing a Surface from Cross-Sections

## 1. Problem Statement

A surface has the following properties:

- The cross-section \(z=0\) is a point.
- For \(z>0\), the cross-sections \(z=\text{constant}\) are circles with increasing radius.
- Vertical cross-sections through the \(Oz\) axis are parabolas.

Propose an equation for the surface and justify the choice.

## 2. Theoretical Background and Concepts

A circular horizontal cross-section can be represented by:

\[
x^2+y^2=r^2
\]

If the radius increases with height, a simple relationship is:

\[
r^2=z
\]

Substituting this into the circle equation gives:

\[
x^2+y^2=z
\]

This equation can also be recognized through its vertical cross-sections.

## 3. Detailed Step-by-Step Solution

**Step 1. Analyze the cross-section \(z=0\).**

If the radius is zero, the equation becomes:

\[
x^2+y^2=0
\]

The only real solution is:

\[
\boxed{(0,0,0)}
\]

Therefore, the cross-section is a single point.

**Step 2. Analyze the cross-sections \(z=c\).**

Propose the equation:

\[
\boxed{z=x^2+y^2}
\]

Substitute \(z=c\):

\[
x^2+y^2=c
\]

For \(c>0\), this is a circle with radius:

\[
\boxed{r=\sqrt c}
\]

As \(c\) increases, the radius also increases.

**Step 3. Analyze vertical cross-sections.**

Set \(x=0\):

\[
z=y^2
\]

This is a parabola in the yz-plane.

Set \(y=0\):

\[
z=x^2
\]

This is a parabola in the xz-plane.

Both cross-sections pass through the Oz axis and open upward.

## 4. Verification and Consistency Checks

At \(z=0\):

\[
x^2+y^2=0
\]

Only the origin satisfies the equation.

At \(z=1\):

\[
x^2+y^2=1
\]

The cross-section is a circle with radius 1.

At \(z=4\):

\[
x^2+y^2=4
\]

The cross-section is a circle with radius 2.

The radius increases as expected.

The vertical cross-sections are also parabolas, matching the given conditions.

## Final Answer

A suitable equation is:

\[
\boxed{z=x^2+y^2}
\]

The surface is an upward-opening elliptic paraboloid.

It satisfies all three given geometric properties.
