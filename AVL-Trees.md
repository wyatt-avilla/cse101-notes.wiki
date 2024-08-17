# Formulas

## Height

Treat this as a recursive definition as opposed to an actual function to use.
As it stands, height is calculated recursively. Ideally, you should store
subtree height in each node.

```python
def height(n: Node) -> int:
    if Node is None:
        return -1
    else:
        return max(height(n.left), height(n.right)) + 1
```

## Balance Factor

```python
def balance_factor(n: Node) -> int:
    return n.right.height - n.left.height
```
