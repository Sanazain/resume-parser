# Automated Resume Screening using NLP and ML

An interactive Machine Learning web application built with Streamlit that automatically processes, cleans, and classifies uploaded resumes into distinct professional categories. 

## 🚀 How It Works
This project condenses the entire natural language processing (NLP) and deployment pipeline into a single execution file:
* **Text Processing:** Uses Regular Expressions and `spaCy` lemmatization to clean messy text from PDFs and TXT files.
* **Feature Extraction:** Implements a TF-IDF Vectorizer coupled with a Chi-Square ($\chi^2$) feature selector to extract high-value text features.
* **Classification:** Predicts categories using a trained Random Forest Classifier ensemble.
* **Dashboard:** A clean multi-file upload Streamlit interface supporting up to 10 resumes simultaneously.

## 📂 Repository Structure
```text
├── Resume.ipynb                 # The single combined script (Model loading & UI)
├── requirements.txt       # Python library dependencies
└── README.md              # Project documentation
