# Exercise 9. Distances

## 1. Problem Statement

Calculate:

1. The distance from \(P=(2,3)\) to the line:

\[
3x+4y-10=0
\]

2. The distance from \(Q=(2,-1,3)\) to the plane:

\[
2x-2y+z-4=0
\]

Compare both formulas and explain their connection with the normal direction.

## 2. Theoretical Background and Concepts

The distance from a point to a line in two dimensions is:

\[
d=\frac{|ax_0+by_0+c|}
{\sqrt{a^2+b^2}}
\]

The distance from a point to a plane in three dimensions is:

\[
d=\frac{|ax_0+by_0+cz_0+d_0|}
{\sqrt{a^2+b^2+c^2}}
\]

Both formulas calculate the shortest perpendicular distance from a point to a geometric object.

## 3. Detailed Step-by-Step Solution

### Part 1. Distance from a point to a line

Given:

\[
P=(2,3)
\]

\[
3x+4y-10=0
\]

Identify the coefficients:

\[
a=3,\quad b=4,\quad c=-10
\]

Apply the distance formula:

\[
d=\frac{|3(2)+4(3)-10|}
{\sqrt{3^2+4^2}}
\]

Simplify:

\[
d=\frac{|6+12-10|}{\sqrt{9+16}}
\]

\[
d=\frac{8}{5}
\]

Therefore:

\[
\boxed{d_1=\frac85}
\]

### Part 2. Distance from a point to a plane

Given:

\[
Q=(2,-1,3)
\]

\[
2x-2y+z-4=0
\]

Identify the coefficients:

\[
a=2,\quad b=-2,\quad c=1,\quad d_0=-4
\]

Apply the distance formula:

\[
d=\frac{|2(2)-2(-1)+3-4|}
{\sqrt{2^2+(-2)^2+1^2}}
\]

Simplify:

\[
d=\frac{|4+2+3-4|}
{\sqrt{4+4+1}}
\]

\[
d=\frac{5}{3}
\]

Therefore:

\[
\boxed{d_2=\frac53}
\]

## 4. Verification and Consistency Checks

For the first calculation:

\[
\sqrt{3^2+4^2}=5
\]

The distance is positive:

\[
d_1=\frac85=1.6
\]

For the second calculation:

\[
\sqrt{2^2+(-2)^2+1^2}=3
\]

The distance is also positive:

\[
d_2=\frac53\approx1.667
\]

Both results are consistent with the distance formulas.

The denominators represent the lengths of the normal vectors. The numerators measure the signed displacement in the normal direction.

## Final Answer

1. Distance from the point to the line:

\[
\boxed{d_1=\frac85}
\]

2. Distance from the point to the plane:

\[
\boxed{d_2=\frac53}
\]

Both formulas are based on perpendicular distance in the normal direction.
