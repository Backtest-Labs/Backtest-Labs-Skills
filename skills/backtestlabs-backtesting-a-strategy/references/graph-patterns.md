# Graph patterns

For a complete strategy with the same nodes, use `search_hub` with `nodes`, then `get_hub_strategy`.

| Pattern | How it connects |
|---|---|
| Entry and exit | A signal to Buy and another to Sell. An indicator used for both is two nodes, one for each direction. |
| Several conditions at once | Their signals into And. |
| Several ways to exit | Their signals into Or, then Sell. |
| More than two signals | A second And or Or, since each takes two. |
| One output to two inputs | A Split between them. |
| Comparing two values | Both into a node that compares, and its signal onward. |
