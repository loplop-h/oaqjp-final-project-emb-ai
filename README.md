# Final Project: AI-based Emotion Detector

This project implements an Emotion Detector application using the Watson NLP library and deploys it as a web application using Flask.

## Features
- Emotion detection from text input using Watson NLP
- Flask-based web deployment
- Error handling for blank inputs
- Unit testing with unittest
- Static code analysis with PyLint (10/10 score)

## Project Structure
```
oaqjp-final-project-emb-ai/
├── EmotionDetection/
│   ├── __init__.py
│   └── emotion_detection.py
├── server.py
├── test_emotion_detection.py
├── static/
│   └── mywebscript.js
├── templates/
│   └── index.html
└── README.md
```

## How to Run
1. Clone the repository
2. Install dependencies: `pip install flask requests`
3. Run the server: `python3.11 server.py`
4. Open browser at `http://localhost:5000`
