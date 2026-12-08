# Experimental Comparison of Ball Trees

## Overview

This project implements and experimentally compares four ball tree
construction methods: Median Split, Farthest Pivot, TopDown, and
Greedy Tree.

The main purpose is to study the Greedy Tree introduced in
*Proximity Search in the Greedy Tree* (Chubet et al., 2023) [3],
understand its structural properties and search guarantees, and
compare its performance with three other ball tree construction
methods.

## Ball Tree

A ball tree is a hierarchical geometric data structure used for
proximity search in metric spaces, including nearest neighbor search,
k-nearest neighbor search, and range search [1, 3].

Let $P$ be a finite set of points in a metric space $(X,d)$.
A ball with center $c\in X$ and radius $r\geq 0$ is defined as

$$
B(c,r)=\{x\in X:d(c,x)\leq r\}.
$$

A ball tree organizes the points into a binary tree. Each node $v$
represents a subset $P_v\subseteq P$ and stores a bounding ball
$B(c_v,r_v)$.

The tree satisfies the following properties:

- The root represents the entire point set:

$$
P_{\mathrm{root}}=P.
$$

- For each internal node $v$ with children $v_L$ and $v_R$,
  their point sets form a partition of $P_v$:

$$
P_v=P_{v_L}\cup P_{v_R},
$$

$$
P_{v_L}\cap P_{v_R}=\varnothing.
$$

- The bounding ball of each node contains all points represented
  by that node:

$$
P_v\subseteq B(c_v,r_v).
$$

Although the point sets represented by sibling nodes are disjoint,
their bounding balls may overlap. In this project, each leaf
represents a single data point and has radius zero.

### Distance Bounds

By the triangle inequality, for a query point $q$ and any point
$p\in P_v$,

$$
d(q,c_v)-d(c_v,p)
\leq d(q,p)
\leq d(q,c_v)+d(c_v,p).
$$

Since $d(c_v,p)\leq r_v$, the lower and upper distance bounds
of node $v$ are defined as

$$
L(q,v)=\max\{0,d(q,c_v)-r_v\},
$$

$$
U(q,v)=d(q,c_v)+r_v.
$$

Therefore,

$$
L(q,v)\leq d(q,p)\leq U(q,v),
\qquad \forall p\in P_v.
$$

These bounds are used during proximity search to determine whether
a subtree needs to be explored.

The definition of a ball tree does not specify how the point sets
are partitioned or how the bounding balls are constructed. Different
construction methods can therefore produce different ball trees
for the same dataset.

## Tree Construction

Four ball tree construction methods are implemented in this project.

| Method | Description | Reference |
|---|---|---|
| Median Split | Coordinate-based median partitioning with centroid-based bounding balls. | [1] |
| Farthest Pivot | Distance-based partitioning using two distant pivots, with centroid-based bounding balls. | [2] |
| TopDown | Partitioning that minimizes the estimated total volume of two bounding balls. | [1] |
| Greedy Tree | Incremental construction based on an approximate greedy permutation and lazy predecessor updates. | [3] |

Median Split, Farthest Pivot, and TopDown recursively partition
the point set into smaller subsets, whereas the Greedy Tree is
constructed incrementally from an approximate greedy permutation.

All implementations use the Euclidean distance in $\mathbb{R}^D$:

$$
d(p,q)=\|p-q\|_2
=\sqrt{\sum_{j=1}^{D}(p_j-q_j)^2}.
$$

### 1. Median Split and Farthest Pivot

Median Split and Farthest Pivot follow the same recursive
construction procedure but use different partitioning strategies.

Given a nonempty point set $S\subseteq\mathbb{R}^D$, the center
of its bounding ball is computed as the centroid:

$$
c(S)=\frac{1}{|S|}\sum_{p\in S}p.
$$

The radius is the maximum distance from the centroid to any point
in $S$:

$$
r(S)=\max_{p\in S}d(c(S),p).
$$

If $S$ contains a single point, a leaf node is created with
radius zero. Otherwise, $S$ is partitioned into two nonempty
subsets $S_L$ and $S_R$.

The same procedure is recursively applied to both subsets to
construct the left and right subtrees.

#### Median Split

Median Split is based on the k-d construction algorithm
described by Omohundro [1].

For each coordinate dimension $j$, the spread of the point
set is defined as

$$
w_j=\max_{p\in S}p_j-\min_{p\in S}p_j.
$$

The dimension with the largest spread is selected:

$$
j^*=\arg\max_{1\leq j\leq D}w_j.
$$

The points are partitioned at the median rank of their coordinate
values along dimension $j^*$.

The resulting subsets satisfy

$$
|S_L|=\left\lfloor\frac{|S|}{2}\right\rfloor,
$$

$$
|S_R|=\left\lceil\frac{|S|}{2}\right\rceil.
$$

When multiple points have the same coordinate value, their original
indices are used to determine their ordering.

The two subsets are then recursively processed.

Unlike the original k-d construction in [1], this implementation
computes the bounding balls directly from their assigned points
rather than by merging child balls.

#### Farthest Pivot

Farthest Pivot is based on the metric tree splitting method
described by Moore [2].

The first pivot $a$ is selected as the point farthest from the
centroid of $S$:

$$
a=\arg\max_{p\in S}d(c(S),p).
$$

The second pivot $b$ is selected as the point farthest from $a$:

$$
b=\arg\max_{p\in S}d(a,p).
$$

The points are partitioned according to their distances to
the two pivots:

$$
S_L=\{p\in S:d(p,a)\leq d(p,b)\},
$$

$$
S_R=\{p\in S:d(p,a)>d(p,b)\}.
$$

In Euclidean space, for two distinct pivots, the splitting
boundary is the perpendicular bisecting hyperplane between
$a$ and $b$.

If the partition produces an empty subset, the points are
instead divided into two subsets of approximately equal
cardinality.

The pivots are used only to determine the partition.
The centers and radii of the resulting bounding balls are
computed independently from their assigned points.

The two subsets are then recursively processed.

### 2. TopDown

The TopDown construction is based on the volume-based splitting
algorithm described by Omohundro [1].

Instead of directly selecting a splitting dimension or two pivots,
this method examines possible partitions along every coordinate
dimension and selects the partition that minimizes the estimated
total volume of the two resulting bounding balls.

#### Ball Merging

Given two balls

$$
B_1=B(c_1,r_1),\qquad B_2=B(c_2,r_2),
$$

let

$$
s=d(c_1,c_2).
$$

If

$$
s+r_2\leq r_1,
$$

then $B_1$ contains $B_2$, and $B_1$ is returned.

Similarly, if

$$
s+r_1\leq r_2,
$$

then $B_2$ is returned.

Otherwise, the radius and center of the merged ball are
computed as

$$
r=\frac{s+r_1+r_2}{2},
$$

$$
c=c_1+\frac{r-r_1}{s}(c_2-c_1).
$$

The resulting ball is the smallest Euclidean ball containing
both original balls.

#### Partitioning

Given a point set $S$ containing $m$ points, the points are
sorted along each coordinate dimension $j$, producing an
ordered sequence

$$
p_1,p_2,\ldots,p_m.
$$

For each dimension, two sequences of bounding balls are
constructed:

- **Prefix balls:** obtained by successively merging points
  from left to right.
- **Suffix balls:** obtained by successively merging points
  from right to left.

Each individual point is initially treated as a ball of
radius zero.

For a splitting position $k$, the prefix ball contains

$$
S_L=\{p_1,\ldots,p_k\},
$$

while the suffix ball contains

$$
S_R=\{p_{k+1},\ldots,p_m\}.
$$

Let $r_L(j,k)$ and $r_R(j,k)$ denote the radii of these
two estimated bounding balls.

The volume of a $D$-dimensional Euclidean ball is

$$
V_D(r)=\frac{\pi^{D/2}}{\Gamma(D/2+1)}r^D.
$$

Since the multiplicative constant is the same for all
candidate partitions, the splitting cost is defined as

$$
C(j,k)=r_L(j,k)^D+r_R(j,k)^D.
$$

The splitting dimension and position are selected as

$$
(j^*,k^*)=
\arg\min_{\substack{1\leq j\leq D\\1\leq k<m}}
C(j,k).
$$

When two partitions have the same cost, the more balanced
partition is preferred.

The resulting subsets are recursively processed until each
leaf contains a single point.

Unlike Median Split and Farthest Pivot, the bounding ball
of an internal node is obtained by merging the bounding
balls of its two children.

### 3. Greedy Tree

The Greedy Tree introduced by Chubet et al. [3] is constructed
from an approximate greedy permutation and a predecessor
mapping.

The construction consists of two stages:

1. Computing the approximate greedy permutation and its
   predecessor mapping.
2. Incrementally constructing the binary tree.

#### Greedy Permutation

Given a finite point set $P$, an arbitrary point $p_0$
is selected as the initial point, called the seed.

Let

$$
P_i=\{p_0,p_1,\ldots,p_{i-1}\}
$$

denote the set of previously selected points.

The distance from a point $p$ to the selected point set
is defined as

$$
d(p,P_i)=\min_{x\in P_i}d(p,x).
$$

A greedy permutation is obtained by repeatedly selecting
the unselected point farthest from the previously selected
point set:

$$
p_i=\arg\max_{p\in P\setminus P_i}d(p,P_i).
$$

This produces a permutation

$$
(p_0,p_1,\ldots,p_{n-1}).
$$

#### Approximate Greedy Permutation and Lazy Predecessor

Rather than computing an exact greedy permutation, this
implementation uses lazy predecessor updates with a
parameter $\alpha>1$.

Each unselected point $p$ maintains a predecessor $T(p)$
among the previously selected points and an assigned distance

$$
A(p)=d(p,T(p)).
$$

Initially, all unselected points are assigned to $p_0$.

When a new point $x$ is selected, the predecessor of an
unselected point $p$ is updated only if

$$
d(p,x)<\frac{A(p)}{\alpha}.
$$

If this condition is satisfied,

$$
T(p)\leftarrow x,
$$

$$
A(p)\leftarrow d(p,x).
$$

Otherwise, the existing predecessor and assigned distance
are retained.

The next point is selected as

$$
p_i=\arg\max_{p\in P\setminus P_i}A(p).
$$

The predecessor assignment maintains the following
approximation property:

$$
d(p,P_i)\leq A(p)\leq\alpha d(p,P_i).
$$

Consequently, the selected point satisfies

$$
d(p_i,P_i)\geq
\frac{1}{\alpha}
\max_{p\in P\setminus P_i}d(p,P_i).
$$

This produces an approximate greedy permutation together
with a predecessor mapping.

In this project, the parameter is set to

$$
\alpha=1.5.
$$

#### Incremental Tree Construction

Initially, the tree consists of a single leaf centered at
$p_0$, with radius zero.

The remaining points are inserted according to the computed
permutation.

For each new point $b$, let

$$
a=T(b)
$$

be its predecessor.

The leaf centered at $a$ is converted into an internal
node while retaining its original center.

Two children are then created:

- A left child centered at $a$.
- A right child centered at $b$.

Both children initially have radius zero.

The radii of the new internal node and its ancestors are
updated according to

$$
r_v\leftarrow\max\{r_v,d(c_v,b)\}.
$$

Consequently, the radius of every node satisfies

$$
r_v=\max_{p\in P_v}d(c_v,p).
$$

The construction terminates when all points have been
inserted.

The resulting Greedy Tree satisfies the following
structural properties:

- Every node is centered at an original data point.
- Every internal node shares its center with its left child.
- Each right child introduces a new data point as its center.
- Each leaf represents a single data point.
- The tree contains $n$ leaves and $n-1$ internal nodes.

These properties are used by the Greedy-specific search
algorithms.

### Construction Summary

| Property | Median Split | Farthest Pivot | TopDown | Greedy Tree |
|---|---|---|---|---|
| Construction strategy | Recursive | Recursive | Recursive | Incremental |
| Partitioning criterion | Coordinate median | Pivot distance | Estimated volume | Predecessor mapping |
| Ball center | Centroid | Centroid | Ball merging | Data point |
| Ball radius | Maximum distance | Maximum distance | Ball merging | Maximum distance |
| Balanced partition | Guaranteed | Not guaranteed | Not guaranteed | Not required |
| Parent and left child share center | Not required | Not required | Not required | Guaranteed |

## Search Algorithms

The generic search algorithms use depth-first branch-and-bound
traversal, visiting the child with the smaller distance lower
bound first.

The Greedy-specific algorithms use largest-radius-first
traversal and reuse previously computed center distances.

| Algorithm | Description | Reference |
|---|---|---|
| NN | Exact nearest neighbor search with pruning. | [1] |
| kNN | Exact k-nearest neighbor search using a bounded candidate max-heap. | [1] |
| ANN | Approximate nearest neighbor search using approximation-based pruning. | [1, 4] |
| AkNN | Approximate k-nearest neighbor search using approximation-based pruning. | [1, 4] |
| Greedy ANN | Largest-radius-first search with center distance reuse. | [3] |
| Greedy AkNN | Largest-radius-first search with center distance reuse and a bounded point-candidate max-heap. | Adapted from [3, 4] |

The Greedy AkNN algorithm is a simplified extension of
Greedy ANN. It maintains a node priority queue and a bounded
point-candidate max-heap, rather than implementing the weighted
candidate-subtree algorithm described in Section 7 of [3].

## Experiments

The experiments consist of two main comparisons:

- **Tree construction:** Compare the four construction methods
  using the same generic NN, kNN, ANN, and AkNN algorithms.

- **Search algorithms:** Compare generic ANN and AkNN with their
  Greedy-specific counterparts on the same Greedy Tree.

The experiments use uniformly distributed and clustered datasets.

The evaluation metrics include:

- Construction time.
- Tree height.
- Average query time.
- Number of visited nodes.
- Number of distance computations.
- Approximation distance ratios.
- Recall.

## AI Disclosure

The author used ChatGPT 6.0 to varying degrees throughout the
development of this project.

The Median Split and Farthest Pivot constructions, as well as
the NN and kNN algorithms, were implemented independently
without AI assistance.

ChatGPT was consulted during the implementation and refinement
of TopDown, Greedy Tree, ANN, AkNN, and the Greedy Tree-specific
search strategies.

The C++ benchmark and Python experiments were developed with
substantial AI assistance. ChatGPT was also used for debugging.

The implementation follows a traditional C++ style, primarily
using C-style constructs and the Standard Template Library
(STL), reflecting the author's programming background.

## References

[1] S. M. Omohundro.
[Five Balltree Construction Algorithms](https://steveomohundro.com/wp-content/uploads/2009/03/omohundro89_five_balltree_construction_algorithms.pdf).
ICSI Technical Report TR-89-063, 1989.

[2] A. W. Moore.
[The Anchors Hierarchy: Using the Triangle Inequality to Survive High Dimensional Data](https://publications.ri.cmu.edu/storage/publications/pub_files/pub3/moore_andrew_2000_1/moore_andrew_2000_1.pdf).
UAI, 2000.

[3] O. Chubet, P. Parikh, D. R. Sheehy, and S. Sheth.
[Proximity Search in the Greedy Tree](https://donsheehy.net/research/chubet23proximity.pdf).
SOSA, 2023.

[4] S. Arya, D. M. Mount, N. S. Netanyahu,
R. Silverman, and A. Y. Wu.
[An Optimal Algorithm for Approximate Nearest Neighbor Searching in Fixed Dimensions](https://doi.org/10.1145/293347.293348).
Journal of the ACM, 1998.
