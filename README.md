# YouTube Comment Sentiment Analyzer 💬

Paste a YouTube video link to see whether its comments are positive, negative or neutral.

## Features
- Fetches up to 200 comments using the YouTube Data API
- Classifies sentiment with a pretrained multilingual BERT model (`nlptown/bert-base-multilingual-uncased-sentiment`)
- Extra handling for emojis, Hindi and Hinglish
- Charts and a comment-by-comment view

## Stack
- **Frontend:** React, Vite, Chart.js, Bootstrap
- **Backend:** Python, Flask, Hugging Face Transformers

## Run locally
Backend (copy `.env.example` to `.env` and add your YouTube API key):

    cd backend
    pip install -r requirements.txt
    python app.py

Frontend:

    cd frontend
    npm install
    npm run dev

The first backend start downloads the model.
