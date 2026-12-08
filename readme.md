# Experimental Comparison of Ball Trees

## Ball Tree

A ball tree is a hierarchical geometric data structure used for
proximity search in metric spaces, such as nearest neighbor search
and k-nearest neighbor search [1, 3].

The basic idea is to organize data points into groups represented
by bounding balls, rather than considering every point individually
during a search.

Given a center $c$ and a radius $r$, a ball is defined as

$$
B(c,r)=\{x:d(c,x)\leq r\}.
$$

A ball tree is a binary tree in which each node represents a
subset of the dataset and stores a bounding ball containing all
points in that subset.

- The root represents the entire dataset.
- Each internal node represents the union of the point sets
  of its two children.
- The point sets of two sibling nodes are disjoint, although
  their bounding balls may overlap.
- In this project, each leaf represents a single data point
  and has radius zero.

The triangle inequality provides lower and upper bounds on
the distance between a query point $q$ and any point $p$
inside a bounding ball:

$$
\max(0,d(q,c)-r)\leq d(q,p)\leq d(q,c)+r.
$$

These bounds allow search algorithms to determine whether
an entire subtree can be excluded from further exploration.

A ball tree defines how data points are organized hierarchically,
but does not specify a unique construction method.

## Tree Construction

Four ball tree construction methods are considered in this project:
Median Split, Farthest Pivot, TopDown, and Greedy Tree.

| Method | Main idea | Reference |
|---|---|---|
| Median Split | Divide the points into two equally sized groups along a coordinate axis. | [1] |
| Farthest Pivot | Group points according to their distances to two distant pivots. | [2] |
| TopDown | Select a partition by minimizing the estimated total volume of the child balls. | [1] |
| Greedy Tree | Insert points according to an approximate greedy permutation and their predecessor relationships. | [3] |


### Median Split and Farthest Pivot

Median Split and Farthest Pivot share the same recursive
construction procedure. Given a set of points $S$, the center
of its bounding ball is computed as the centroid:

$$
c=\frac{1}{|S|}\sum_{p\in S}p.
$$

The radius is the maximum distance from the center to any
point in the set:

$$
r=\max_{p\in S}d(c,p).
$$

If the set contains only one point, a leaf is created.
Otherwise, the points are divided into two subsets, and
the same construction procedure is recursively applied
to both subsets.

The difference between these two methods lies in how
the partition is determined.

#### Median Split

Median Split is based on the k-d construction algorithm
described by Omohundro [1].

The main idea is to construct the hierarchy by repeatedly
dividing the points into two groups of approximately equal
size.

At each node, the algorithm first identifies the coordinate
dimension along which the points have the largest spread,
measured by the difference between the maximum and minimum
coordinate values.

The points are then partitioned at the median rank along
this dimension. One half forms the left subset, and the
remaining points form the right subset.

The splitting dimension is selected independently for
each subset during recursion.

In this implementation, the bounding ball of each node
is computed directly from its assigned points, rather
than by merging its child balls as in [1].

#### Farthest Pivot

Farthest Pivot follows the metric tree splitting method
described by Moore [2].

Instead of dividing points according to their coordinate
values, this method partitions them according to their
relative distances to two distant representative points,
called pivots.

The first pivot $a$ is chosen as the point farthest from
the centroid of the current point set. The second pivot
$b$ is chosen as the point farthest from $a$.

Each point is assigned to the subset corresponding to its
closer pivot. Points at equal distances are assigned to
the first pivot.

In Euclidean space, the partition corresponds to the
perpendicular bisecting hyperplane between the two distinct
pivots.

Unlike Median Split, this partition does not require the
two subsets to contain the same number of points.

The pivots are used only to determine the partition.
The bounding balls of the two subsets are subsequently
computed from their own centroids and maximum distances.

If the partition produces an empty subset, the points
are divided into two approximately equally sized groups.

### TopDown

The TopDown construction follows the volume-based splitting
method described by Omohundro [1].

Unlike Median Split and Farthest Pivot, which directly
determine a partition using a particular splitting rule,
TopDown evaluates multiple candidate partitions according
to the estimated sizes of the resulting bounding balls.

For each coordinate dimension, the points are sorted
according to their coordinate values. Every possible
nonempty split in this ordering is considered.

To estimate the bounding balls associated with these
candidate partitions, each point is initially treated
as a ball of radius zero.

The algorithm constructs two sequences of bounding balls:

- Prefix balls, obtained by successively merging points
  from left to right.
- Suffix balls, obtained by successively merging points
  from right to left.

For any candidate split, the corresponding prefix and
suffix balls represent the two resulting subsets.

Since the volume of a ball in $D$ dimensions is proportional
to its radius raised to the power $D$, the cost of a candidate
partition is defined as

$$
C=r_L^D+r_R^D,
$$

where $r_L$ and $r_R$ are the radii of the two estimated
bounding balls.

The algorithm selects the coordinate dimension and split
position with the lowest cost. If two partitions have
the same cost, the more balanced partition is preferred.

The two subsets are then recursively constructed into
subtrees.

Unlike Median Split and Farthest Pivot, the final bounding
ball of an internal node is computed by merging the
bounding balls of its two children.

#### Ball Merging

Given two balls with centers $c_1$ and $c_2$, and radii
$r_1$ and $r_2$, let $s$ be the distance between their centers.

If one ball contains the other, the containing ball is
returned.

Otherwise, the radius of the merged ball is

$$
r=\frac{s+r_1+r_2}{2}.
$$

The center is located on the line segment connecting
the two original centers:

$$
c=c_1+\frac{r-r_1}{s}(c_2-c_1).
$$

This operation produces the smallest Euclidean ball
containing both input balls.

Thus, the TopDown method determines the tree structure
from top to bottom, while the final bounding balls are
computed from bottom to top.

### Greedy Tree

The Greedy Tree was introduced by Chubet et al. [3].

The main difference between the Greedy Tree and the previous
three construction methods is how the hierarchical
relationship between points is established.

Rather than independently selecting a partition for each
subset, the Greedy Tree first constructs an ordering of
the entire dataset and associates each point with a
previously selected point, called its predecessor.

#### Greedy Permutation

A greedy permutation is obtained through farthest point
sampling.

Starting from an arbitrary initial point, the algorithm
repeatedly selects the unselected point whose distance
to the nearest previously selected point is the largest.

The distance from a point $p$ to the selected point set $S$
is defined as

$$
d(p,S)=\min_{x\in S}d(p,x).
$$

Intuitively, the first few selected points provide a coarse
representation of the dataset, while subsequent points
gradually fill the remaining gaps at finer spatial scales.

#### Approximate Greedy Permutation

In this implementation, an approximate greedy permutation
is constructed using lazy predecessor updates.

Each unselected point $p$ maintains a predecessor $T(p)$
among the previously selected points.

Initially, all unselected points are assigned to the
first selected point.

Whenever a new point $x$ is selected, the predecessor
of an unselected point is updated only if

$$
d(p,x)<\frac{d(p,T(p))}{\alpha}.
$$

Here, $\alpha$ controls how much closer a new point must
be before replacing the current predecessor.

The next point is selected as the unselected point with
the largest distance to its assigned predecessor.

The parameter $\alpha$ is set to 1.5 in this project.

This process produces both an approximate greedy permutation
and a predecessor mapping.

#### Incremental Construction

Once the permutation and predecessor mapping have been
computed, the tree is constructed incrementally.

Initially, the tree consists of a single leaf centered
at the first selected point.

The remaining points are inserted in the order specified
by the permutation.

Suppose that a new point $b$ has predecessor $a$.
The algorithm finds the current leaf centered at $a$
and converts it into an internal node with two children:

- The left child is centered at $a$.
- The right child is centered at $b$.

The original node retains its center $a$.

After inserting $b$, the radius of the new internal node
and each of its ancestors is updated to include $b$:

$$
r_v=\max(r_v,d(c_v,b)).
$$

This procedure continues until all points have been inserted.

The final hierarchy is therefore determined by the
predecessor relationships established during the greedy
permutation.

Unlike the previous construction methods, every node
in the Greedy Tree is centered at an original data point,
and every internal node shares its center with its
left child.

These structural properties are used by the Greedy-specific
search algorithms.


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

## Experimental Results

### Construction Time

![Construction time](results/build_time.png)

Median Split and Farthest Pivot have the lowest construction
costs. Greedy Tree requires more construction time, while
TopDown is considerably more expensive and its construction
time increases rapidly with the dataset size.

### Exact NN Search

![Exact NN](results/nn_time.png)

Median Split achieves the lowest query time across the tested
dataset sizes. Greedy Tree and Farthest Pivot show similar
performance, while the query time of TopDown increases
substantially as the dataset grows.

### Exact kNN Search

![Exact kNN](results/knn_vs_k.png)

The query time increases with $k$ for all four construction
methods. Median Split remains the fastest, followed by
Farthest Pivot, Greedy Tree, and TopDown.

### Effect of Dimensionality

![NN versus dimension](results/nn_vs_dimension.png)

The query time increases with dimensionality for all four
methods. Median Split performs best in dimensions 2 and 5,
whereas Greedy Tree achieves the lowest query time in
dimension 10.

### Effect of Data Distribution

![NN versus distribution](results/nn_vs_distribution.png)

Median Split performs best on uniform data, whereas TopDown
performs best on clustered data. Farthest Pivot and Greedy
Tree exhibit relatively stable query times across both
distributions.

### Generic ANN

![ANN versus epsilon](results/ann_vs_epsilon.png)

The query time generally decreases as the approximation
parameter $\varepsilon$ increases. Median Split remains
the fastest method, while TopDown shows relatively little
improvement.

### Generic AkNN

![AkNN versus epsilon](results/aknn_vs_epsilon.png)

Similarly, increasing $\varepsilon$ reduces the AkNN query
time for all four methods. The relative performance of the
construction methods remains unchanged.

### Generic vs. Greedy-Specific Search

![Generic versus specialized](results/greedy_generic_vs_specialized.png)

The specialized ANN is slightly faster than the generic ANN.
However, the specialized AkNN is consistently slower than
its generic counterpart, despite its use of the Greedy Tree
structure.

### Distance Computations

![Distance computations](results/greedy_distance_computations.png)

Both Greedy-specific search algorithms require substantially
fewer distance computations than their generic counterparts.
This is consistent with the reuse of center distances between
parent nodes and their left children.

However, fewer distance computations do not necessarily
result in shorter query times, as observed for the
specialized AkNN.

### Approximation Quality

![AkNN accuracy](results/aknn_accuracy.png)

The mean approximation distance ratio increases with
$\varepsilon$ for all methods but remains below the
theoretical bound of $1+\varepsilon$.

The specialized Greedy AkNN consistently achieves the lowest
mean distance ratio, returning results closer to the exact
solution in the tested setting.

## Conclusion

The experiments show that the relative performance of ball
trees depends on the construction method, dimensionality,
data distribution, and search strategy.

Median Split performs particularly well on low-dimensional
uniform data, while Greedy Tree remains competitive and
achieves the lowest exact NN query time in the tested
ten-dimensional uniform setting.

The Greedy-specific search algorithms substantially reduce
the number of distance computations. However, this reduction
does not necessarily translate into faster query times,
particularly for the simplified Greedy AkNN.

## Build and Run

Open `experiments.ipynb` in Jupyter Notebook and run all cells
in order. The notebook automatically compiles the C++ code,
runs the experiments, and generates the results and plots.

A C++17 compiler (g++) and the required Python packages
(pandas and matplotlib) must be installed.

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

The markdown file is also assisted by chatGPT 6.0.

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
