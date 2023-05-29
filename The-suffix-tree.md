
## The suffix tree

A suffix tree is a data structure that is used for efficient storage and retrieval of
strings or sequences based on their suffixes. It is the derivative of a prefix tree (trie),
where suffixes of a string are used as words for the prefix tree.

A suffix tree represents all the suffixes of a given string in a compressed form. It allows
for fast searching, pattern matching, and other operations on strings. Suffix trees are
particularly useful in applications that involve string manipulation, such as string
indexing, string searching, and substring matching.

Here are some key characteristics of a suffix tree:

- **Node Structure**: Each node in the suffix tree represents a substring or a suffix of the
original string. The nodes are connected by edges, where each edge represents a transition
from one character to the next.

- **Path from Root to Leaf**: A path from the root node to a leaf node represents a complete
suffix of the original string. Each node along the path corresponds to a substring or
suffix.

- **Suffix Property**: The primary purpose of a suffix tree is to efficiently handle suffixes. All
the suffixes of the original string can be obtained by traversing paths from the root node.
This property allows for fast suffix-based operations and substring matching.

- **Leaf Nodes**: The leaf nodes in the tree indicate the end of a suffix. They often carry
additional information associated with the suffix, such as its starting position in the
original string.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d2/Suffix_tree_BANANA.svg/375px-Suffix_tree_BANANA.svg.png)

### The construction of a suffix tree

In python, there is no point in using any linear algorithm,
as all of the linear algorithms use pointers to an int, which represents the end of text.
The proper node would look like this:

**A proper suffix tree uses indices, and does not contain the text itself, so as to take up
less space!**

```cpp
struct Node {
    Node *suffix_link,
    Node *children,
    int *suffx_end,
    int suffix_start,
    int remainder_split,
}
```

The construction of a proper suffix trie would look as such:

```cpp
string full_text;
int *end;
Node *active_split = root, *last_new = root;
fn add_suffix(Node *root, int pos) {
    *end = pos;
    int remaining_suffixes = 1;
    while remaining_suffixes > 0 {
        if active_split != root {
            if full_text[pos] == active_split[active_split.remainder_split++] {
                active_split.remainder_split++;
                remaining_suffixes++;
            } else {
                perform the split at index remaindes.
                active_split.end = new int(active_split.remainder_split);
                for child in active_split.children {
                    child.start = active_split.remainder_split;
                }
                active_split.remainder_split = 0;
            }
        }
        else if full_text[pos] == child[0] for any child in root.children {
            new_child  = Node {NULL, root, end, pos, 0};
            if full_text[active_split.end] == text[pos] {
                new_child.suffix_link = active_split;
            }
        }
        }
        else {
            active_split.children.add(
                Node {NULL, root, end, pos, 0}
            )
        }
        remaining_suffixes--;
    }
}
```

**In python, however, this does not work, since no pointers**

