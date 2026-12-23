---
title: Diabetes classification in Azure
importance: 2
category: Machine learning operations
art: cloud
description: I used GitHub Actions to automate training and compared two logistic regression runs in Azure Machine Learning.
---
## What changed after retraining?

I adapted a [Microsoft Learn lab](https://github.com/MicrosoftLearning/mslearn-mlops) and configured development and production data assets. When a compute quota blocked training, I switched to an available machine size. Each run used a fixed 70/30 train-test split.

![GitHub Actions showing two training jobs and an endpoint deployment](/assets/img/workflows.webp)

| Regularization setting | Accuracy | ROC AUC |
| --- | --- | --- |
| 0.1 | 77.4% | 0.8483 |
| 1.0 | 77.3% | 0.8480 |

The two settings produced nearly identical scores on this split. That comparison alone gives little reason to prefer one for new data.

## What I would change

I tested the lab’s supplied model on a cloud endpoint using two synthetic records. In a future version, I would register the trained model and deploy its exact version so the deployed artifact can be traced to its evaluation. This exercise was for learning only.

[View the project on GitHub](https://github.com/mingislight/MLOps)
