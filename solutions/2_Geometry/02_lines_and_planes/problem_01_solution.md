# Exercise 1. Line Through Two Points

## 1. Problem Statement

Find the equation of the line through the points

\[
A=(1,2), \qquad B=(4,-1)
\]

in parametric and general form. Identify a direction vector and an example of a normal vector. Check that both points satisfy the equation.

## 2. Theoretical Background and Concepts

A direction vector of a line passing through two points can be calculated by subtracting their coordinates:

\[
\vec{v}=B-A
\]

The parametric equation of a line is:

\[
(x,y)=A+t\vec{v}
\]

The general equation of a line in two dimensions is:

\[
ax+by+c=0
\]

A normal vector is perpendicular to the direction vector. Therefore, their dot product must equal zero.

## 3. Detailed Step-by-Step Solution

**Step 1. Calculate the direction vector.**

\[
\vec{v}=B-A
\]

\[
\vec{v}=(4-1,-1-2)
\]

\[
\boxed{\vec{v}=(3,-3)}
\]

We can simplify the direction vector:

\[
\boxed{\vec{v}=(1,-1)}
\]

**Step 2. Find the parametric equation.**

Using point \(A=(1,2)\) and direction vector \((1,-1)\):

\[
(x,y)=(1,2)+t(1,-1)
\]

Therefore:

\[
\boxed{
\begin{cases}
x=1+t\\
y=2-t
\end{cases}
}
\]

**Step 3. Find the general equation.**

From the first equation:

\[
t=x-1
\]

Substitute this into the second equation:

\[
y=2-(x-1)
\]

\[
y=3-x
\]

Rearranging:

\[
\boxed{x+y-3=0}
\]

**Step 4. Find a normal vector.**

A normal vector must be perpendicular to the direction vector.

We can choose:

\[
\boxed{\vec{n}=(1,1)}
\]

Check the dot product:

\[
\vec{v}\cdot\vec{n}
=(1)(1)+(-1)(1)=0
\]

Therefore, the vectors are perpendicular.

## 4. Verification and Consistency Checks

**Check point A:**

\[
1+2-3=0
\]

Therefore, point \(A=(1,2)\) satisfies the equation.

**Check point B:**

\[
4+(-1)-3=0
\]

Therefore, point \(B=(4,-1)\) also satisfies the equation.

Both points belong to the same line.

## Final Answer

- Direction vector: \(\boxed{\vec{v}=(1,-1)}\)
- Normal vector: \(\boxed{\vec{n}=(1,1)}\)
- Parametric form:

\[
\boxed{(x,y)=(1,2)+t(1,-1)}
\]

- General form:

\[
\boxed{x+y-3=0}
\]

Both given points satisfy the general equation.
