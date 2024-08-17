# Formulas

## Height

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
