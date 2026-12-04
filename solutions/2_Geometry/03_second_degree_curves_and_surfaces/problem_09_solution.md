# Exercise 9. Ellipsoid and Its Cross-Sections

## 1. Problem Statement

Consider the ellipsoid:

\[
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1
\]

Find the semiaxis lengths, describe the cross-section \(z=0\), and explain how the cross-sections \(z=c\) change for \(|c|<4\).

## 2. Theoretical Background and Concepts

The canonical equation of an ellipsoid is:

\[
\frac{x^2}{a^2}+\frac{y^2}{b^2}+\frac{z^2}{c^2}=1
\]

The semiaxis lengths are determined by the square roots of the denominators.

A horizontal cross-section is obtained by fixing the value of \(z\) and substituting it into the equation.

## 3. Detailed Step-by-Step Solution

**Step 1. Identify the semiaxis lengths.**

Compare the equation with the canonical form:

\[
a^2=9,\qquad b^2=4,\qquad c^2=16
\]

Therefore:

\[
\boxed{a=3,\quad b=2,\quad c=4}
\]

The ellipsoid is centered at the origin.

Its longest axis is along the z-axis.

**Step 2. Find the cross-section \(z=0\).**

Substitute \(z=0\):

\[
\frac{x^2}{9}+\frac{y^2}{4}=1
\]

This is an ellipse with semiaxes:

\[
a=3,\qquad b=2
\]

**Step 3. Find the general cross-section \(z=c\).**

Substitute \(z=c\):

\[
\frac{x^2}{9}+\frac{y^2}{4}+\frac{c^2}{16}=1
\]

Rearrange:

\[
\frac{x^2}{9}+\frac{y^2}{4}
=1-\frac{c^2}{16}
\]

For \(|c|<4\), the right-hand side is positive.

Divide by this value:

\[
\boxed{
\frac{x^2}{9(1-c^2/16)}
+
\frac{y^2}{4(1-c^2/16)}
=1
}
\]

The horizontal and vertical semiaxis lengths are:

\[
a_c=3\sqrt{1-\frac{c^2}{16}}
\]

\[
b_c=2\sqrt{1-\frac{c^2}{16}}
\]

As \(|c|\) increases, both semiaxes decrease.

## 4. Verification and Consistency Checks

For \(c=0\):

\[
a_0=3,\qquad b_0=2
\]

This gives the largest horizontal cross-section.

For \(c=2\):

\[
a_2=3\sqrt{1-\frac4{16}}
=\frac{3\sqrt3}{2}
\]

\[
b_2=2\sqrt{1-\frac4{16}}
=\sqrt3
\]

For \(c=4\):

\[
1-\frac{16}{16}=0
\]

The cross-section reduces to a single point at \((0,0,4)\).

The same occurs at \(c=-4\).

For \(|c|>4\), there are no real points.

## Final Answer

Semiaxis lengths:

\[
\boxed{3,\ 2,\ 4}
\]

Cross-section at \(z=0\):

\[
\boxed{\frac{x^2}{9}+\frac{y^2}{4}=1}
\]

For \(|c|<4\), the cross-sections are ellipses that become progressively smaller as \(|c|\) increases.

At \(z=\pm4\), each cross-section is a single point.
