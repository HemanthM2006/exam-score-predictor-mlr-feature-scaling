# 📚 Student Exam Score Prediction  
### Multiple Linear Regression from Scratch + Feature Scaling

A Machine Learning project that predicts **student exam scores** based on multiple study-related factors using **Multiple Linear Regression implemented from scratch in Python**.

This project focuses on understanding the **mathematics behind machine learning**, including **feature scaling, cost functions, and gradient descent optimization**.

---

# 🚀 Project Overview

The goal of this project is to model the relationship between:


Study Hours
Sleep Hours
Attendance
Practice Tests
↓
Exam Score


Using a **Multiple Linear Regression model**, the algorithm learns how each feature contributes to predicting exam performance.

The implementation **does not use machine learning libraries** like `scikit-learn`.  
Instead, the model is built manually using **NumPy and Gradient Descent**.

---

# 🧠 Machine Learning Concepts Used

This project demonstrates several fundamental machine learning concepts:

• Multiple Linear Regression  
• Feature Scaling (Z-score Normalization)  
• Cost Function (Mean Squared Error)  
• Gradient Descent Optimization  
• Model Training  
• Convergence Detection  
• Prediction on unseen data  

---

# ⚖️ Feature Scaling

Before training the model, **feature scaling is applied using Z-score normalization** to ensure all features have a similar range.


x' = (x - μ) / σ


Where:

| Symbol | Meaning |
|------|------|
| x | Original feature value |
| μ | Mean of the feature |
| σ | Standard deviation of the feature |
| x' | Normalized feature |

Feature scaling helps:

• Improve **gradient descent convergence speed**  
• Prevent features with larger values from dominating the model  
• Make optimization **more stable and efficient**

---

# 📊 Dataset

Example dataset used:

| Study Hours | Sleep Hours | Attendance | Practice Tests | Score |
|-------------|-------------|------------|---------------|------|
| 5 | 7 | 80 | 2 | 65 |
| 8 | 6 | 90 | 5 | 82 |
| 2 | 5 | 60 | 0 | 40 |
| 6 | 7 | 85 | 3 | 72 |
| 9 | 6 | 95 | 6 | 90 |

Features used:


Study Hours
Sleep Hours
Attendance
Practice Tests


Target variable:


Exam Score


---

# 📈 Linear Regression Model

The prediction function follows:


ŷ = w ⋅ x + b


Where:

| Symbol | Meaning |
|------|------|
| x | Feature vector |
| ŷ | Predicted exam score |
| w | Weight vector |
| b | Bias (intercept) |

The parameters **w and b** are learned using **Gradient Descent**.

---

# ⚙️ Technologies Used

• Python 🐍  
• NumPy  
• Pandas  
• Matplotlib  
• Jupyter Notebook  

---

# 📉 Training Visualization

The project includes visualizations such as:

• Training cost vs iterations graph  
• Feature importance bar chart  

These visualizations help show **how the model learns and which features influence predictions the most**.

---

# 🔮 Example Prediction

Example prediction using the trained model:


Input:
Study Hours: 7
Sleep Hours: 7
Attendance: 85
Practice Tests: 4

Predicted Score: ~78


---

# 📂 Project Structure

```
student-exam-score-predictor-ml/
│
├── data.csv
├── exam-score-predictor-MLR-feature-scaling.ipynb
└── README.md
```

# 🎯 Key Learning Outcomes

Through this project, we understand:

• How **Multiple Linear Regression** works internally  
• Why **Feature Scaling is important for gradient descent**  
• How **Gradient Descent updates model parameters**  
• How models **learn patterns from data**  
• How to **visualize training performance**

---

# 📌 Future Improvements

Possible improvements:

• Use a larger real-world dataset  
• Implement **regularization techniques**  
• Compare results with **Scikit-Learn implementation**  
• Convert the project into a **web app for predictions**

---

# 👨‍💻 Author

**Hemanth M**

Computer Science Student | Machine Learning Enthusiast
