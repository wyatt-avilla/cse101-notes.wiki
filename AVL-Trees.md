# Preamble

When completing this assignment, it is important to know the difference between AVL Trees and standard BSTs. AVL Trees are a variant of BST where:
* __Balancing Is Prioritised__: AVL Trees do not allow for unbalanced trees by ensuring that for any given node, the difference in height between the left and right subtrees is at most 1.
* __Tree is Self Healing__: When a node is inserted or deleted, an AVL Tree will _rotate_ existing nodes around to balance the tree.
* __Searching is Fast__: Unlike other variants of BSTs like Red-Black Trees, AVL Trees prioritise fast searching, making them ideal for use when there are a lot of reads, but not a lot of insertions or deletes.

For more information, consult the relevant [Wikipedia](https://en.wikipedia.org/wiki/AVL_tree) or [GeeksforGeeks](https://www.geeksforgeeks.org/introduction-to-avl-tree/) page on AVL Trees. For more general information on Binary Search Trees, Chapters 12 and 13 of __Introduction To Algorithms__ by Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest and Clifford Stein are excellent resources.

If you're struggling to visualise how an AVL Tree should work with smaller data sets, try out [VisuAlgo](https://visualgo.net/en/bst). Keep in mind, this visualisation only works with integers, not strings. This distinction is important and will be covered in...

## Common Errors

* Miss-understanding string comparison
  * It should be noted that for the strings `b`, `ba` and `c`, `c > ba > b`
  * This can be confusing when debugging an AVL tree, if you have tree such that `"2"` is the root and `"1"` is its left child, when inserting `"10"`, it will become the right child of `"1"`
* (CRITICAL ERROR) Calculating height wrong
  * Calculating balance in an AVL tree MUST be accurate in order to know when to rotate properly, consider the following:
  * 0-Indexing Height: While this is convention, when 0-indexing, you may end up in a situation where, even though a node has children, its height is mistakenly calculated as 0. This is mostly an issue when attempting to store height instead of calculating it when needed.

# Height
When balancing an AVL tree, you will need to keep track of the height of a node to determine Balance Factor. We'll discuss why this is so important shortly.


```python
def height(n: Node) -> int:
    left_height:  int = height(n.left)  + 1 if n.left  is not None else 0
    right_height: int = height(n.right) + 1 if n.right is not None else 0

    return max(left_height, right_height)
```

# Balance Factor

For an AVL tree, calculating balance is how you determine when you need to rotate your 
```python
def balance_factor(n: Node) -> int:
    left_height:  int = n.left.height  + 1 if n.left  is not None else 0
    right_height: int = n.right.height + 1 if n.right is not None else 0

    return right_height - left_height
```

# Rotates
todo


# Useful Techniques
There are a couple of functions and techniques that can be leveraged to make your implementation cleaner and easier.

## Traversals
When working with Binary Search Trees, traversing a tree can be extremely helpful depending on what you're trying to do. There are 4 commonly used traversal methods which all have different use cases. Remember the difference between _Traversing_ and _Visiting_ a node. The first three traversal methods are recursive and will traverse in the same order, the only difference is _when_ they visit a node.

To illustrate how each traversal works, we will be referring this following figure.
```
       A
      / \
     B   C
    / \
   D   E
```
For more reading on any of the following topics, check out the relevant GeeksforGeeks articles on [In-Order](https://www.geeksforgeeks.org/inorder-traversal-of-binary-tree/), [Pre-Order](https://www.geeksforgeeks.org/preorder-traversal-of-binary-tree/), [Post-Order](https://www.geeksforgeeks.org/postorder-traversal-of-binary-tree/) and [Level-Order](https://www.geeksforgeeks.org/level-order-tree-traversal/).

### In-Order Traversal
In-Order traversal makes use of the BST property that all BSTs are sorted Smallest to Largest. In-Order first traverses to the left-most node in a given tree, then visit it, and then will return to its parent node and visit it, and then finally begin to traverse the right sub-tree. This process continues until all nodes are visited. Use this traversal method when you want a sorted representation of your tree. If applied to the above figure, In-Order will visit in the following sequence: __D, B, E, A, C__

```python
def inOrder(n: Node):
  if node is None:
    return

  preOrder(node.left)
  visit(node)
  preOrder(node.right)
```

### Pre-Order Traversal
For any tree, Pre-Order traversal will visit the root, then its left, then right subtrees. Like in all other traversal methods, Pre-Order is applied recursively to its subtrees. Pre-Order is best used for producing deep copies and tree-serialization. For the above figure, Pre-Order would visit in: __A, B, D, E, C__ order.

```python
def preOrder(n: Node):
  if node is None:
    return

  visit(node)
  preOrder(node.left)
  preOrder(node.right)
```

### Post-Order Traversal
Post-Order traversal visits from the bottom up. It first traverses to the roots of a tree, and will then visit a node when there are no children. For the above figure, the visiting order would be: __D, E, B, C, A__. Post-Order is best used for deletion and cleanup, because nodes can safely be deleted in visiting order.

```python
def postOrder(n: Node):
  if node is None:
    return

  postOrder(node.left)
  postOrder(node.right)
  visit(node)
```

### Level-Order Traversal
Level-Order Traversal, better known as ___Breadth First Search___ is a traversal method characterised by visiting based on the level of a node. It is notable for being a non-recursive traversal method, you'll want a queue when implementing this one. Level-Order traversal is best used when you need the shortest path to the root from any node or need to perform operations at each level of a tree. Because we have not yet covered BFS, we won't elaborate much on Level-Order traversal, but it is important that you know of it and when to use it.

### Functional Programming
When implementation any of the traversal methods, from the onset it may seem exhausting with how many times you'll have to write these functions to adapt them to any particular use case you may have. And it is... with Object-Oriented Design. These traversal methods are prime real-estate for ___Function callbacks___. If you've ever programmed in JavaScript, you're likely familiar with them. For those of us who are lucky enough to not have been bestowed that honor, to put it simply, callbacks are functions as arguments. Using a callback, you can write generic traversal code, and then inject tailored code to be executed. It should be noted that callbacks, while extremely useful, are very dangerous. Callback Hell, Overhead, Debugging Complexity, Inversion of Control, Asynchronous Complexity and a loss of context can make working with them risky business.

Many Object-Oriented languages have Functional Programming libraries that let us laymen, simpletons, plebians, peons, louts or whatever classist insult you wish to use, harness this power. Since C++11, C++ has the [__Functional Library__](https://en.cppreference.com/w/cpp/header/functional), which can be imported with `#include <functional>`.

## Subtree Size

If you want to cut down on operations during your range functions, you can take advantage of the inherent properties of a BST to skip a lot of work. The big idea here is to cache how many nodes are in a given subtree, this size should include the root node itself. Ok, so how is this helpful? Let's say you're taking a range between `10` and `30`, when moving from the `25` node, you come across the node `15`. Because we know that for any given node, everything to the left of the node is smaller, and everything to right is larger than 15, but less than 25. So, we can safely add the size of the right subtree to our total and move on, no additional probing required.

```cpp
void node::updateSubtreeSize() {
  int lSubsize = (this.left)  ? this.left->subtreeSize  : 0;
  int rSubsize = (this.right) ? this.right->subtreeSize : 0;
  int nSize = lSubsize + rSubsize + 1
  if (nSize != subtreeSize) {
    subtreeSize = nSize;
    if (this.parent != nullptr) {
      this.parent->updateSubtreeSize();
  }
}
```

So what's up with this psuedo, isn't the repeated function call expensive? Yes, ish. It all depends on when we update SubtreeSize. Remember, this is an O(h) function, where h is the height of the tree from that node. Ideally we don't need to call this function very often if we're lazy about updating SubtreeSize. And even then, there's a potential that even when `updateSubtreeSize` gets called, it doesn't have to cascade up because there's no actual change in subtree size. While this does make insertion slightly slower on larger trees, it does greatly speed up our range searches, which is ultimately what we care about, and much slower by nature.
