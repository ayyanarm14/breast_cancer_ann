# Breast Cancer Classification Using an Artificial Neural Network

An ANN built with TensorFlow that classifies breast tumours as **malignant** or **benign** from 30 cell nucleus measurements (Breast Cancer Wisconsin Diagnostic dataset, from Scikit-learn).

## Results

| Metric | Value |
|---|---|
| Training accuracy | 99.12% |
| Test accuracy | 94.74% |
| Test loss | 0.0958 |
| Recall (malignant) | 97.62% |

## Model

30 inputs → Dense 16 (ReLU) → Dense 8 (ReLU) → Dense 1 (Sigmoid)

Adam optimizer, binary cross-entropy loss, 30 epochs, batch size 16, validation split 20%.

## How to run

```bash
pip install tensorflow numpy pandas matplotlib scikit-learn notebook
jupyter notebook breast_cancer_ann.ipynb
```

You can also upload the notebook to Google Colab.

## Files

- `breast_cancer_ann.ipynb`: source code and outputs
- `REPORT.md`: project report and conclusion
- `confusion_matrix.png`, `training_accuracy.png`: result graphs

*For educational use only, not for medical diagnosis.*
