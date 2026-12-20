# 2026-11-08 · Crop yield and disaster tweets

## Crop yield

- [Baseline notebook](main.ipynb) scales tabular features and trains a CatBoost regressor to predict yield.
- [Validated solution](solution.ipynb) evaluates regression models on shared folds, selects a single model or an out-of-fold blend, and checks the chosen approach on a held-out audit set before refitting.

**Dataset** — The notebooks use `train.csv`, `test.csv`, and `sample_submission.csv` from the lesson archive `algolymp-contest-1(1).zip`. The archive filename points to the [Algolymp Contest 1 data page on Kaggle](https://www.kaggle.com/competitions/algolymp-contest-1/data), whose public availability could not be verified. [Kaggle's Wild Blueberry Yield dataset](https://www.kaggle.com/competitions/playground-series-s3e14/data) is a related source. Use the original lesson archive to reproduce the notebook results.

## Disaster tweets

[Disaster Tweets](disaster-tweets/) compares logistic regression over TF-IDF and token counts. [Kaggle dataset](https://www.kaggle.com/competitions/nlp-getting-started/data).
