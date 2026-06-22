# OriginAI

## AI-Powered Text Attribution System

OriginAI is an intelligent text attribution platform designed to identify whether a given piece of text is:

* Human-Written
* AI-Generated
* LLM-Rewritten

The system combines Stylometric Analysis, Natural Language Processing, and Machine Learning techniques to provide accurate and explainable predictions.

---

## Features

* Human vs AI text detection
* LLM-rewritten text identification
* Stylometric feature extraction
* Explainable AI using SHAP
* Interactive web interface
* Prediction history tracking
* REST API integration

---

## Tech Stack

### Frontend

* React
* Next.js
* TypeScript
* Tailwind CSS

### Backend

* FastAPI
* Python
* REST APIs

### Machine Learning

* DistilBERT
* TF-IDF Vectorization
* Stylometric Feature Engineering
* SHAP Explainability

---

## Project Architecture

Input Text
↓
Feature Extraction
↓
Stylometric Analysis + NLP Processing
↓
Hybrid Classification Model
↓
Prediction Generation
↓
SHAP Explainability
↓
Result Dashboard

---

## Dataset

The model was trained using a curated dataset containing:

* Human-written text samples
* AI-generated text samples
* LLM-rewritten text samples

The dataset was preprocessed, normalized, and balanced to improve model performance.

---

## Installation

### Clone Repository

```bash
git clone https://github.com/Madhura1908/OriginAI.git
cd OriginAI
```

### Backend Setup

```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## Future Enhancements

* Multi-language support
* Real-time document analysis
* Advanced explainability dashboard
* PDF and DOCX file analysis
* Cloud deployment

---

## Author

**Madhura Bedekar**

B.Tech Artificial Intelligence & Machine Learning
M.S. Ramaiah University of Applied Sciences

GitHub: https://github.com/Madhura1908
