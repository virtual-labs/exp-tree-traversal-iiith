### Basic Concept of Tree Traversal

<iframe src="https://www.youtube.com/embed/Kdf24GIT3Uk" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>

### What is Tree Traversal?

Traversing a tree means visiting each node in a specified order. Linear data structures such as arrays and linked lists have only one logical way to traverse them, as each node has a single entry and exit point. Since each node in a tree does not have unique entry and exit points, trees can be traversed in different ways.

### Types

There are mainly two types of tree traversals:

1. Depth First Traversal
2. Breadth First Traversal

### Definition

**1. Depth First Traversal**: Depth First Traversal, as the name suggests, is a traversal technique, in which we traverse the tree in a depth first manner. This means that we start from the root node and keep going down the “depth” of the tree until we reach a leaf node (a node having no children) and then traverse back again to the node we started with.

**2. Breadth First Traversal**: Breadth First Traversal, also called level order traversal of the tree, is a traversal technique in which we traverse the tree in a "breadth first" manner. This means that nodes are traversed level-by-level in the tree from left to right.

### Search vs Traversal

**Traversal**: Traversal of a tree involves examining every node in the tree.<br>
**Search**: Search in a graph is an accelerated look-up, which involves visiting nodes in the graph in a systematic manner, and may or may not result in a visit to all nodes.

### Applications of Tree Traversals

- **Inorder traversal:** In a binary search tree, inorder traversal visits the keys in sorted (ascending) order. Applied to an expression tree, it gives the infix form of the expression.
- **Preorder traversal:** Used to copy a tree and to store (serialize) a tree, because each node is visited before its subtrees. Applied to an expression tree, it gives the prefix (Polish) form of the expression.
- **Postorder traversal:** Used to delete or free a tree, because the children of a node are processed before the node itself. Applied to an expression tree, it gives the postfix (Reverse Polish) form of the expression.
- **Breadth First (level order) traversal:** Used when nodes must be processed level by level, for example to print a tree level by level or to find the node closest to the root that satisfies a condition.
- **In compilers:** A compiler represents a program or an expression as a syntax tree. It traverses this tree, mainly in postorder, to evaluate expressions, check types and generate code, because the operands of an operation must be processed before the operation itself.
