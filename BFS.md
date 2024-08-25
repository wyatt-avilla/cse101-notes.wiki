# Preamble

For help in visualising _how_ BFS works, check out [VisuAlgo](https://visualgo.net/en/dfsbfs)!

# Validating a Produced Path

Depending on your implementation, the presence of duplicate movies might give
you problems. Writing a helper script to parse and validate the output of
`sixdegrees` might be helpful. A particular line of the output file should look
like: `a_1 -(m_1)- a_2 -(m_2)- a_3 -(m_3)- a_4`, where `a` indicates an actor
and `m` indicates a movie.

For a particular section of a path to be valid, the two actor names, and the
movie that connects them _have_ to appear on the same line of
`cleaned_movielist.txt`. Checking for the presence of all 3 on the same line
guarantees that you're not accidentally connecting actors that happen to be
starring in different movies with the same name.

## Example of Output File Parsing

Running the following:

```python
output_file_line: str = "a_1 -(m_1)- a_2 -(m_2)- a_3 -(m_3)- a_4"

tokenized_answer: list[str] = [token.strip("-()") for token in output_file_line.split()]

movie_line_queries: list[str] = [
    tokenized_answer[i : i + 3]
    for i in range(0, len(tokenized_answer) - 2, 2)
]

print(movie_line_queries)
```

outputs:

```txt
[['a_1', 'm_1', 'a_2'], ['a_2', 'm_2', 'a_3'], ['a_3', 'm_3', 'a_4']]
```
