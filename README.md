# Heart Disease Prediction using Decision Tree

## Overview

This project focuses on predicting the presence of heart disease using a Decision Tree Classifier. The model is developed using Python and Scikit-learn, with data preprocessing, model training, hyperparameter optimization, and performance evaluation.

## Dataset

The project uses the **Cleveland Heart Disease Dataset** from the UCI Machine Learning Repository.

- Dataset file: `processed.cleveland.data`
- Target variable: Heart Disease
- Binary classification:
  - `0` – No Heart Disease
  - `1` – Presence of Heart Disease

**Dataset Source:** [UCI Machine Learning Repository – Heart Disease](https://archive.ics.uci.edu/dataset/45/heart+disease)

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Data Preprocessing

The following preprocessing steps were performed:

- Handling missing values by removing incomplete rows.
- Converting the target variable into a binary classification format.
- Applying One-Hot Encoding to categorical features.
- Splitting the dataset into training and testing sets.

## Model Development

A Decision Tree Classifier was implemented using Scikit-learn.

### Cost Complexity Pruning

To reduce model complexity and help prevent overfitting, Cost Complexity Pruning was applied.

The optimal `ccp_alpha` value was selected using:

- `cost_complexity_pruning_path()`
- Cross-validation (5-fold)
- Accuracy comparison across different alpha values.

## Model Evaluation

The model was evaluated using the following classification metrics:

| Metric | Score |
|---|---:|
| Accuracy | 82.67% |
| Precision (Weighted) | 83.04% |
| Recall (Weighted) | 82.67% |
| F1-score (Weighted) | 82.72% |

### Classification Report

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| 0 | 0.87 | 0.81 | 0.84 |
| 1 | 0.78 | 0.85 | 0.81 |

The model achieved an overall accuracy of **82.67%** on the test dataset.

A Confusion Matrix was also used to examine the model's classification performance.

## Project Structure

```text
Heart-Disease-Prediction/
│
├── Heart_disese_prediction.ipynb
├── processed.cleveland.data
└── README.md
```

## How to Run

1. **Clone this repository:**

```bash
git clone https://github.com/Dulsaraabeybandara/Heart_Disease_Classification.git
```

2. **Navigate to the project directory:**

```bash
cd Heart_Disease_Classification
```

3. **Install the required libraries:**

```bash
pip install numpy pandas matplotlib scikit-learn
```

4. **Launch Jupyter Notebook:**

```bash
jupyter notebook
```

5. **Open and run the notebook:**

Open `Heart_Disease_Prediction.ipynb` and run the cells sequentially.
