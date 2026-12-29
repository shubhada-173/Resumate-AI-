# 📄 Resumate AI

**A resume analysis and interview preparation web app built with Python, Streamlit and Machine Learning.**

## 📌 Overview
Resumate AI reads a PDF resume, extracts its text, predicts a suitable career field, scores the resume and suggests areas to improve. It also offers interview practice and an admin dashboard with analytics.

## ✨ Features
- **Resume parsing:** extracts text from PDF resumes
- **Career field prediction:** TF-IDF with a Naive Bayes classifier
- **Skill analysis:** identifies skills across multiple technology domains
- **Resume score and report:** feedback with a downloadable report
- **Interview practice:** questions by field and difficulty, with answer evaluation
- **Learning resources:** YouTube recommendations based on the predicted field
- **Admin dashboard:** interactive Plotly charts and K-Means clustering of users

## 🛠️ Tech Stack
| Area | Tools |
|---|---|
| Language | Python |
| Web framework | Streamlit |
| Machine learning | scikit-learn, NLTK |
| Data and charts | pandas, NumPy, Plotly |
| PDF handling | pdfminer.six, ReportLab |
| AI integration | Groq API |

## 🚀 Getting Started
```bash
git clone https://github.com/shubhada-173/Resumate-AI-.git
cd Resumate-AI-
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
pip install groq
streamlit run app2.py
```

## 🔑 Configuration
Set these environment variables to use the external APIs:
- `GROQ_API_KEY`
- `RAPIDAPI_KEY`
