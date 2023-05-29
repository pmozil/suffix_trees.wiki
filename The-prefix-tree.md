
## The prefix trie

A prefix tree, also known as a trie (pronounced "try"), is a tree-based data structure that
is primarily used for efficient storage and retrieval of strings or sequences. The name
"trie" is derived from the word "retrieval."

In a prefix tree, each node represents a character or a symbol from the input alphabet. The
tree's structure allows for efficient searching and retrieval of strings by prefix. It is
particularly useful when dealing with large sets of strings, such as dictionaries or word
lists, where common prefixes are shared among multiple strings.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/b/be/Trie_example.svg/375px-Trie_example.svg.png)

Here are some key characteristics of a prefix tree:

- **Node Structure**: Each node in the tree represents a character or symbol. The nodes are
  connected by edges, where each edge represents a transition from one character to the
  next. The edges leaving a node represent all the possible characters that can follow the
  current node.

- **Root Node**: The topmost node in the tree is called the root node. It does not represent
  any character but serves as the entry point to the tree.

- **Path from Root to Leaf**: A path from the root node to a leaf node represents a complete
  string. Each node along the path corresponds to a character in the string.

- **Prefix Property**: The primary advantage of a prefix tree is its ability to efficiently
  handle prefixes. All the strings represented by the tree can be obtained by traversing
  paths from the root node. The common prefixes among multiple strings are shared by their
  respective paths in the tree, minimizing redundancy and enabling efficient prefix-based
  searches. \*The search for a string is thus linear in the length of the string searched,
  and not quadratic in `length of the string * length of the dictionary`

- **Leaf Nodes**: The leaf nodes in the tree indicate the end of a string. They often carry
  additional information associated with the string, such as a frequency count or a value.

Prefix trees are commonly used in various applications, such as autocomplete functionality
in search engines, spell-checking algorithms, IP routing tables, and many more scenarios
where efficient string storage and retrieval are required.

Now, on to building the tree.

### Building a prefix tree

The algorithm in itself is trivial: each node represents a single letter, and thus we can
simply traverse a tree node by node, while also incrementing the index inside the word.
Then, we simply add the missing letters as the children of the last node we found.

here's the pseudocode for that

```rust
struct Node {
    val: char,
    children: [Node],
}

struct PrefixTree {
    root: Node,
}

fn new_tree() -> PrefixTree {
    return PrefixTree(Node{val = "", children = []});
}

fn add_word(tree: PrefixTree, string: word) {
    Node current_node = tree.root;
    int index = 0;
    while exists child of current_node: child.val = word[index]  and idx < word.length{
        currend_node = child;
        idx++;
    }

    while idx < word.length {
        current_node.children.push_back(Node {val = word[idx], children = []});
        current_node = current_node.children.last;
        idx++;
    }
}
```

### A compressed prefix trie

A compressed prefix trie, also known as a compressed trie or a Patricia trie (Practical
Algorithm to Retrieve Information Coded in Alphanumeric), is a space-efficient variation of
a trie data structure used for storing and retrieving strings or keys with associated
values.

In a compressed prefix trie, the primary objective is to reduce the storage space required
by eliminating redundant information and merging common prefixes among the keys. This
compression technique significantly reduces the memory footprint compared to a standard
trie.

A compressed prefix trie would look the same as a common prefix trie, but it's node would look like this:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/ae/Patricia_trie.svg/525px-Patricia_trie.svg.png)

```rust
struct Node {
    val: string,
    children: [Node],
}

```

The easiest way to build a compressed prefix trie would be to just compress a prefix trie.
It would be done as such:

```rust
fn compress_prefix_tree(tree: PrefixTree) {
    uncompressed_nodes = [
        // All nodes that have only one child; 
        // could easily be found by BFS
    ];
    for node in uncompressed_nodes {
        node.val = // string made from concatenating values of the node's children
        // until any child has multiple children; again, a slight modification of BFS
    }
}
```