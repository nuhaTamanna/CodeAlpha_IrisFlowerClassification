# Iris Flower Classification

## Project Overview

This project focuses on classifying Iris flowers into one of three species based on their sepal and petal measurements.

The three Iris species in the dataset are:

- Iris-setosa
- Iris-versicolor
- Iris-virginica

Three machine learning classification algorithms were trained and evaluated:

- Logistic Regression
- Decision Tree
- Random Forest

The models were evaluated using test data, accuracy, classification reports, and confusion matrices. The final model was selected based on the comparison of the model results.

## Dataset

The dataset used for this project is the **Iris Flower Dataset** downloaded from Kaggle.

**Dataset Source:** https://www.kaggle.com/datasets/saurabh00007/iriscsv

The original dataset contains measurements of Iris flowers and their corresponding species.

### Features

The following four measurements are used as input features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

The `Id` column was removed because it does not provide useful information for predicting the flower species.

### Target

The target variable is:

- `Species`

The dataset contains three classes:

- `Iris-setosa`
- `Iris-versicolor`
- `Iris-virginica`

After removing duplicate records during preprocessing, the dataset contains **147 records**.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Project Workflow

The project follows these steps:

1. Load the dataset
2. Inspect and clean the data
3. Remove unnecessary columns
4. Check for missing values and duplicates
5. Perform Exploratory Data Analysis (EDA)
6. Prepare features and target variables
7. Encode the target labels
8. Split the data into training and testing sets
9. Train multiple machine learning models
10. Evaluate model performance
11. Compare model accuracies
12. Select the final model
13. Test the model with a new flower
14. Save and verify the trained model


## Exploratory Data Analysis

Exploratory Data Analysis was performed to understand the distribution of the dataset and relationships between the flower measurements.

### Species Distribution

The dataset remains relatively balanced across the three Iris species after duplicate removal, with 48–50 samples per class.

![Species Distribution](images/species_distribution.png)

### Feature Distribution

The distributions of sepal length, sepal width, petal length, and petal width were analyzed using histograms.

![Feature Distribution](images/feature_distribution.png)

### Pair Plot

A pair plot was used to examine relationships between the numerical features and the separation of the three Iris species.

![Pair Plot](images/pair_plot.png)

### Correlation Heatmap

A correlation heatmap was used to understand the relationships between the numerical features.

![Correlation Heatmap](images/correlation_heatmap.png)


## Machine Learning Models

Three classification algorithms were trained and evaluated on the Iris dataset.

### 1. Logistic Regression

Logistic Regression was used as a baseline classification model.

**Test Accuracy: 96.67%**

### 2. Decision Tree

A Decision Tree classifier was trained to classify the Iris species based on the flower measurements.

**Test Accuracy: 93.33%**

### 3. Random Forest

A Random Forest classifier was trained using multiple decision trees to improve classification performance.

**Test Accuracy: 96.67%**

## Model Comparison

The three models were compared based on their test-set accuracy.

| Model | Accuracy |
|---|---:|
| Logistic Regression | 96.67% |
| Decision Tree | 93.33% |
| Random Forest | 96.67% |

### Accuracy Comparison

![Model Accuracy Comparison](images/model_comparison.png)

Logistic Regression and Random Forest achieved the highest accuracy of **96.67%**. Decision Tree achieved **93.33%**.

Since Logistic Regression achieved the same accuracy as Random Forest with a simpler model structure, Logistic Regression was selected as the final model.

## Confusion Matrices

### Logistic Regression

![Logistic Regression Confusion Matrix](images/confusion_matrix_logistic.png)

### Decision Tree

![Decision Tree Confusion Matrix](images/confusion_matrix_decision_tree.png)

### Random Forest

![Random Forest Confusion Matrix](images/confusion_matrix_random_forest.png)


## Sample Prediction

A new Iris flower was tested using the three trained models with the following measurements:

- Sepal Length: 5.1 cm
- Sepal Width: 3.5 cm
- Petal Length: 1.4 cm
- Petal Width: 0.2 cm

All three models predicted:

**Iris-setosa**

## Saved Model

The final Logistic Regression model was saved using Joblib.

The project also saves the label encoder used to convert the encoded predictions back into the original Iris species names.

Saved files:

```text
models/
├── iris_model.pkl
└── label_encoder.pkl
```

## Conclusion

The Iris Flower Classification project successfully demonstrated the complete machine learning workflow, from data preprocessing and exploratory data analysis to model training, evaluation, comparison, and prediction.

Three classification models were evaluated:

- Logistic Regression — 96.67% accuracy
- Decision Tree — 93.33% accuracy
- Random Forest — 96.67% accuracy

Logistic Regression and Random Forest achieved the highest test accuracy of **96.67%**. Since Logistic Regression achieved the same accuracy as Random Forest with a simpler model structure, Logistic Regression was selected as the final model.

The final saved model was successfully loaded and verified, and it correctly predicted the sample flower as **Iris-setosa**.




## How to Run

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
cd CodeAlpha_IrisFlowerClassification
```

### 2. Create and Activate a Virtual Environment

Create the virtual environment:

```bash
python3 -m venv venv
```

Activate it on macOS/Linux:

```bash
source venv/bin/activate
```

### 3. Install the Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Open and Run the Jupyter Notebook

Open the following notebook:

```text
notebook/Iris_Flower_Classification.ipynb
```

Run the notebook cells from beginning to end.




## Project Structure

```text
CodeAlpha_IrisFlowerClassification/
│
├── dataset/
│   └── Iris.csv
│
├── images/
│   ├── species_distribution.png
│   ├── feature_distribution.png
│   ├── pair_plot.png
│   ├── correlation_heatmap.png
│   ├── confusion_matrix_logistic.png
│   ├── confusion_matrix_decision_tree.png
│   ├── confusion_matrix_random_forest.png
│   └── model_comparison.png
│
├── models/
│   ├── iris_model.pkl
│   └── label_encoder.pkl
│
├── notebook/
│   └── Iris_Flower_Classification.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
```



## Project Information

**Project:** Iris Flower Classification  
**Internship:** CodeAlpha Data Science Internship  
**Task:** Task 1 — Iris Flower Classification  
**Language:** Python  
**Environment:** VS Code + Jupyter Notebook