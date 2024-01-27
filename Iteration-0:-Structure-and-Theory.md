# Iteration 0

References at the bottom of the page.

## Bones

Iteration 0 is going to be throwing together the basic branch-and-bound (BB) algorithm structure of my solver. I will be using BB to satisfy any of the four criteria given a set of points in a metric space:
1. MinMax: Maximize the are of the smallest triangle;
2. MaxMin: Minimize the area of the largest triangle;
3. $\alpha$: Find a triangulation for which the angle of every triangle is greater than $\alpha$;
4. Max $\alpha$: Find the largest-angle $\alpha$ triangulation.

Each of these are exhaustive in the worst case, and except for $\alpha$ search, average case as well. Using BB will allow us to make cuts on solution instances that are dominated by another one found so far. For MinMax, MaxMin, and Max $\alpha$ searches, we will opt to use depth-first search. $\alpha$ search will be done via breadth-first search.

### Sufficient conditions for triangulation

**Definition.** Let $G = (V, E)$ be a graph. Then $G$ is a triangulation if and only if, for each vertex $v \in V$, $deg\ v > 0$, and for each vertex $u$ adjacent to $v$, there exists a distinct vertex $w \neq u$ adjacent to $v$ satisfying $uw \in E$.

This will provide to us a mechanism to verify that a graph $G$ is indeed a triangulation.

### Mechanisms required for implementation

For this software, I will be extending my existing C++ graph software, grapph. The only thing that grapph itself needs is the ability to track the positional information of vertices; *technically*, everything else can be implemented elsewhere, but I think the easiest way to get away with this would be to extend the `grapph::Graph` class with an association of `vertex_t` to some state sheet. For everything else, I will just be using the standard C++ library. I will too need a way to check the following information:
* Do two edges intersect?
* What edges are (not) available to add to the current triangulation?
* What vertices do (not) satisfy the sufficient conditions of a triangulation?
* Given a triangle, what is its area?
* Given a triangle, what are its angles?

## References

1. [This thesis](https://core.ac.uk/download/pdf/226134402.pdf) submitted of Dr. Tzvetalin Vassilev has been very helpful.
2. [grapph](https://github.com/mwhicks-dev/grapph) C++ graph encoding library that I plan on using.