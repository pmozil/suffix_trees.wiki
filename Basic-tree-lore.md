# The rooted tree

## The tree

In graph theory, a tree is a connected acyclic undirected graph. More formally, a tree is a
set of vertices (nodes) and edges that satisfies the following properties:

1. Connectedness: There is a path between any two vertices in the tree. In other words, for
   any pair of vertices in the tree, there exists a sequence of edges that connects them.

1. Acyclicity: There are no cycles in the tree. This means that it is not possible to start
   at a vertex and follow a sequence of edges that eventually returns to the same vertex.

Mathematically, a tree can be represented as a pair (V, E), where V is a set of vertices and
E is a set of edges. The set of vertices represents the nodes of the tree, and the set of
edges represents the connections between the nodes.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/2/24/Tree_graph.svg/270px-Tree_graph.svg.png)

## The rooted tree

The concept of a rooted tree is similar to an ordinary tree, but with the additional notion
of a root node. The root node serves as the starting point for traversing or navigating the
tree structure. From the root, you can move downwards to its child nodes, and from there,
continue exploring the tree by following paths to further child nodes.

The relationship between nodes in a rooted tree is hierarchical, with child nodes stemming
from their parent nodes. Each node represents a distinct element or concept, and the
connections between nodes depict the relationships or dependencies among them.

Rooted trees are widely used in computer science and other fields for representing
hierarchical structures and organizing data. They are utilized in various algorithms and
data structures, such as binary trees, B-trees, and decision trees, to efficiently store,
search, and manipulate data.

**Now that we've defined what a rooted tree is, let's move on to the [[the-prefix-tree]]**
