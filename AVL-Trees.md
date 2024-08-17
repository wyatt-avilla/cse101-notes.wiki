# Formulas

## Height

```python
def height(n: Node) -> int:
    left_h:  int = n.left.height if n.left is not None else -1
    right_h: int = n.right.height if n.right is not None else -1

    return max(left_h, right_h) + 1
```

## Balance Factor

```python
def balance_factor(n: Node) -> int:
    left_h:  int = n.left.height if n.left is not None else -1
    right_h: int = n.right.height if n.right is not None else -1

    return right_h - left_h
```
