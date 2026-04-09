# Linguistic Glossary–Based Tone Classification for Kannada–English Code-Mixed Text

## 📖 Overview
This project focuses on tone classification in Kannada–English (Kanglish) code-mixed text. 
Due to informal usage, inconsistent transliteration, and mixed-language structure, 
analyzing such text is challenging for traditional NLP systems.

We propose a hybrid framework that combines:
- Kannada glossary-based linguistic features
- TF-IDF word and character n-grams
- Transformer-based contextual embeddings (XLM-RoBERTa)

The system classifies text into multiple conversational tones such as sarcasm, aggression, 
positivity, questioning, and casual communication.

---

## 🎯 Objectives
- Handle noisy Kannada-English code-mixed text
- Extract meaningful linguistic features using glossary normalization
- Improve tone classification beyond basic sentiment analysis
- Build an interpretable and high-performing NLP system

---

## 📊 Dataset
- Total samples: 8,138 Kanglish sentences
- Tone classes:
  - Positive
  - Negative
  - Aggressive
  - Sarcastic
  - Casual
  - Question

---

## ⚙️ Methodology

### 1. Preprocessing
- Remove URLs, emojis, numbers, symbols
- Normalize repeated characters (e.g., "haaaai" → "hai")
- Lowercasing and whitespace cleaning
- Preserve tone indicators like "?" and "!"

### 2. Glossary-Based Normalization
- Kannada root-word extraction using suffix removal
- Example:
  - `yakege → yake`
  - `maganna → maga`

### 3. Feature Engineering
- TF-IDF (word-level 1–3 grams)
- Character n-grams (2–5 grams)

### 4. Transformer Encoding
- XLM-RoBERTa for contextual embeddings

### 5. Model Training
- Logistic Regression
- SVM
- Random Forest
- XGBoost
- Ensemble Models
- XLM-RoBERTa (best performing)

---

## 📈 Results

| Model              | Accuracy | Weighted F1 |
|-------------------|----------|------------|
| SVM               | 79.67%   | 79.73%     |
| XLM-RoBERTa       | 81.20%   | 81.11%     |

✅ Achieved **22.9% improvement** over baseline BERT model

---

## 💡 Key Contributions
- Glossary-based Kannada root-word extraction
- Hybrid feature fusion (TF-IDF + Transformer)
- Improved interpretability of tone classification
- First approach combining glossary + deep learning for Kanglish tone detection

---

## 🚀 Applications
- Chatbots and conversational AI
- Social media monitoring
- Cyberbullying detection
- Customer sentiment & tone analytics

---

## 🔮 Future Work
- Expand glossary to larger vocabulary
- Improve transliteration handling
- Use larger multilingual transformer models
- Deploy real-time applications

---

## 🧑‍💻 Authors
- Rachana A  
- Priyanka M P  
- Soundarya K  

PES University, Bengaluru

---

## 📎 Notes
- This project is part of academic research in NLP for low-resource, code-mixed languages.
