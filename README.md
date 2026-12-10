# Student Performance Prediction Using Machine Learning

## 📌 Project Overview

Student Performance Prediction is a Machine Learning project that analyzes students' academic performance and predicts their final grades using different Machine Learning algorithms.

The main aim of this project is to understand the factors that affect student performance and predict whether a student is likely to pass or fail.

The project uses Python, Data Analysis, Data Visualization, and Machine Learning techniques to build and evaluate prediction models.

## 🎯 Objectives

- Analyze student academic performance.
- Identify factors affecting students' final grades.
- Predict students' final grades using Regression.
- Classify students into Pass or Fail categories.
- Compare early predictions with predictions using previous exam grades.
- Evaluate different Machine Learning algorithms.

## 📂 Project Structure

```text
student-performance-prediction-ml/
│
├── Student_Performance_Prediction.ipynb
├── student-mat.csv
└── README.md
```

## 📊 Dataset

This project uses the **UCI Student Performance Dataset (Mathematics)**.

- Total Records: 395 students
- Total Features: 33
- Target Variable: G3 (Final Grade)
- Grade Range: 0–20

The dataset contains information such as:

- Student age and gender
- Family background
- Study time
- Previous academic failures
- Absences
- First period grade (G1)
- Second period grade (G2)
- Final grade (G3)

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## 🤖 Machine Learning Algorithms

The project explores and compares different Machine Learning algorithms.

### Regression Algorithms
- Linear Regression
- Ridge Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

### Classification Algorithms
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Gradient Boosting Classifier
- Support Vector Machine (SVM)

## ⚙️ Project Workflow

1. Import required Python libraries.
2. Load and explore the dataset.
3. Perform data analysis and visualization.
4. Preprocess numerical and categorical features.
5. Split the dataset into training and testing sets.
6. Train different Machine Learning models.
7. Compare models using evaluation metrics.
8. Predict final grades and Pass/Fail results.
9. Save and load the trained model using Joblib.

## 📈 Model Evaluation

The project uses the following evaluation metrics:

**For Regression:**
- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

**For Classification:**
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## 🏆 Results

The best-performing models in the experiment were:

| Prediction Task | Best Model | Performance |
|---|---|---|
| Final Grade Prediction | Random Forest Regressor | R² Score: 0.88 |
| Final Grade Prediction | Random Forest Regressor | MAE: 1.02 |
| Pass/Fail Prediction | Gradient Boosting Classifier | Accuracy: 89.9% |

The results above use G1 and G2 (previous period grades) as input features.

The project also compares early predictions without G1 and G2, which are less accurate.

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/7091arvind-Git/student-performance-prediction-ml.git
```

### 2. Open the Project Folder

```bash
cd student-performance-prediction-ml
```

### 3. Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn joblib jupyter
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Notebook

Open `Student_Performance_Prediction.ipynb` and run all cells.

Make sure `student-mat.csv` is present in the same directory as the notebook.

## 💡 Sample Prediction

The project demonstrates how a trained Random Forest model can predict a student's final grade.

Example output:

```text
Model: Random Forest
Predicted final grade: 13.4/20 -> Pass
```

A student is considered:

- Pass: Final Grade >= 10
- Fail: Final Grade < 10

## 🔮 Future Improvements

- Improve prediction accuracy through hyperparameter tuning.
- Use larger and more diverse datasets.
- Improve the prediction of students who may fail.
- Develop a web-based interface using Streamlit.
- Add more visualizations and interactive features.

## ⚠️ Limitations

- The dataset contains only 395 student records.
- It focuses only on Mathematics students from two Portuguese schools.
- Model performance may vary with different datasets.
- Predictions should support teachers and students, not be used as the only basis for academic decisions.

## 👨‍💻 Author

**Arvind Kumar**

GitHub: [7091arvind-Git](https://github.com/7091arvind-Git)

---

⭐ If you find this project useful, consider giving the repository a star!

