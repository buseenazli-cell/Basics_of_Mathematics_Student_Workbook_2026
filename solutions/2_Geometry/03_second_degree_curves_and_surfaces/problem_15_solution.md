# Exercise 15. Recognition and Sketch Without a Given Name

## 1. Problem Statement

Consider the two equations:

\[
4x^2+9y^2-8x+36y+4=0
\]

and:

\[
4x^2+y^2=z^2
\]

For the first equation, reduce it to canonical form, identify the curve, and find its important features.

For the second equation, analyze the horizontal and vertical cross-sections before identifying the surface.

## 2. Theoretical Background and Concepts

Completing the square is used to transform a general second-degree equation into canonical form.

The canonical equation of an ellipse is:

\[
\frac{(x-h)^2}{a^2}+
\frac{(y-k)^2}{b^2}=1
\]

For three-dimensional surfaces, cross-sections help identify their geometric shapes.

Fixing \(z=c\) gives a horizontal cross-section, while fixing \(x=0\) or \(y=0\) gives vertical cross-sections.

## 3. Detailed Step-by-Step Solution

### Part 1. Reduce the first equation to canonical form

Given:

\[
4x^2+9y^2-8x+36y+4=0
\]

**Step 1. Group the variables.**

\[
4(x^2-2x)+9(y^2+4y)+4=0
\]

**Step 2. Complete the square.**

For x:

\[
x^2-2x=(x-1)^2-1
\]

For y:

\[
y^2+4y=(y+2)^2-4
\]

Substitute:

\[
4[(x-1)^2-1]+9[(y+2)^2-4]+4=0
\]

**Step 3. Simplify.**

\[
4(x-1)^2-4+9(y+2)^2-36+4=0
\]

\[
4(x-1)^2+9(y+2)^2=36
\]

Divide by 36:

\[
\boxed{
\frac{(x-1)^2}{9}+
\frac{(y+2)^2}{4}=1
}
\]

**Step 4. Identify the important features.**

The equation represents an ellipse.

Its center is:

\[
\boxed{C=(1,-2)}
\]

The semiaxis lengths are:

\[
a=3,\qquad b=2
\]

The major axis is horizontal.

The vertices are:

\[
\boxed{(-2,-2),\ (4,-2)}
\]

The endpoints of the minor axis are:

\[
\boxed{(1,-4),\ (1,0)}
\]

**Step 5. Describe the sketch.**

Draw an ellipse centered at \((1,-2)\).

It extends:

- 3 units left and right.
- 2 units up and down.

The ellipse is wider horizontally.

### Part 2. Analyze the second equation using cross-sections

Given:

\[
4x^2+y^2=z^2
\]

We first examine the cross-sections without using a surface name.

**Step 1. Horizontal cross-sections \(z=c\).**

Substitute:

\[
4x^2+y^2=c^2
\]

For \(c\neq0\), divide by \(c^2\):

\[
\boxed{
\frac{x^2}{c^2/4}+\frac{y^2}{c^2}=1
}
\]

This is an ellipse.

Its semiaxis lengths are:

\[
\boxed{a_x=\frac{|c|}{2}}
\]

\[
\boxed{a_y=|c|}
\]

Therefore, the ellipse is twice as wide along the y-direction as along the x-direction.

For \(c=0\):

\[
4x^2+y^2=0
\]

The only solution is:

\[
\boxed{(0,0,0)}
\]

Thus, the cross-section is a single point.

**Step 2. Vertical cross-section \(x=0\).**

Substitute:

\[
y^2=z^2
\]

Factorize:

\[
(y-z)(y+z)=0
\]

Therefore:

\[
\boxed{z=y\quad\text{or}\quad z=-y}
\]

The cross-section consists of two intersecting lines.

**Step 3. Vertical cross-section \(y=0\).**

Substitute:

\[
4x^2=z^2
\]

Taking square roots:

\[
z=\pm2x
\]

Therefore:

\[
\boxed{z=2x\quad\text{or}\quad z=-2x}
\]

This cross-section also consists of two intersecting lines.

**Step 4. Identify the surface.**

The horizontal cross-sections are ellipses that increase in size as \(|z|\) increases.

The vertical cross-sections through the z-axis consist of two intersecting lines.

The surface is therefore an elliptic double cone.

Its vertex is:

\[
\boxed{(0,0,0)}
\]

It opens in both the positive and negative z-directions.

## 4. Verification and Consistency Checks

### First equation

Check the center:

\[
4(1)^2+9(-2)^2-8(1)+36(-2)+4
\]

\[
=4+36-8-72+4
\]

\[
=-36
\]

This agrees with the completed-square form, where the left-hand side of the original equation has value \(-36\) at the center.

Check the right vertex \((4,-2)\):

\[
4(16)+9(4)-8(4)+36(-2)+4
\]

\[
=64+36-32-72+4=0
\]

The vertex satisfies the original equation.

### Second equation

Check a point at \(z=2\).

The horizontal cross-section is:

\[
4x^2+y^2=4
\]

Choose:

\[
x=1,\qquad y=0
\]

Substitute into the original surface:

\[
4(1)^2+0^2=2^2
\]

\[
4=4
\]

The point \((1,0,2)\) belongs to the surface.

For \(z=0\), the only possible point is the origin, which also satisfies the equation.

All cross-sections are consistent with the original equation.

## Final Answer

### First equation

Canonical form:

\[
\boxed{
\frac{(x-1)^2}{9}+
\frac{(y+2)^2}{4}=1
}
\]

- Type: Ellipse
- Center: \(\boxed{(1,-2)}\)
- Horizontal semiaxis: \(3\)
- Vertical semiaxis: \(2\)
- Major axis: Horizontal

### Second equation

\[
\boxed{4x^2+y^2=z^2}
\]

- Type: Elliptic double cone
- Vertex: \(\boxed{(0,0,0)}\)
- Horizontal cross-sections: Ellipses
- x-direction semiaxis: \(|z|/2\)
- y-direction semiaxis: \(|z|\)
- Vertical cross-sections: Two intersecting lines
- Opening directions: Positive and negative z-axis

The cross-sections demonstrate that the surface is an elliptic cone rather than a circular cone.
