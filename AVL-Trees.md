# Formulas

## Height

```
fn height(Node* n):
    if node is null:
        return -1
    else:
        return max(node.left.height, node.right.height) + 1
```

## Balance Factor
