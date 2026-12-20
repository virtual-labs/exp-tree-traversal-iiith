### Introduction

Recursive depth first traversal of a binary tree uses program stack or recursive stack while computing traversal. Thus, we can compute dft using stack or recursive stack.
### Iterative Inorder


**Algorithm**

1. Create a stack.
2. While root is not NULL:

   - **PUSH** the root into the stack.
   - Set root to its left child.

3. If root is NULL and stack is empty

   - Done

4. Else **POP** a tree node from the top of the stack (let's call it popped_node).

   - Set root = popped_node
   - **Print** the root and set it to its right child.
   - **Goto step 2**

### Pictorial Representation of Iterative Inorder
<img src="images/inorder-dfs.jpeg"/>

### Iterative Preorder

**Algorithm**

1. Create a stack.
2. While root is not NULL:

   - **PRINT** the root.
   - **PUSH** the root into the stack.
   - Set root to its left child.

3. If root is NULL and stack is empty

   - Done

4. Else POP a tree node from the top of the stack (let's call it popped_node).

   - Set root = popped_node
   - Set root to its right child.
   - **Goto step 2**

### Pictorial Representation of Preorder Traversal
<img src="images/preorder-dfs.jpeg"/>

### Iterative Postorder

**Approach**

   - We have seen how we do inorder and preorder traversals without recursion using Stack, But post order traversal will be different and slightly more complex than other two. Reason is post order is non-tail recursive ( The statements execute after the recursive call).
   - If you observe here, postorder traversal (Left-Subtree => Right-Subtree => Root) is the reverse of a modified preorder traversal that visits Root => Right-Subtree => Left-Subtree.
   - So the idea is to follow the same technique as preorder traversal, but visit the right subtree before the left subtree, and instead of printing each node, push it to another Stack so that the nodes come out in reverse order (LIFO).
   - At the end just pop all the items from the second Stack and print it.

**Try to implement iterative post order traversal yourself!**

### Time and Space Complexity

   - **Time complexity:** O(n) for all three iterative traversals, where n is the number of nodes, because each node is pushed onto and popped from a stack a constant number of times.
   - **Space complexity:** O(h) for iterative inorder and preorder, where h is the height of the tree, because the stack holds at most the nodes on one path from the root. The two-stack postorder approach needs O(n) space, because the second stack holds all n nodes.
   - In the worst case (a skewed tree), h = n, so the stack needs O(n) space. For a balanced tree, h = log n.
