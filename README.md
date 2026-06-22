# 🧠 News Topic Classification using BERT

## 🚀 Overview
This project is a Natural Language Processing (NLP) system that classifies news headlines into different categories using a pre-trained transformer model (BERT).

The model is fine-tuned on the AG News dataset and can predict the topic of a news article in real time.

## 🎯 Objective
To fine-tune a transformer-based model (BERT) for multi-class text classification and evaluate its performance using standard NLP metrics.

## 📊 Dataset
- Dataset: AG News Dataset (Hugging Face)
- Classes:
  - World
  - Sports
  - Business
  - Sci/Tech

## 🧠 Model
- bert-base-uncased (Hugging Face Transformers)
- Fine-tuned for text classification task

## ⚙️ Workflow
- Load dataset from Hugging Face
- Tokenize text using BERT tokenizer
- Preprocess data for training
- Fine-tune BERT model
- Evaluate using Accuracy and F1-score
- Deploy model using Gradio interface

## 📈 Evaluation Metrics
- Accuracy
- F1 Score (Weighted)

## 🛠 Tech Stack
- Python 🐍
- PyTorch
- Hugging Face Transformers
- Scikit-learn
- Gradio

## 🚀 Deployment
The trained model is deployed using Gradio for real-time news topic prediction.

## 📊 Results
The model successfully classifies news articles into correct categories with strong performance using transfer learning.

## 👨‍💻 Author
Muhammad Abdullah  
BSCS Student | AI & Machine Learning Enthusiast  
GitHub: https://github.com/muhammadabdullah-devpk

## ⭐ Future Improvements
- Improve accuracy with larger transformer models (RoBERTa, DistilBERT)
- Add multi-language support
- Deploy as full web application (Flask / FastAPI)
