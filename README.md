# 💳 Fraud Detection Using Machine Learning

## 📌 Project Overview

Financial fraud continues to pose significant challenges to banks, payment platforms, and financial institutions. Detecting fraudulent transactions accurately while minimizing false alarms is a critical machine learning problem.

This project develops and evaluates multiple machine learning models for fraud detection using a structured tabular dataset. Rather than focusing solely on achieving high evaluation scores, the project emphasizes **building a trustworthy and realistic fraud detection pipeline** by investigating data leakage, engineering meaningful features, and performing rigorous model evaluation.



#  Objectives

The primary objectives of this project are to:

* Detect fraudulent financial transactions using supervised machine learning.
* Explore and understand the dataset through Exploratory Data Analysis (EDA).
* Engineer informative features to improve predictive performance.
* Investigate and eliminate data leakage.
* Compare the performance of multiple machine learning algorithms.
* Optimize model performance through hyperparameter tuning.
* Evaluate models using metrics suitable for imbalanced classification problems.

---

# 📂 Project Workflow

```
Dataset
    │
    ▼
Data Preprocessing
    │
    ▼
Exploratory Data Analysis (EDA)
    │
    ▼
Baseline Models
    │
    ▼
Data Leakage Investigation
    │
    ▼
FEATURE ENGINEERING
    │
    ▼
Hyperparameter Optimization
    │
    ▼
Model Comparison
    │
    ▼
Performance Evaluation
```

---

# 🔍 Exploratory Data Analysis (EDA)

The dataset was explored to understand:

* Class distribution
* Missing values
* Feature relationships
* Transaction patterns
* Correlation among variables
* Potential indicators of fraudulent behavior

The EDA stage provided valuable insights that guided the feature engineering process.

---

# ⚙️ Data Preprocessing

Several preprocessing techniques were applied, including:

* Handling missing values
* Removing unnecessary features
* Data cleaning
* Feature scaling where appropriate
* Train-test splitting
* Preparation for machine learning models

---

# 🛠 Feature Engineering

Feature engineering was performed to improve the predictive capability of the models.

This stage involved:

* Creating meaningful predictive variables
* Transforming existing features
* Preparing features suitable for machine learning algorithms

Feature engineering played an important role in improving model robustness.

---

# 🚨 Data Leakage Investigation

One of the most important parts of this project was investigating data leakage.

During the initial experiments, every baseline model achieved perfect evaluation metrics:

| Metric    | Score |
| --------- | ----- |
| Accuracy  | 1.00  |
| Precision | 1.00  |
| Recall    | 1.00  |
| F1-score  | 1.00  |
| ROC-AUC   | 1.00  |

Although these results appeared excellent, they were unrealistic for a real-world fraud detection problem.

Instead of accepting the results, the dataset was carefully examined to identify sources of information leakage. Features that could unintentionally reveal the target variable were investigated and removed from the modeling pipeline.

This step significantly improved the credibility of the evaluation process.

---

# 🤖 Machine Learning Models

The following algorithms were implemented and compared:

* Logistic Regression
* Decision Tree
* Random Forest
* XGBoost

Each model was trained and evaluated under the same experimental setup to ensure a fair comparison.

---

# ⚡ Hyperparameter Tuning

Hyperparameter optimization was performed to improve model performance.

The tuning process focused on finding model configurations that provided better generalization while reducing overfitting.

---

# 📊 Final Model Performance

The best-performing model achieved:

| Metric    |       Score |
| --------- | ----------: |
| Accuracy  |  **87.72%** |
| Precision | **100.00%** |
| Recall    |  **61.78%** |
| F1-Score  |  **76.38%** |
| ROC-AUC   |   **0.808** |

These results provide a much more realistic estimate of how the model is expected to perform on unseen financial transactions.

---

# 📈 Why These Results Matter

Fraud detection datasets are typically highly imbalanced, making **accuracy alone an unreliable evaluation metric**.

This project therefore emphasizes:

* Precision
* Recall
* F1-score
* ROC-AUC

These metrics provide a more complete understanding of the model's ability to identify fraudulent transactions while minimizing false positives.

---

# 💡 Key Lessons Learned

This project reinforced several important machine learning principles:

* Perfect evaluation scores should always be questioned.
* Data leakage can produce misleading model performance.
* Feature engineering has a significant impact on predictive performance.
* Hyperparameter tuning improves model generalization.
* Multiple evaluation metrics should be considered, especially for imbalanced datasets.
* Building trustworthy models is more valuable than reporting unrealistically high scores.

---

# 🧰 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* Jupyter Notebook

---



---

# 🚀 Future Improvements

Potential future enhancements include:

* Explainable AI using SHAP
* Real-time fraud detection pipeline
* Ensemble learning methods
* Cost-sensitive learning
* Deep learning approaches
* Graph-based fraud detection
* Deployment using Streamlit or FastAPI

---

# 🤝 Contributions

Contributions, suggestions, and feedback are welcome. Feel free to fork the repository, submit issues, or create pull requests.

---

# 📄 License

This project is released under the MIT License.

---

## ⭐ If you found this project useful, consider giving the repository a star!
