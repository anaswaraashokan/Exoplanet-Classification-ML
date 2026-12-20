# 🪐 Exoplanet Classification Using Machine Learning

## 📌 Project Overview

This project focuses on classifying Kepler Objects of Interest (KOIs) using Machine Learning algorithms.

The objective is to predict whether an astronomical object is a:

- **CONFIRMED** – A confirmed exoplanet.
- **CANDIDATE** – An object that may be an exoplanet and requires further validation.
- **FALSE POSITIVE** – An object that is not considered a confirmed exoplanet.

This is a multiclass classification problem using astronomical measurements and machine learning techniques.

## 🎯 Project Objectives

- Explore and understand the exoplanet dataset.
- Perform data cleaning and preprocessing.
- Handle missing values and prepare relevant features.
- Apply multiple classification algorithms.
- Compare model performance using evaluation metrics.
- Identify the best-performing classification model.

## 📂 Dataset Description

The dataset contains astronomical measurements of Kepler Objects of Interest.

**Target Variable:** `koi_disposition`

**Target Classes:**
- CONFIRMED
- CANDIDATE
- FALSE POSITIVE

**Dataset Source:** [Add your actual dataset source link here]

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

## ⚙️ Project Workflow

1. Data Loading and Exploration
2. Data Cleaning
3. Missing Value Analysis and Treatment
4. Exploratory Data Analysis (EDA)
5. Feature Selection
6. Categorical Encoding
7. Train-Test Splitting
8. Model Training
9. Model Evaluation
10. Algorithm Performance Comparison

## 🤖 Machine Learning Algorithms

The following algorithms were implemented and evaluated:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Decision Tree Classifier
4. Random Forest Classifier
5. Support Vector Machine (SVM)
6. Gaussian Naive Bayes
7. AdaBoost Classifier
8. Gradient Boosting Classifier
9. XGBoost Classifier

## 📊 Model Performance Comparison

The algorithms were evaluated using accuracy, precision, recall and F1-score.

| Algorithm | Accuracy |
|---|---:|
| XGBoost | 77.94% |
| Gradient Boosting | 77.05% |
| Random Forest | 76.48% |
| SVM | 74.12% |
| AdaBoost | 72.82% |
| Logistic Regression | 71.14% |
| Decision Tree | 66.96% |
| KNN | 66.44% |
| Naive Bayes | 45.95% |

### 🏆 Best Performing Model: XGBoost

- Accuracy: 77.94%
- Precision: 75.05%
- Recall: 74.81%
- F1-score: 74.68%

XGBoost achieved the highest accuracy among the evaluated models in the current experiment.

## 📈 Visualizations

The project includes visualizations such as:

- Target class distribution
- Feature correlation heatmap
- Exploratory data analysis plots
- Model accuracy comparison
- XGBoost confusion matrix

## 📁 Project Structure

```text
Exoplanet-Classification-ML/
│
├── dataset/
│   └── exoplanets.csv
│
├── notebooks/
│   └── exoplanet_classification.ipynb
│
├── visualizations/
│   ├── class_distribution.png
│   ├── correlation_heatmap.png
│   ├── model_accuracy_comparison.png
│   └── xgboost_confusion_matrix.png
│
├── models/
│   └── xgboost_model.pkl
│
├── requirements.txt
├── README.md
└── .gitignore
```

## 🚀 Installation and Usage

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the project folder

```bash
cd Exoplanet-Classification-ML
```

### 3. Install the required libraries

```bash
pip install -r requirements.txt
```

### 4. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook inside the `notebooks` folder and execute the cells.

## 🔮 Future Improvements

- Hyperparameter tuning to improve model performance.
- Feature importance analysis.
- Further evaluation of multiclass classification performance.
- Development of an interactive Streamlit application.
- Deployment of the trained model.

## 👩‍💻 Author

**Anaswara K**

Data Science | Machine Learning | Python

## 📝 Disclaimer

This project classifies Kepler Objects of Interest based on the available dataset. It does not determine whether an exoplanet supports life or is habitable.
