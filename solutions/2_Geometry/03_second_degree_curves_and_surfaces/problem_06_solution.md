# Exercise 6. Shifted Ellipse

## 1. Problem Statement

Reduce the equation:

\[
4x^2+9y^2-16x+18y-11=0
\]

to canonical form. Find the center and semiaxis lengths. Check the center by substitution.

## 2. Theoretical Background and Concepts

The canonical equation of a shifted ellipse is:

\[
\frac{(x-h)^2}{a^2}+
\frac{(y-k)^2}{b^2}=1
\]

Its center is:

\[
C=(h,k)
\]

Completing the square allows us to transform a general quadratic equation into canonical form.

## 3. Detailed Step-by-Step Solution

**Step 1. Group the variables.**

\[
4(x^2-4x)+9(y^2+2y)=11
\]

**Step 2. Complete the square.**

For x:

\[
x^2-4x=(x-2)^2-4
\]

For y:

\[
y^2+2y=(y+1)^2-1
\]

Substitute:

\[
4[(x-2)^2-4]+9[(y+1)^2-1]=11
\]

**Step 3. Simplify.**

\[
4(x-2)^2-16+9(y+1)^2-9=11
\]

\[
4(x-2)^2+9(y+1)^2=36
\]

Divide by 36:

\[
\boxed{
\frac{(x-2)^2}{9}+
\frac{(y+1)^2}{4}=1
}
\]

**Step 4. Identify the center and semiaxes.**

The center is:

\[
\boxed{C=(2,-1)}
\]

The semiaxis lengths are:

\[
a=\sqrt9=3
\]

\[
b=\sqrt4=2
\]

The major axis is horizontal.

## 4. Verification and Consistency Checks

Substitute the center into the original left-hand side:

\[
4(2)^2+9(-1)^2-16(2)+18(-1)-11
\]

\[
=16+9-32-18-11
\]

\[
=-36
\]

This value is consistent with the completed-square form because at the center:

\[
4(0)^2+9(0)^2-36=-36
\]

The center is the point where the left-hand side reaches its minimum value.

## Final Answer

Canonical form:

\[
\boxed{
\frac{(x-2)^2}{9}+
\frac{(y+1)^2}{4}=1
}
\]

- Center: \(\boxed{(2,-1)}\)
- Horizontal semiaxis: \(\boxed{3}\)
- Vertical semiaxis: \(\boxed{2}\)
- Major axis: Horizontal

The ellipse is shifted 2 units right and 1 unit down.
