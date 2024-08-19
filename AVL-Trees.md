# Preamble

When completing this assignment, it is important to know the difference between AVL Trees and standard BSTs. AVL Trees are a variant of BST where:
* __Balancing Is Prioritised__: AVL Trees do not allow for unbalanced trees by ensuring that for any given node, the difference in height between the left and right subtrees is at most 1.
* __Tree is Self Healing__: When a node is inserted or deleted, an AVL Tree will _rotate_ existing nodes around to balance the tree.
* __Searching is Fast__: Unlike other variants of BSTs like Red-Black Trees, AVL Trees prioritise fast searching, making them ideal for use when there are a lot of reads, but not a lot of insertions or deletes.

For more information, consult the relevant [Wikipedia](https://en.wikipedia.org/wiki/AVL_tree) or [GeeksforGeeks](https://www.geeksforgeeks.org/introduction-to-avl-tree/) page on AVL Trees. For more general information on Binary Search Trees, Chapters 12 and 13 of __Introduction To Algorithms__ by Thomas H. Cormen, Charles E. Leiserson, Ronald L. Rivest and Clifford Stein are excellent resources.

# Formulas

## Height
As stated before, it's important to 

```python
def height(n: Node) -> int:
    left_height:  int = n.left.height  if n.left  is not None else -1
    right_height: int = n.right.height if n.right is not None else -1

    return max(left_height, right_height) + 1
```

## Balance Factor


```python
def balance_factor(n: Node) -> int:
    left_height:  int = n.left.height  if n.left  is not None else -1
    right_height: int = n.right.height if n.right is not None else -1

    return right_height - left_height
```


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
