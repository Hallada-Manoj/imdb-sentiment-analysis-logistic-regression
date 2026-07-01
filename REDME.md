# 🎬 IMDB Sentiment Analysis using Logistic Regression

## 📌 Project Overview

This project focuses on **binary sentiment classification** of movie reviews using the **IMDB Movie Reviews Dataset**. The objective is to classify movie reviews as **Positive** or **Negative** using Natural Language Processing (NLP) techniques and a Logistic Regression classifier.

The project demonstrates an end-to-end machine learning workflow including text preprocessing, TF-IDF vectorization, hyperparameter tuning using GridSearchCV, pipeline creation, and model evaluation.

---

# 🎯 Problem Statement

Develop a machine learning model capable of automatically predicting whether a movie review expresses **positive** or **negative** sentiment based on its textual content.

---

# 📂 Dataset

**Dataset:** IMDB Movie Reviews Dataset

* Total Reviews: **50,000**
* Target Variable: **Sentiment**

| Class    | Description           |
| -------- | --------------------- |
| Positive | Positive Movie Review |
| Negative | Negative Movie Review |

> **Note:** The dataset is **not included** in this repository due to its large file size. It can be downloaded from the **Kaggle IMDB Movie Reviews Dataset** and placed in the project directory before running the notebook.

---

# 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* TF-IDF Vectorizer
* Logistic Regression
* GridSearchCV
* Pipeline
* Matplotlib
* Seaborn
* Jupyter Notebook

---

# ⚙️ Machine Learning Workflow

* Data Loading
* Data Cleaning
* Exploratory Data Analysis (EDA)
* Train-Test Split
* TF-IDF Feature Extraction
* Pipeline Creation
* Hyperparameter Tuning using GridSearchCV
* Model Training
* Prediction
* Model Evaluation

---

# 🔍 Hyperparameter Tuning

GridSearchCV was used to optimize the Logistic Regression model by selecting the best hyperparameters for improved performance and better generalization.

---

# 📊 Model Performance

| Metric             |      Score |
| ------------------ | ---------: |
| Training Accuracy  | **90.40%** |
| Testing Accuracy   | **89.22%** |
| Weighted Precision |   **0.89** |
| Weighted Recall    |   **0.89** |
| Weighted F1 Score  |   **0.89** |

The model achieved excellent performance with minimal overfitting, demonstrating strong generalization on unseen movie reviews.

---

# 📈 Evaluation

The project includes:

* Accuracy Score
* Confusion Matrix
* Classification Report
* Precision
* Recall
* F1-Score

### Classification Report

| Class    | Precision |  Recall  | F1-Score |
| -------- | :-------: | :------: | :------: |
| Negative |  **0.90** | **0.88** | **0.89** |
| Positive |  **0.88** | **0.90** | **0.89** |

**Overall Accuracy:** **89.22%**

---

# 📉 Confusion Matrix

|                     | Predicted Negative | Predicted Positive |
| ------------------- | -----------------: | -----------------: |
| **Actual Negative** |           **4369** |            **592** |
| **Actual Positive** |            **486** |           **4553** |

The confusion matrix indicates that the Logistic Regression model correctly classified the majority of both positive and negative movie reviews, demonstrating balanced predictive performance across both sentiment classes.

---

# 📁 Repository Structure

```text
imdb-sentiment-analysis-logistic-regression/
│
├── README.md
├── requirements.txt
└── imdb-sentiment-analysis-logistic-regression.ipynb
```

---

# 💡 Future Improvements

* Compare Logistic Regression with Support Vector Machine (SVM) and Random Forest.
* Experiment with Word2Vec, FastText, and GloVe embeddings.
* Fine-tune transformer-based models such as BERT.
* Deploy the trained sentiment analysis model using Streamlit or Flask.

---

# 🏆 Conclusion

This project successfully demonstrates a complete Natural Language Processing (NLP) workflow for binary sentiment classification using Logistic Regression.

### Key Achievements

* End-to-end NLP pipeline
* TF-IDF feature extraction
* Hyperparameter tuning using GridSearchCV
* Strong model generalization
* **89.22% Test Accuracy**
* Balanced Precision, Recall, and F1-Score

The project showcases practical implementation of text preprocessing, feature engineering, machine learning model optimization, and evaluation techniques commonly used in real-world sentiment analysis applications.

---

## 📄 License

This project is created for learning and portfolio purposes.

