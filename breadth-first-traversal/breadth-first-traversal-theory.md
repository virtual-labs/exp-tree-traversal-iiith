### Basics of BFT
<iframe src="https://www.youtube.com/embed/0a7NuPDgi-w" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>

### Definition

In Breadth First Traversal also called as Level Order Traversal of the tree, we traverse the tree in a **breadth first** manner. This means that nodes are traversed level-by-level in the tree from left to right.

### Algorithm

Breadth First Traversal uses a **queue** (First In, First Out) to remember the nodes that still have to be visited. Because the children of a node are added to the back of the queue, all nodes of one level are visited before any node of the next level.

1. Create an empty queue.
2. If root is NULL

   - Done

3. **ENQUEUE** the root into the queue.
4. While the queue is not empty:

   - **DEQUEUE** a tree node from the front of the queue (let's call it current_node).
   - **Print** current_node.
   - If current_node has a left child, **ENQUEUE** the left child.
   - If current_node has a right child, **ENQUEUE** the right child.

5. Done

### Pictorial Representation of Breadth First Traversal
<img src="images/bfs.jpeg"/>

For the tree shown above, the nodes are printed in the order 5, 2, 3, 4, 7, 11, 10.
