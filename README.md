# MovieLens Association Rules

Frequent itemset mining and association rules on the
MovieLens ratings dataset with the Apriori algorithm.
In other words, it answers "users who liked this movie also liked...".

## What is inside

- Only positive ratings (≥ 4.0) are kept: 48 580 ratings from 609 users.
- Ratings are converted into a user × movie transaction matrix (609 × 6297).
- Apriori runs with different `min_support` thresholds.
- Association rules are generated and ranked by lift, and the support / confidence / lift distribution is plotted.

## Results

| min_support | Frequent itemsets |
|---|---|
| 0.05 | 33 189 |
| 0.1 | 863 |
| 0.2 | 43 |
| 0.3 | 6 |

- The most frequent pairs combine popular classics such as The Shawshank Redemption, Pulp Fiction and The Silence of the Lambs (support up to 0.28).
- The strongest rules by lift (up to 13.2) connect parts of one franchise, mostly Star Wars episodes V and VI.
- High-lift rules have low support. They fit niche recommendations, while high-support rules fit a general "popular" block.

## Run

```
pip install pandas mlxtend matplotlib seaborn requests
jupyter notebook sample.ipynb
```

The dataset is downloaded automatically on the first run.
