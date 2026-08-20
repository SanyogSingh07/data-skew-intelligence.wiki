# Architecture and Core Engine Technical Specs

The Core Engine is built as a set of decoupled phases, initiating from metric collection all the way to mitigation code generation.

## Data Processing Pipeline

```mermaid
graph TD
    A[Spark Stage Metrics Listener] -->|Collect Task Metrics| B[Feature Extractor]
    B -->|Calculate Metrics| C[ML Skew Severity Classifier]
    C -->|Output Severity & Thresholds| D[Mitigation Decider]
    D -->|Repartition Strategy| E[Shuffle Repartition Executor]
    D -->|Salting Strategy| F[Dynamic Salt Key Generator]
```

## Detailed Stage Flow

1. **Stage Metric Gathering:** Installs a custom Spark Listener `SparkSkewListener` tracking executor run times and shuffle read records per partition.
2. **Feature Extraction:** Computes mathematical metrics (max size, median size, coefficient of variation, skew score).
3. **Model Inference:** Passes features to the pre-trained Classifier model.
4. **Action Execution:** Triggers automated DataFrame manipulation depending on the classifier's output.