# Exercise 10. Triangle Area from Vectors

## 1. Problem Statement
Find the area of the triangle $A=(0,0,0)$, $B=(2,1,0)$, $C=(1,3,2)$.

## 2. Theoretical Background and Concepts
$\|\overrightarrow{AB}\times\overrightarrow{AC}\|$ is the area of the parallelogram spanned by the two vectors.

## 3. Detailed Step-by-Step Solution
$$\overrightarrow{AB}=(2,1,0),\quad\overrightarrow{AC}=(1,3,2),\quad\overrightarrow{AB}\times\overrightarrow{AC}=(2,-4,5)$$
Parallelogram area: $\sqrt{4+16+25}=3\sqrt5$.

Triangle area: $\dfrac{3\sqrt5}{2}$.

The factor $\frac12$ appears because a diagonal splits the parallelogram into two congruent triangles.

## 4. Verification and Consistency Checks
$(2,-4,5)\cdot(2,1,0)=0$ and $(2,-4,5)\cdot(1,3,2)=0$.
