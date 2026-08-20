# Mitigation Algorithms

Depending on the skew severity classified, the engine dynamically selects and applies one of the two implemented mitigation algorithms.

## 1. Shuffle Repartition (Moderate Skew)

For moderate data skew, standard repartitioning is performed by introducing a high-entropy key column.

```scala
// Under the hood Spark implementation
def mitigateModerateSkew(df: DataFrame, skewKeys: Seq[String]): DataFrame = {
  df.repartition(df.col(skewKeys.head))
}
```

This forces Spark to invoke a new Shuffle stage and redistribute data uniformly.

## 2. Dynamic Salting (Severe Skew)

For severe skew where a single key holds >60% of data, standard repartitioning fails since identical keys must stay in the same partition. To solve this, the engine uses **Dynamic Salting**.

### Concept & Math

1. An extra column containing a random integer ("salt") from range $[0, N-1]$ is appended to the skewed key of the left dataset.
2. The right dataset (e.g., lookup table) is replicated $N$ times (replicated join keys with all possible salt values).
3. The join is executed on the salted keys, allowing the skewed key data to process in parallel across $N$ executors.

$$K_{salted} = K \oplus \text{random}(0, N-1)$$