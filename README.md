# Heart Disease Prediction Using Machine Learning

A comprehensive machine learning project that predicts heart disease using various classification algorithms on the Cleveland Heart Disease dataset.

## Dataset

**Source**: [Heart Disease Cleveland Dataset on Kaggle](https://www.kaggle.com/datasets/ritwikb3/heart-disease-cleveland)

The dataset contains 303 patient records with 14 features including:
- Age, sex, chest pain type (cp)
- Resting blood pressure (trtbps), cholesterol (chol)
- Maximum heart rate achieved (thalachh)
- Exercise induced angina (exng)
- ST depression induced by exercise (oldpeak)
- And other cardiac indicators

**Target variable**: Binary classification (0 = No Disease, 1 = Disease)

## Features

- **Data Exploration**: Comprehensive EDA with visualizations
- **Data Preprocessing**: Feature scaling and train/test split
- **Multiple Models**: Comparison of 6 different algorithms:
  - Logistic Regression
  - Decision Tree
  - Random Forest
  - Support Vector Machine (SVM)
  - K-Nearest Neighbors (KNN)
  - Naive Bayes
- **Hyperparameter Tuning**: Grid search for SVM and KNN
- **Model Evaluation**: Confusion matrices, classification reports, cross-validation
- **Feature Importance Analysis**: Identification of key predictors

## Requirements

```bash
pandas
numpy
matplotlib
seaborn
scikit-learn
```

## Results

| Model | Test Accuracy |
|-------|---------------|
| **Random Forest** | **83.61%** |
| Naive Bayes | 81.97% |
| Logistic Regression | 80.33% |
| SVM | 78.69% |
| KNN | 78.69% |
| Decision Tree | 70.49% |

**Best Model**: Random Forest with 83.61% accuracy and cross-validation score of 83.09%

## Key Findings

**Most Important Features** (Random Forest):
1. Chest pain type (cp) - 15.7%
2. Maximum heart rate achieved (thalachh) - 11.7%
3. ST depression (oldpeak) - 11.3%
4. Thalassemia (thall) - 10.7%
5. Cholesterol (chol) - 8.7%

## Usage

1. Ensure `heart.csv` dataset is in the project directory
2. Run the Jupyter notebook `Heart_Disease_Prediction.ipynb`
3. The notebook will automatically:
   - Load and explore the data
   - Train all models
   - Display performance comparisons
   - Show feature importance analysis

## File Structure

```
├── heart.csv                       # Dataset
├── Heart_Disease_Prediction.ipynb  # Main notebook
├── README.md                       # Project documentation
└── requirements.txt                # Dependencies
```

## Model Performance

The Random Forest model achieved the best performance with:
- **Test Accuracy**: 83.61%
- **Precision**: 95% (No Disease), 78% (Disease)
- **Recall**: 68% (No Disease), 97% (Disease)
- **Low Overfitting**: Only 16.39% difference between train/test accuracy