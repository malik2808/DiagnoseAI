# 🩺 DiagnosAI – Disease Prediction & Prescription System

DiagnosAI is a machine learning-based medical decision support system that assists doctors in predicting diseases from patient symptoms and suggesting appropriate medications along with AI-generated explanations.

> ⚠️ Note: This system is designed to assist doctors, not replace medical judgment.

---

## 🚀 Features

- 🧠 Disease prediction using Machine Learning (Random Forest)
- 🔍 NLP-based symptom processing (TF-IDF)
- 💊 Drug recommendation with dosage
- 🤖 AI-generated explanation using Gemini API
- 🌐 User-friendly frontend for symptom input

---

## 🏗️ Architecture

Frontend (React)  
⬇  
Flask Backend (API)  
⬇  
NLP Processing (TF-IDF)  
⬇  
Random Forest Model  
⬇  
Drug Recommendation System  
⬇  
Gemini API (Explanation)  
⬇  
Frontend Output  

---

## 🧠 How It Works

1. Doctor enters symptoms in the frontend
2. Input is sent to Flask backend
3. NLP preprocessing is applied:
   - Tokenization
   - Stop-word removal
   - TF-IDF vectorization
4. Processed data is passed to Random Forest model
5. Model predicts the disease
6. Corresponding drugs & dosage are fetched
7. Disease + prescription sent to Gemini API
8. Explanation is generated and shown in UI

---

## 🛠️ Tech Stack

- **Frontend:** ReactJS  
- **Backend:** Flask (Python)  
- **Machine Learning:** Scikit-learn (Random Forest)  
- **NLP:** TF-IDF, NLTK (optional)  
- **Database:** (Optional / Dataset-based)  
- **AI Integration:** Gemini API  

---

## 📊 Model Details

- Algorithm: Random Forest Classifier  
- Feature Extraction: TF-IDF  
- Accuracy: ~82%  
- Dataset: Disease-Symptom dataset  

---
