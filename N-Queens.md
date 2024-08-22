# Encoding Occupancy Information Efficiently

It's pretty convenient being able to store the row and column occupied by a queen
with a single number each. At first glance, doing the same with the diagonals may
not seem possible, but each actually has a simple formula.

## Positive Diagonal (↗)

A matrix with entries `(row_idx + col_idx)`.

<!-- markdownlint-disable MD013 MD033 -->
<img src="./assets/pos-diag.png" alt="name" width="350"/>
<!-- markdownlint-enable MD013 MD033 -->

## Negative Diagonal (↘)

A matrix with entries `(row_idx - col_idx)`.

<!-- markdownlint-disable MD013 MD033 -->
<img src="./assets/neg-diag.png" alt="name" width="350"/>
<!-- markdownlint-enable MD013 MD033 -->
