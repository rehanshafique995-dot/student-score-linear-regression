# Student Score Prediction using Linear Regression

A beginner-friendly Machine Learning project that predicts a student's exam score based on study hours using **Linear Regression**.

This project demonstrates the complete basic Machine Learning workflow, including data collection, data analysis, preprocessing, model training, prediction, evaluation, and result visualization.

---

## Project Overview

The purpose of this project is to understand how a simple Linear Regression model learns the relationship between an input feature and a numerical target variable.

In this project:

* **Input Feature:** Study Hours
* **Target Variable:** Exam Score
* **ML Problem Type:** Supervised Learning
* **Model Type:** Regression
* **Algorithm Used:** Linear Regression

The model tries to learn a straight-line relationship between study hours and exam scores.

---

## Problem Statement

Students who study for different numbers of hours usually achieve different exam scores.
The goal of this project is to build a Machine Learning model that predicts the expected exam score of a student based on the number of hours studied.

Example:

```text
If a student studies for 6 hours, what score can the model predict?
```

---

## Dataset

The dataset contains two columns:

| Column  | Description                        |
| ------- | ---------------------------------- |
| `Hours` | Number of hours studied            |
| `Score` | Exam score achieved by the student |

Sample data:

| Hours | Score |
| ----: | ----: |
|   1.5 |    35 |
|   2.0 |    40 |
|   2.5 |    45 |
|   3.0 |    50 |
|   4.0 |    60 |

The dataset is small and beginner-friendly, making it suitable for understanding the basic concept of Linear Regression.

---

## Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Joblib

---

## Project Structure

```text
student-score-linear-regression/
│
├── data/
│   └── student_scores.csv
│
├── notebooks/
│   └── student_score_linear_regression.ipynb
│
├── screenshots/
│   ├── dataset_preview.png
│   ├── scatter_plot.png
│   ├── regression_line.png
│   ├── actual_vs_predicted.png
│   └── evaluation_metrics.png
│
├── models/
│   └── linear_regression_model.pkl
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Machine Learning Workflow

The project follows a complete beginner-level ML pipeline:

1. Problem Definition
2. Data Collection
3. Data Loading
4. Data Understanding
5. Exploratory Data Analysis
6. Data Visualization
7. Data Preprocessing
8. Feature Selection
9. Target Selection
10. Train-Test Split
11. Model Selection
12. Model Training
13. Prediction
14. Model Evaluation
15. Result Visualization
16. Custom Prediction
17. Conclusion
18. Project Documentation

---

## Exploratory Data Analysis

Before training the model, the dataset was inspected to understand:

* Number of rows and columns
* Data types
* Missing values
* Duplicate values
* Basic statistics
* Correlation between study hours and exam scores

The correlation showed a strong positive relationship between study hours and exam scores.

This means:

```text
As study hours increase, exam scores also tend to increase.
```

---

## Data Visualization

A scatter plot was created to visualize the relationship between study hours and exam scores.

![Scatter Plot](screenshots/scatter_plot.png)

The plot shows an upward trend, which indicates that Linear Regression is suitable for this dataset.

---

## Model Used

The model used in this project is:

```text
Linear Regression
```

Linear Regression tries to find the best straight line that represents the relationship between the input feature and the target variable.

Mathematical equation:

```text
ŷ = b₀ + b₁x
```

Where:

| Symbol | Meaning             |
| ------ | ------------------- |
| `ŷ`    | Predicted score     |
| `b₀`   | Intercept           |
| `b₁`   | Coefficient / slope |
| `x`    | Study hours         |

In project terms:

```text
Predicted Score = Intercept + Coefficient × Study Hours
```

---

## Model Training

The dataset was split into training and testing data.

```text
Training Data: 80%
Testing Data: 20%
```

The model was trained using the training data and evaluated on the testing data.

---

## Results

The trained Linear Regression model successfully learned the relationship between study hours and exam scores.

The regression line is shown below:

![Regression Line](screenshots/regression_line.png)

The model predicts exam scores based on study hours.

Example custom prediction:

```text
Input: 6 study hours
Output: Predicted exam score
```

---

## Actual vs Predicted Values

The model predictions were compared with the actual scores from the testing data.

![Actual vs Predicted](screenshots/actual_vs_predicted.png)

This comparison helps us understand how close the model predictions are to the real values.

---

## Model Evaluation

The model was evaluated using regression evaluation metrics:

| Metric   | Meaning                                   |
| -------- | ----------------------------------------- |
| MAE      | Mean Absolute Error                       |
| MSE      | Mean Squared Error                        |
| RMSE     | Root Mean Squared Error                   |
| R² Score | Explains how well the model fits the data |

![Evaluation Metrics](screenshots/evaluation_metrics.png)

### Interpretation

* Lower MAE means the model has smaller average prediction errors.
* Lower RMSE means the model predictions are closer to the actual values.
* Higher R² score means the model explains more variation in the target variable.

For regression models, R² Score is commonly used as an accuracy-like performance value.

Example:

```text
R² Score = 0.95
Model explains about 95% of the variation in scores.
```

---

## How to Run This Project

### 1. Clone the repository

```bash
git clone https://github.com/rehanshafique995-dot/student-score-linear-regression.git
```

### 2. Navigate to the project folder

```bash
cd student-score-linear-regression
```

### 3. Install required libraries

```bash
pip install -r requirements.txt
```

### 4. Open Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the notebook

Open:

```text
notebooks/student_score_linear_regression.ipynb
```

Run all cells step by step.

---

## Requirements

The project requires the following Python libraries:

```text
pandas
numpy
matplotlib
scikit-learn
joblib
```

These are included in the `requirements.txt` file.

---

## Saved Model

The trained model is saved as:

```text
models/linear_regression_model.pkl
```

The model can be loaded again using Joblib:

```python
import joblib

loaded_model = joblib.load("models/linear_regression_model.pkl")
```

---

## Key Learnings

Through this project, I learned:

* How to define a supervised regression problem
* How to collect and load a dataset
* How to inspect and understand data using Pandas
* How to visualize relationships using Matplotlib
* How to select features and target variables
* How to split data into training and testing sets
* How to train a Linear Regression model
* How to make predictions using a trained model
* How to evaluate regression models using MAE, MSE, RMSE, and R² Score
* How to save a trained model using Joblib
* How to document a Machine Learning project professionally

---

## Future Improvements

This project can be improved by:

* Using a larger real-world student performance dataset
* Adding more features such as attendance, sleep hours, previous marks, and revision time
* Applying Multiple Linear Regression
* Comparing Linear Regression with other regression algorithms
* Creating a Streamlit web application for live predictions
* Deploying the model online

---

## Conclusion

This project is a basic but complete Machine Learning project that demonstrates how Linear Regression can be used to predict numerical values.

Although the dataset is simple, the project covers the essential ML workflow from data loading to model evaluation and documentation.

It serves as a strong foundation for building more advanced Machine Learning projects in the future.

---

## Author

**Muhammad Rehan**
Aspiring AI Engineer | Building AI Chatbots & LLM Applications | Senior Computer Science Student | Machine Learning • Deep Learning • Python

GitHub: https://github.com/rehanshafique995-dot?tab=overview&from=2026-06-01&to=2026-06-12

LinkedIn: www.linkedin.com/in/muhammad-rehan-35b670387

