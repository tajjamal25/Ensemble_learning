# Ensemble Learning for Multiclass Classification

## Project Overview

This project applies Ensemble Learning techniques to a multiclass classification problem using the Handwritten Digits dataset.

Three independent Multiclass Support Vector Machine (SVM) models are trained using different Bootstrap samples. Five optimization algorithms are implemented and evaluated to study their effect on model performance.

The predictions of the three models are combined using Soft Voting and Majority Voting.

## Dataset

- **Dataset:** Handwritten Digits Dataset
- **Source:** Scikit-learn
- **Number of Samples:** 1,797
- **Number of Features:** 64
- **Number of Classes:** 10 (digits 0–9)

## Optimization Algorithms

Five separate notebooks implement the following optimization algorithms:

1. Batch Gradient Descent (GD)
2. Stochastic Gradient Descent (SGD)
3. Mini-Batch Gradient Descent
4. RMSProp
5. Adam

## Methodology

The project follows these main steps:

1. Dataset Loading
2. Dataset Visualization
3. Data Preprocessing and Standardization
4. Defining Three Independent Multiclass SVM Models
5. Creating Bootstrap Samples
6. Training Models Using Different Optimization Algorithms
7. Model Evaluation
8. Confusion Matrix Analysis
9. Soft Voting Ensemble
10. Majority Voting Ensemble
11. Final Model Comparison

## Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Test Loss

## Ensemble Methods

**Soft Voting:** Combines the output scores of the three models by averaging their class probabilities and selecting the class with the highest average score.

**Majority Voting:** Combines the predicted classes of the three models and selects the most frequently predicted class.

## Results

The best ensemble accuracy achieved in each optimization experiment was:

| Optimization Algorithm | Best Ensemble Method | Accuracy |
|---|---|---:|
| Batch Gradient Descent | Majority Voting | 94.72% |
| Stochastic Gradient Descent | Majority Voting | 96.94% |
| Mini-Batch Gradient Descent | Majority Voting | 98.06% |
| RMSProp | Majority Voting | 98.06% |
| Adam | Soft Voting | 97.50% |

The highest ensemble accuracy was **98.06%**, achieved using Majority Voting with Mini-Batch Gradient Descent and RMSProp.

## Technologies Used

- Python
- PyTorch
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook / Kaggle

## Conclusion

This project demonstrates how different optimization algorithms affect the performance of Multiclass SVM models and how Ensemble Learning can improve classification results.

The experiments show that combining multiple independently trained models using Soft Voting or Majority Voting can achieve better performance than individual models in several experiments.

The highest accuracy achieved was 98.06% using Majority Voting with Mini-Batch Gradient Descent and RMSProp.
