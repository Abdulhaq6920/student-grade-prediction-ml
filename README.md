# 🎓 Student Final Grade Prediction Using Machine Learning

This project predicts a student's **final exam score (G3)** based on their academic performance, study habits, and attendance behavior. The aim is to identify which factors most influence final grades and to build a predictive model that can provide reliable grade estimates.

---

## 📁 Dataset Description

The dataset contains students' academic and personal study-related details. The important features used in this project are:

| Feature | Description |
|--------|-------------|
| **G1** | Grade in First Period Evaluation |
| **G2** | Grade in Second Period Evaluation |
| **G3 (Target)** | Final Grade to be Predicted |
| **studytime** | Weekly study time |
| **failures** | Number of past class failures |
| **absences** | Number of school absences |

**Target Variable:** `G3` (Final Grade)

---

## 🧠 Machine Learning Models Used

Two models were implemented to predict student performance:

| Model | Description | Performance |
|------|-------------|-------------|
| **Linear Regression** | Baseline predictive model | **R² ≈ 0.78**, **RMSE ≈ 2.11** |
| **Random Forest Regressor** | Ensemble learning model for improved accuracy | Provided better prediction performance and feature understanding |

---

## 🌟 Key Insights (Feature Importance Analysis)

### Which features influence a student’s final score the most?

| Feature | Importance Level | Interpretation |
|--------|------------------|----------------|
| **G2** | ⭐⭐⭐⭐⭐ Highest | The most recent performance strongly predicts final score. |
| **Absences** | ⭐⭐⭐ Medium | More absences → lower final score. |
| **G1, Study Time, Failures** | ⭐⭐ Low | They influence performance, but not as strongly as G2. |

**Conclusion:**  
Consistent performance throughout the academic year matters more than only studying more hours or simply attending classes.

---

## 📊 Model Evaluation Metrics

| Metric | Meaning | Good Value | Our Result |
|--------|---------|------------|------------|
| **R² Score** | Measures how well the model explains variation in data | Closer to **1** is better | **~0.78** |
| **RMSE** | Average prediction error | Lower is better | **~2.11** |

The model performs **reliably well** for prediction tasks.

---

## 🔧 Tools and Technologies Used

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn (Linear Regression, Random Forest)

---

## 📚 Project Structure

student-grade-prediction/
│── student_data.csv
│── model.ipynb
│── requirements.txt
└── README.md


---

## ▶️ How to Run the Project

```bash
# Install necessary libraries
pip install -r requirements.txt

# Run Jupyter Notebook
jupyter notebook model.ipynb

✨ Author

Abdul Haq
M.Com, Jamal Mohamed College
Machine Learning & Data Analysis Enthusiast

📧 Email: abdulhaq6920@gmail.com
