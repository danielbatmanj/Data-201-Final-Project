# Data-201-Final-Project: Banknote authentication Using neural networks

For this project, I selected the Banknote Authentication dataset from the UCI Machine Learning Repository. The dataset contains numerical measurements extracted from images of genuine and counterfeit banknotes. The purpose of this project is to determine whether a neural network can accurately classify banknotes and whether it performs better than logistic regression. This is a binary classification problem because there are two possible outcomes. This prediction is important because identifying counterfeit banknotes can help businesses and financial institutions prevent financial losses.

**Research question:** Can a neural network distinguish between genuine and counterfeit banknotes more accurately than logistic regression?

**Dataset source:** https://archive.ics.uci.edu/dataset/267/banknote+authentication

**Main finding**: Both logistic regression and the final neural network successfully classified all banknotes in the testing dataset, achieving 100% testing accuracy and recall. Although tuning improved the neural network's training accuracy, it did not outperform logistic regression on the testing data. This demonstrates that a more complex model does not necessarily produce better results.

## Results

| Metric | Logistic Regression | Final Neural Network |
|---|---:|---:|
| Training Accuracy | 99.50% | 100% |
| Testing Accuracy | 100% | 100% |
| Testing Recall | 100% | 100% |
| Correct Test Predictions | 270/270 | 270/270 |
| Incorrect Test Predictions | 0 | 0 |
| Accuracy Improvement | Baseline | 0 percentage points |

## Final Neural Network Configuration

| Parameter | Value |
|---|---:|
| Hidden Neurons | 5 |
| Learning Rate | 0.01 |
| Validation Accuracy | 100% |
| Weights | 25 |
| Biases | 6 |
| Total Trainable Parameters | 31 |
