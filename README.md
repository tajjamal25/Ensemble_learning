# Ensemble_learning
# Ensemble Learning for Multiclass Classification

## Project Overview
This project investigates the performance of different optimization algorithms in training neural network models for a multiclass classification task.

The project also applies Soft Voting Ensemble Learning to combine the predictions of multiple models and evaluate whether the ensemble improves classification performance.

## Dataset
The project uses the **Handwritten Digits Dataset** from Scikit-learn.

- Total Samples: 1,797
- Number of Features: 64
- Number of Classes: 10 (Digits 0–9)
- Image Size: 8 × 8 pixels

## Data Preprocessing
- Split the dataset into 80% training and 20% testing.
- Applied Stratified Train-Test Split.
- Used StandardScaler for feature normalization.

## Neural Network Models
Three Multi-Layer Perceptron (MLP) architectures were implemented:

1. Small MLP
2. Deep MLP
3. Wide MLP

## Optimization Algorithms
Five optimization methods were investigated:

1. Batch Gradient Descent
2. Stochastic Gradient Descent (SGD)
3. Mini-Batch Gradient Descent
4. RMSProp
5. Adam

Each optimization method was implemented in a separate notebook.

## Evaluation Metrics
The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Test Loss

Confusion Matrices and Training Loss curves were also generated.

## Ensemble Learning
Soft Voting was applied by averaging the predicted class probabilities of the three trained neural network models.

The class with the highest average probability was selected as the final prediction.

## Results Summary

| Optimization Method | Best Model | Best Accuracy |
|---|---|---:|
| Batch Gradient Descent | Wide MLP | 90.83% |
| SGD | Soft Voting Ensemble | 98.61% |
| Mini-Batch Gradient Descent | Wide MLP | 94.17% |
| RMSProp | Deep MLP / Wide MLP | 96.11% |
| Adam | Wide MLP | 83.33% |

## Conclusion
The experimental results show that the choice of optimization algorithm affects neural network performance.

SGD achieved the highest accuracy of 98.61% using the Soft Voting Ensemble.

The results also demonstrate that combining multiple neural network models can provide competitive classification performance, although the ensemble does not always outperform the best individual model.

## Technologies Used
- Python
- PyTorch
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Kaggle Notebooks
