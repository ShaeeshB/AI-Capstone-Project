AI Study Pal — Intelligent Study Plan & Quiz Generator
AI Study Pal is a full-stack Flask + Pyngrok web application that builds a personalized study plan, AI-generated quiz, topic summary, and motivation tips using Machine Learning, Deep Learning, and Natural Language Processing.
It was developed as an Artificial Intelligence Capstone Project, designed to demonstrate end-to-end AI integration — from data processing and model training to interactive web deployment.

Features
| Module                              | Description                                                                           |
| :---------------------------------- | :------------------------------------------------------------------------------------ |
|  **ML Quiz Generator**            | Logistic-regression model classifies question difficulty using Bag-of-Words features. |
|  **Topic Clustering**             | K-Means clustering groups related subjects and suggests learning resources.           |
|  **NLP Study Tips**               | NLTK keyword extraction creates context-aware study recommendations.                  |
|  **DL Summarizer**                | Keras network scores sentences for extractive summaries (~50 words).                  |
|  **Motivational Feedback**        | Uses pre-trained **GloVe** embeddings to find similar uplifting messages.             |
|  **Study Plan Generator**        | Produces a daily schedule (CSV downloadable).                                         |
|  **Modern UI (Flask + Tailwind)** | Responsive web interface deployed in Colab via Pyngrok.                               |

Architecture Overview
Google Colab Notebook
│
├── Data Creation & Cleaning
│   └─ Educational texts (subjects)
│
├── ML Model
│   └─ Logistic Regression (difficulty prediction)
│
├── DL Model
│   └─ Keras sentence scorer (extractive summarization)
│
├── NLP Pipeline
│   └─ Keyword extraction + tips + feedback
│
└── Flask Web App
    ├─ / → form page
    ├─ /generate_ui → full results
    └─ /download_plan/<file> → CSV download

Technologies Used

Python 3.12
Pandas, NumPy, Matplotlib
scikit-learn 1.2.2 (ML models)
TensorFlow / Keras 2.17.1 (DL summarizer)
NLTK (NLP tokenization, POS, keywords)
GloVe 6B embeddings (50-dim)
Flask + Tailwind CSS + Pyngrok (deployment & UI)

Shaeesh Bhowmik
Artificial Intelligence Capstone Project — LaunchED Global
