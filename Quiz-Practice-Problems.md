# Disclaimer

These problems **are not identical** to the quizzes. Certain things like return
types, and struct field names can vary. These should be used as _additional_
practice after completing the given problems in codio. Please be diligent about
checking for differences in problems that may seem similar to ones on the exam.

That being said, these problems can be very useful, as they have test cases to
help you ensure that your solution is correct.

# Quiz 1

# Quiz 2

# Quiz 3

## Lowest Common Ancestor (LCA)

> _"The lowest common ancestor of nodes `A` and `B` is the lowest node in the
> tree that has both `A` and `B` as descendants."_

- [Lowest Common Ancestor (LeetCode)](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/description/)

## Width

> _"Maximum width is defined as the maximum number of nodes at any level."_

- [Maximum Width of Tree (G4G)](https://www.geeksforgeeks.org/problems/maximum-width-of-tree/1)

Make sure you're compiling with C++ and not C!

## Extract Max

### Representing a Complete Binary Tree as an Array

> _"A complete binary tree is a binary tree in which every level, except
> possibly the last, is completely filled, and all nodes in the last level are
> as far left as possible"_

Consider the following complete binary tree:

```txt
       A
      / \
     B   C
    / \
   D   E
```

To represent this tree as an array, start by placing a dummy element at the
first index. Then, insert the nodes into the array following a
[BFS Traversal](AVL-Trees#level-order-traversal).

For the tree above, the resulting array would be `[None, A, B, C, D, E]`.

You can quickly compute the indices of a node's relatives using the following
formulas, where `i` represents the index of the node.

| Relative of Interest | Formula   |
| -------------------- | --------- |
| Parent               | `i // 2`  |
| Left Child           | `2*i`     |
| Right Child          | `2*i + 1` |
