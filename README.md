# 🎙️ I Interviewer
### AI-Powered Mock Interview & Candidate Evaluation System

<p align="center">
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-AI%2FML-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/BERT-NLP-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/CNN-Deep%20Learning-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-In%20Development-yellow?style=for-the-badge" />
</p>

## 📌 Overview

**I Interviewer** is an AI-powered mock interview platform designed to simulate an interview environment and evaluate candidates through multiple AI and machine learning components.

Unlike traditional interview practice platforms that focus only on written answers, I Interviewer combines resume analysis, voice-based interaction, facial emotion analysis, posture evaluation, and AI-generated feedback to provide a broader assessment of a candidate's interview performance.

The system uses Natural Language Processing, Deep Learning, and Machine Learning techniques to analyze different aspects of an interview and generate an evaluation report.

## 🎯 Problem Statement

Preparing for technical interviews can be challenging because candidates often lack access to realistic interview practice and structured feedback.

Traditional preparation methods usually focus on technical knowledge and written answers while overlooking other important aspects, such as:

- Communication and speaking performance.
- Facial expressions and emotional responses.
- Body posture and confidence.
- Relevance and quality of answers.
- Overall interview performance.

I Interviewer aims to address these limitations by providing an AI-assisted interview environment that evaluates multiple dimensions of candidate performance.

## 💡 Proposed Solution

The platform provides an interactive interview experience in which candidates can participate in a voice-based mock interview.

During the interview, the system uses different AI/ML components to process candidate information and evaluate performance.

The main evaluation areas include:

1. **Resume Analysis:** Processes candidate resume information using BERT-based NLP.
2. **AI Interview Questions:** Uses a Groq-powered language model to generate interview questions and feedback.
3. **Voice Interaction:** Uses speech-related processing to support voice-based interview interaction.
4. **Emotion Analysis:** Uses a CNN-based model to analyze facial emotion.
5. **Posture Evaluation:** Uses a Random Forest model to evaluate body posture.
6. **Performance Report:** Generates a PDF report containing interview evaluation results.

## ✨ Key Features

### 1. Resume-Based Interview Preparation
- Processes candidate resume information.
- Uses BERT-based NLP for contextual text processing.
- Helps align interview questions with candidate information and skills.

### 2. AI-Generated Interview Questions
- Generates interview questions using a Groq-powered LLM.
- Supports interview questions based on candidate information.
- Provides AI-generated feedback to support interview preparation.

### 3. Voice-Based Interview Interaction
- Supports voice-based interview communication.
- Uses speech processing for handling candidate responses.
- Uses `edge-tts` with the `en-US-GuyNeural` voice for speech output.

### 4. Facial Emotion Analysis
- Uses a Convolutional Neural Network (CNN).
- Processes facial information through a trained emotion classification model.
- Uses an `.h5` model file for emotion prediction.

### 5. Posture Evaluation
- Uses a Random Forest machine learning model.
- Evaluates posture-related information during the interview.
- Provides posture-based assessment as part of the overall evaluation.

### 6. Voice Analysis
- Uses an LSTM-based model for voice-related analysis.
- Processes audio features using MFCC (Mel-Frequency Cepstral Coefficients).
- Uses a sampling rate of 22,050 Hz for audio processing.

### 7. Interview Performance Report
- Combines available evaluation results.
- Presents interview performance information.
- Generates a PDF report for reviewing the candidate's assessment.

## 🧠 AI & Machine Learning Components

The project combines multiple AI/ML approaches, with each component responsible for a different part of the interview evaluation.

| Component | Technology | Purpose |
|---|---|---|
| Resume Processing | BERT | Contextual NLP processing of resume information |
| Question Generation | Groq LLM | Generates interview questions and feedback |
| Emotion Detection | CNN | Facial emotion classification |
| Posture Evaluation | Random Forest | Posture-related assessment |
| Voice Analysis | LSTM | Audio feature-based analysis |
| Audio Feature Extraction | MFCC | Extracts meaningful audio features |
| Speech Output | Edge TTS | Converts generated text into speech |

## 🏗️ System Architecture

The application follows a frontend-backend architecture in which the React frontend communicates with the FastAPI backend.

```mermaid
flowchart TD
    A[Candidate] --> B[React Frontend]
    B --> C[FastAPI Backend]

    C --> D[Resume Processing]
    C --> E[Groq LLM]
    C --> F[Voice Processing]
    C --> G[Emotion Detection]
    C --> H[Posture Evaluation]

    D --> I[BERT]
    E --> J[Question Generation and Feedback]
    F --> K[LSTM and MFCC]
    F --> L[Edge TTS]
    G --> M[CNN Emotion Model]
    H --> N[Random Forest Model]

    I --> O[Interview Evaluation]
    J --> O
    K --> O
    M --> O
    N --> O

    O --> P[PDF Performance Report]
    P --> Q[Candidate]
```

## 🔄 Application Workflow

1. **Candidate Access:** The candidate opens the interview platform.
2. **Resume Processing:** Resume information is processed using the NLP component.
3. **Interview Preparation:** The LLM generates relevant interview questions.
4. **Interview Session:** The candidate participates in a voice-based interview.
5. **Voice Processing:** Audio information is processed using the voice analysis pipeline.
6. **Emotion Detection:** The CNN model analyzes facial emotion.
7. **Posture Evaluation:** The Random Forest model evaluates posture-related information.
8. **Performance Evaluation:** The available results are combined for assessment.
9. **Report Generation:** The system generates a PDF interview report.

## 🛠️ Technology Stack

### Frontend
- React.js
- Vite
- JavaScript
- CSS

### Backend
- Python
- FastAPI
- REST API

### Artificial Intelligence & Machine Learning
- BERT
- Convolutional Neural Network (CNN)
- Random Forest
- Long Short-Term Memory (LSTM)
- MFCC
- Groq LLM

### Speech Processing
- Edge TTS
- Audio Feature Extraction
- MFCC-based audio processing

### Model Files
- `.h5` model for CNN-based emotion detection.
- Trained Random Forest model for posture evaluation.
- LSTM model for voice analysis.
- BERT resources for resume-related NLP processing.

## 📂 Project Structure

The following is an illustrative structure. Adjust folder names according to the actual repository.

```text
I-Interviewer/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── assets/
│   │   └── App.jsx
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── models/
│   │   ├── emotion_model.h5
│   │   ├── posture_model
│   │   └── voice_model
│   │
│   ├── resume_processing/
│   ├── voice_processing/
│   ├── emotion_detection/
│   ├── posture_detection/
│   ├── report_generation/
│   ├── main.py
│   └── requirements.txt
│
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

### Prerequisites

Make sure the following tools are installed:

- Python
- Node.js and npm
- Git
- A Groq API key

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd I-Interviewer
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables, including your Groq API key, using the variable names expected by the backend.

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

## ▶️ Running the Application

### Start the Backend

From the backend directory, run:

```bash
uvicorn main:app --reload --port 8000
```

If your FastAPI application uses a different module path, update the command accordingly.

Backend URL:

```text
http://127.0.0.1:8000
```

### Start the Frontend

From the frontend directory, run:

```bash
npm run dev
```

Open the local URL displayed by Vite in your terminal.

## 🔐 Environment Configuration

Keep API keys and other sensitive configuration outside the source code.

Example `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
```

Use the exact environment variable names required by your backend implementation. Do not upload actual API keys or private credentials to GitHub.

## 📊 Project Development Status

| Module | Current Scope |
|---|---|
| React Frontend | Interview interface |
| FastAPI Backend | Backend API |
| Resume Processing | BERT-based NLP |
| Question Generation | Groq-powered LLM |
| Emotion Detection | CNN-based model |
| Posture Evaluation | Random Forest |
| Voice Analysis | LSTM and MFCC |
| Speech Output | Edge TTS |
| PDF Report | Interview evaluation report |

Update this table as individual modules are completed and tested.

## 🚀 Future Enhancements

- Improve the accuracy of candidate evaluation.
- Add more interview categories and technical domains.
- Improve the quality of AI-generated feedback.
- Enhance voice and facial analysis.
- Introduce more detailed performance analytics.
- Improve report presentation and evaluation summaries.
- Add more interview practice scenarios.

## ⚠️ Limitations

- Model predictions depend on the quality of input data and trained models.
- Facial emotion and posture predictions may not accurately represent a candidate's actual confidence or abilities.
- Voice analysis can be affected by microphone quality and background noise.
- AI-generated questions and feedback may require human review.
- The system should be used as an interview preparation and practice tool, not as the sole basis for real hiring decisions.

## 🔒 Privacy & Responsible AI

I Interviewer processes candidate-related information, including resume and interview input.

Users should be informed about how their information is processed. Resume files, audio, and camera-derived information should be handled securely and retained only when necessary.

AI-generated evaluations should be treated as assistance rather than definitive judgments about a candidate.

## 🎓 Learning Outcomes

Through this project, we explore and apply:

- Full-stack web application development.
- REST API development using FastAPI.
- Natural Language Processing with BERT.
- Deep Learning using CNN and LSTM.
- Machine Learning using Random Forest.
- Audio processing and MFCC feature extraction.
- Integration of LLM APIs using Groq.
- Speech generation using Edge TTS.
- Integration of multiple AI/ML components into one application.

## 👨‍💻 Project Purpose

I Interviewer is developed as an AI-focused software engineering project to explore how multiple machine learning and AI technologies can work together to create a practical interview preparation platform.

**Practice Smarter. Improve Continuously. Interview Better.**
