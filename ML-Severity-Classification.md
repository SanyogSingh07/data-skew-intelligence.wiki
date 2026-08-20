# Machine Learning Skew Severity Classification

To avoid executing heavy mitigation steps on slightly skewed partitions, the framework uses a pre-trained ML classifier model to predict skew severity based on runtime task metrics.

## Features Used for Prediction

The model evaluates a vector of features extracted at the end of stage execution:

- **Max/Median Size Ratio:** Measures the scale of partition imbalance.
- **Coefficient of Variation (CV):** Standard deviation divided by the mean size of partitions.
- **Top-1 Concentration:** The percentage of overall stage data stored in the largest partition.
- **Executor Run Time Gini:** Gini coefficient of executor task run times to capture processing skew.

## Model Training & Inference

The default classifier is an **XGBoost Classifier** trained on historical telemetry metrics across different cluster configurations.

The prediction outputs one of three classes:
1. `NORMAL` - No action is taken.
2. `LOW_SKEW` - Triggers shuffling-based repartition.
3. `HIGH_SKEW` - Triggers two-phase salting.

## Configuration Parameters

You can adjust classification thresholds inside the configuration module:

```scala
val engineConfig = SkewEngineConfig()
  .setMLModelPath("hdfs:///models/xgboost_skew_v2.bin")
  .setCustomScoreThreshold(0.65) // Override for HIGH_SKEW if model is disabled
```