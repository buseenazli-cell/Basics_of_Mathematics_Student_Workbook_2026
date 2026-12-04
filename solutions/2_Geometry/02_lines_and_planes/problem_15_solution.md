# Exercise 15. Complete Classification of a Line Relative to a Plane

## 1. Problem Statement

Given a line:

\[
L:p+tv
\]

and a plane:

\[
\Pi:n\cdot x=d
\]

State the conditions that distinguish the following three cases:

1. The line intersects the plane at exactly one point.
2. The line is parallel to the plane and has no common points.
3. The line lies entirely in the plane.

Provide a simple numerical example for each case.

## 2. Theoretical Background and Concepts

A line in three-dimensional space is described by:

\[
L=p+tv
\]

where:
- \(p\) is a point on the line.
- \(v\) is the direction vector.
- \(t\) is a real parameter.

A plane is described by:

\[
n\cdot x=d
\]

where:
- \(n\) is the normal vector.
- \(x\) represents a point in the plane.
- \(d\) is a constant.

The dot product between the direction vector and the normal vector determines the relationship between the line and the plane.

Substituting the line into the plane equation gives:

\[
n\cdot(p+tv)=d
\]

Expanding:

\[
n\cdot p+t(n\cdot v)=d
\]

This equation allows us to distinguish all three cases.

## 3. Detailed Step-by-Step Solution

### Case 1. The line intersects the plane at exactly one point

The condition is:

\[
\boxed{n\cdot v\neq 0}
\]

The parameter can be calculated as:

\[
\boxed{t=\frac{d-n\cdot p}{n\cdot v}}
\]

**Example:**

Consider the plane:

\[
z=0
\]

And the line:

\[
L=(0,0,1)+t(1,0,-1)
\]

The normal vector is:

\[
n=(0,0,1)
\]

The direction vector is:

\[
v=(1,0,-1)
\]

Calculate the dot product:

\[
n\cdot v=-1
\]

Since the result is not zero, the line intersects the plane.

Substitute the line into the plane:

\[
1-t=0
\]

\[
t=1
\]

The intersection point is:

\[
\boxed{(1,0,0)}
\]

### Case 2. The line is parallel to the plane and has no common points

The conditions are:

\[
\boxed{n\cdot v=0}
\]

and:

\[
\boxed{n\cdot p\neq d}
\]

The direction vector is perpendicular to the normal vector, but the initial point does not belong to the plane.

**Example:**

Consider the plane:

\[
z=0
\]

And the line:

\[
L=(0,0,1)+t(1,0,0)
\]

The normal vector is:

\[
n=(0,0,1)
\]

The direction vector is:

\[
v=(1,0,0)
\]

Calculate the dot product:

\[
n\cdot v=0
\]

Check the initial point:

\[
n\cdot p=1
\]

Since:

\[
1\neq 0
\]

the line does not lie in the plane.

Therefore:

\[
\boxed{\text{The line is parallel to the plane.}}
\]

### Case 3. The line lies entirely in the plane

The conditions are:

\[
\boxed{n\cdot v=0}
\]

and:

\[
\boxed{n\cdot p=d}
\]

The direction vector is perpendicular to the normal vector, and the initial point belongs to the plane.

**Example:**

Consider the plane:

\[
z=0
\]

And the line:

\[
L=(0,0,0)+t(1,0,0)
\]

The normal vector is:

\[
n=(0,0,1)
\]

The direction vector is:

\[
v=(1,0,0)
\]

Calculate the dot product:

\[
n\cdot v=0
\]

Check the initial point:

\[
n\cdot p=0
\]

Since:

\[
0=d
\]

both conditions are satisfied.

Therefore:

\[
\boxed{\text{The entire line lies in the plane.}}
\]

## 4. Verification and Consistency Checks

The three cases can be summarized as follows:

| Case | Condition | Result |
|---|---|---|
| Intersection | \(n\cdot v\neq 0\) | One intersection point |
| Parallel | \(n\cdot v=0\), \(n\cdot p\neq d\) | No common points |
| Contained | \(n\cdot v=0\), \(n\cdot p=d\) | Entire line lies in plane |

All three examples satisfy their corresponding mathematical conditions.

The dot product determines whether the line's direction is perpendicular to the normal vector. Checking the initial point then distinguishes parallelism from containment.

## Final Answer

The complete classification is:

**1. One intersection point:**

\[
\boxed{n\cdot v\neq 0}
\]

**2. Parallel with no common points:**

\[
\boxed{n\cdot v=0,\quad n\cdot p\neq d}
\]

**3. The line is contained in the plane:**

\[
\boxed{n\cdot v=0,\quad n\cdot p=d}
\]

These conditions provide a complete method for determining the relative position of any line and plane in three-dimensional space.
