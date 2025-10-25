# 📩 SMS Spam Classifier (Machine Learning + NLP)

A machine learning–based SMS spam detection system that classifies text messages as **Spam** or **Ham (Not Spam)** using Natural Language Processing and statistical features. The project involves preprocessing, feature extraction (TF-IDF and linguistic features), and classification model development to achieve high accuracy in detecting spam content.

---

## 🗂️ Table of Contents
1. **Loading the Dataset**  
2. **Pre-processing the Dataset**  
3. **Feature Engineering and Model Building**  
   a. Creating Meta Features  
   b. Counting Nouns and Verbs  
   c. Model Building for Meta Features  
   d. TF-IDF Features  
   e. Model Building for Complete Feature Set  

---

## 🚀 Features
- Text cleaning and normalization for SMS data  
- Meta-feature extraction (message length, punctuation ratio, word count, etc.)  
- POS-based linguistic features (nouns, verbs, adjectives)  
- TF-IDF vectorization for semantic understanding  
- Multiple model evaluations (Logistic Regression, Naive Bayes, etc.)  
- High-accuracy spam detection with interpretable results  

---

## 🧩 Tech Stack
**Python** • **Pandas** • **Scikit-learn** • **NLP (TF-IDF)** • **Matplotlib / Seaborn**  

---

## ⚙️ Workflow
1. **Data Loading** – Import the SMS dataset.  
2. **Preprocessing** – Clean text (lowercasing, removing stopwords & punctuation).  
3. **Feature Engineering** – Generate meta-features and POS counts.  
4. **TF-IDF Vectorization** – Represent messages numerically.  
5. **Model Training** – Train ML models on the combined feature set.  
6. **Evaluation** – Measure performance using accuracy, precision, and recall.  

---

## 🧭 Future Enhancements
- Integrate deep learning models (LSTM / BERT)  
- Build a Flask web app for real-time message classification  
- Deploy on cloud (Streamlit / Hugging Face Spaces)

---

⭐ *Developed using NLP and Machine Learning for secure, intelligent text filtering.*
