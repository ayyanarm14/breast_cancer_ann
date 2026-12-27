# Project Report: Breast Cancer Classification Using ANN

## 1. Introduction
Breast cancer is one of the most common cancers, and early detection improves the chance of successful treatment. This project uses an Artificial Neural Network to classify tumours as malignant or benign.

## 2. Objective
To build, train and evaluate an ANN that predicts the tumour category for previously unseen data.

## 3. Dataset
The Breast Cancer Wisconsin Diagnostic dataset (`load_breast_cancer()`) has 569 samples and 30 numeric features, with no missing values. It contains 212 malignant (label 0) and 357 benign (label 1) samples. The features are the mean, standard error and worst value of ten nucleus properties, such as radius, texture and area.

## 4. Methodology
1. **Exploration:** viewed the first records, shape, feature names and class counts.
2. **Split:** 80% training (455) and 20% testing (114), stratified, random seed 42.
3. **Scaling:** StandardScaler fitted on training data only, to prevent data leakage.
4. **Training:** 30 epochs, batch size 16, Adam, binary cross-entropy. 20% of training data was held out for validation.
5. **Prediction:** an output of 0.5 or higher is classed as benign, otherwise malignant.

## 5. Model Architecture

| Layer | Neurons | Activation | Parameters |
|---|---|---|---|
| Input | 30 | – | 0 |
| Hidden 1 | 16 | ReLU | 496 |
| Hidden 2 | 8 | ReLU | 136 |
| Output | 1 | Sigmoid | 9 |
| **Total** | | | **641** |

## 6. Results
Training accuracy was 99.12% and test accuracy was 94.74%, with a test loss of 0.0958.

| Class | Precision | Recall | F1-score | Samples |
|---|---|---|---|---|
| Malignant | 89.13% | 97.62% | 93.18% | 42 |
| Benign | 98.53% | 93.06% | 95.71% | 72 |

![Confusion matrix](confusion_matrix.png)

![Training and validation accuracy](training_accuracy.png)

## 7. Discussion
The model made 6 errors on 114 test samples. It missed 1 malignant tumour and wrongly flagged 5 benign tumours as malignant. Training and validation accuracy ended close together, so there is no clear sign of overfitting. Test accuracy was somewhat lower, which may partly reflect the small size of these sets.

## 8. Limitations and Future Work
The dataset is small and the results come from a single train-test split. Future work could use cross-validation, early stopping, hyperparameter tuning and comparison with other models such as logistic regression.

## 9. Conclusion
A small neural network with two hidden layers classified breast tumours with 94.74% test accuracy and detected 41 of 42 malignant cases. The project shows how data preprocessing, feature scaling and proper evaluation contribute to a classification model. The results are promising for a learning project, but the model is not validated for clinical use.
