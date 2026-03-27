# 📩 SMS Spam Detection using Machine Learning

## 🚀 Overview
A machine learning project that classifies SMS messages as **Spam** or **Ham (Not Spam)** using Natural Language Processing (NLP).  
Built an end-to-end pipeline from preprocessing to model evaluation using multiple ML algorithms.

---

## 🎯 Objective
- Automatically detect spam messages  
- Apply NLP techniques for text processing  
- Compare multiple ML models and select the best performer  

---

## 📊 Dataset
- Total messages: **5572**
- After preprocessing: **5169 messages**
- Class distribution:
  - Ham: 4516  
  - Spam: 653  

---

## 🔍 Workflow

### 1️⃣ Data Preprocessing
- Lowercasing  
- Removing punctuation & stopwords  
- Tokenization  
- Stemming  

### 2️⃣ Feature Engineering
- Bag of Words (BoW)  
- TF-IDF Vectorization  

### 3️⃣ Model Building
Implemented and compared multiple models:
- Naive Bayes (NB)  
- Support Vector Classifier (SVC)  
- K-Nearest Neighbors (KNN)  
- Logistic Regression (LR)  
- Decision Tree (DT)  
- Random Forest (RF)  
- AdaBoost, Gradient Boosting, XGBoost  

---

## 📈 Model Performance

| Model        | Accuracy | Precision |
|-------------|---------|----------|
| SVC         | 0.9758  | 0.9748   |
| KNN         | 0.9052  | 1.0000   |
| Naive Bayes | 0.9710  | 1.0000   |
| Decision Tree | 0.9284 | 0.8200 |
| Logistic Regression | 0.9584 | 0.9703 |
| Random Forest | 0.9758 | 0.9829 |
| AdaBoost    | 0.9603  | 0.9292   |
| Bagging     | 0.9584  | 0.8682   |
| Extra Trees | 0.9749  | 0.9746   |
| Gradient Boosting | 0.9468 | 0.9192 |
| XGBoost     | 0.9671  | 0.9262   |

---

## 🏆 Best Model
- **Random Forest & SVC achieved highest accuracy (~97.58%)**
- **Naive Bayes achieved perfect precision (1.0)** → excellent for spam detection  

---

## 🧠 Key Insights
- Spam messages are generally **longer and more structured** than ham messages  
- TF-IDF significantly improves model performance  
- Ensemble models (RF, Boosting) perform very well  
- Naive Bayes remains highly effective for text classification  

---

## 🛠️ Tech Stack
- **Python**
- **Scikit-learn**
- **Pandas, NumPy**
- **NLTK**
- **Jupyter Notebook**

---

## ▶️ How to Run
```bash
git clone https://github.com/your-username/sms-spam-detection.git
cd sms-spam-detection
pip install -r requirements.txt
jupyter notebook
