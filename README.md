# 🎙️ I Interviewer

### AI-Powered Mock Interview & Candidate Evaluation System

<p align="center">
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Python-AI%2FML-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/BERT-NLP-orange?style=for-the-badge" alt="BERT">
  <img src="https://img.shields.io/badge/CNN-Deep%20Learning-red?style=for-the-badge" alt="CNN">
  <img src="https://img.shields.io/badge/Random%20Forest-Machine%20Learning-228B22?style=for-the-badge" alt="Random Forest">
  <img src="https://img.shields.io/badge/LSTM-Voice%20Analysis-8A2BE2?style=for-the-badge" alt="LSTM">
  <img src="https://img.shields.io/badge/Status-In%20Development-yellow?style=for-the-badge" alt="In Development">
</p>

<p align="center">
  <strong>AI Interview Simulation · Resume Intelligence · Voice Analysis · Emotion Detection · Performance Evaluation</strong>
</p>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Proposed Solution](#-proposed-solution)
- [Project Objectives](#-project-objectives)
- [Key Features](#-key-features)
- [AI and Machine Learning Components](#-ai-and-machine-learning-components)
- [System Architecture](#️-system-architecture)
- [Application Workflow](#-application-workflow)
- [Technology Stack](#️-technology-stack)
- [Project Structure](#-project-structure)
- [Installation and Setup](#️-installation-and-setup)
- [Environment Configuration](#-environment-configuration)
- [Running the Application](#️-running-the-application)
- [Project Development Status](#-project-development-status)
- [Future Enhancements](#-future-enhancements)
- [Limitations](#️-limitations)
- [Privacy and Responsible AI](#-privacy-and-responsible-ai)
- [Learning Outcomes](#-learning-outcomes)

---

## 📌 Overview

**I Interviewer** is an AI-powered mock interview platform designed to simulate an interview environment and evaluate candidate performance using multiple Artificial Intelligence and Machine Learning components.

Traditional interview preparation platforms often focus mainly on technical knowledge and written answers. However, real interviews involve several other factors, including communication, speaking performance, facial expressions, body posture, and the ability to explain concepts clearly.

I Interviewer aims to provide a broader interview practice experience by combining:

- Resume analysis using BERT-based Natural Language Processing.
- AI-generated interview questions using a Groq-powered LLM.
- Voice-based interview interaction.
- Facial emotion analysis using a CNN model.
- Posture evaluation using a Random Forest model.
- Voice analysis using an LSTM-based model and MFCC features.
- PDF-based interview performance reporting.

The platform brings these components together through a React frontend and a FastAPI backend.

The goal is to help candidates practice interviews, understand different aspects of their performance, and receive structured AI-assisted feedback.

### Project Highlights

| Component | Technology |
|---|---|
| Frontend | React.js |
| Frontend Build Tool | Vite |
| Backend | FastAPI |
| Programming Language | Python |
| Resume Processing | BERT |
| AI Question Generation | Groq LLM |
| Facial Emotion Detection | CNN |
| Posture Evaluation | Random Forest |
| Voice Analysis | LSTM |
| Audio Feature Extraction | MFCC |
| Speech Generation | Edge TTS |
| Report Generation | PDF |

---

## 🎯 Problem Statement

Preparing for technical interviews can be challenging because candidates often lack access to realistic interview practice and structured feedback.

Traditional preparation methods usually focus on technical knowledge and written answers while overlooking other important aspects of interview performance.

Some common challenges include:

- Limited opportunities to practice realistic interviews.
- Difficulty evaluating communication and speaking performance.
- Lack of structured feedback on interview responses.
- Limited awareness of facial expressions during interviews.
- Difficulty identifying posture-related habits.
- Lack of personalized questions based on resume information.
- No centralized report covering multiple aspects of interview performance.

These challenges make it difficult for candidates to understand their strengths and identify areas that need improvement.

### Proposed Solution

I Interviewer provides an AI-assisted interview environment where candidates can participate in mock interviews and receive feedback through different AI and ML components.

The platform evaluates multiple aspects of an interview:

1. **Resume Analysis:** Processes candidate resume information using BERT-based NLP.
2. **AI Interview Questions:** Uses a Groq-powered LLM to generate relevant interview questions and feedback.
3. **Voice Interaction:** Supports voice-based interview communication.
4. **Emotion Analysis:** Uses a CNN-based model to analyze facial emotion.
5. **Posture Evaluation:** Uses a Random Forest model to evaluate posture-related information.
6. **Voice Analysis:** Uses an LSTM-based model with MFCC audio features.
7. **Performance Report:** Generates a PDF report containing available interview evaluation results.

The main objective is to provide a more complete interview practice experience instead of focusing only on written answers.

---

## 🎯 Project Objectives

The primary objectives of I Interviewer are:

- Develop an interactive AI-powered mock interview platform.
- Process candidate resumes using NLP techniques.
- Generate interview questions based on candidate information.
- Support voice-based interview interaction.
- Apply deep learning for facial emotion classification.
- Use machine learning for posture-related evaluation.
- Analyze audio features using MFCC and LSTM.
- Generate AI-assisted interview feedback.
- Combine multiple evaluation components into one platform.
- Generate downloadable PDF interview reports.
- Provide candidates with useful insights for interview preparation.

---

## ✨ Key Features

### 1. Resume-Based Interview Preparation

The system processes candidate resume information to support personalized interview preparation.

**Main capabilities:**

- Processes candidate resume information.
- Uses BERT-based NLP for contextual text processing.
- Helps identify relevant candidate skills and information.
- Supports interview question generation based on candidate information.

**Technology:** BERT and Natural Language Processing.

### 2. AI-Generated Interview Questions

The platform integrates a Groq-powered Large Language Model to generate interview questions and feedback.

**Main capabilities:**

- Generates interview questions using candidate information.
- Supports personalized interview preparation.
- Produces AI-generated feedback.
- Helps candidates practice technical and general interview questions.

**Technology:** Groq LLM.

### 3. Voice-Based Interview Interaction

The system supports voice-based communication during the mock interview.

**Main capabilities:**

- Supports spoken interview interaction.
- Processes candidate audio responses.
- Integrates speech-related processing.
- Uses Edge TTS for speech output.

**Speech Configuration:**

| Parameter | Value |
|---|---|
| TTS Library | Edge TTS |
| Voice | `en-US-GuyNeural` |
| Output | Generated speech |

### 4. Facial Emotion Analysis

The platform uses a Convolutional Neural Network (CNN) model for facial emotion classification.

**Main capabilities:**

- Processes facial information.
- Uses a trained CNN model for emotion prediction.
- Provides emotion-related information as part of the interview evaluation.

**Model File:** `.h5`

**Technology:** CNN and Deep Learning.

### 5. Posture Evaluation

The system uses a Random Forest machine learning model to evaluate posture-related information.

**Main capabilities:**

- Processes posture-related input information.
- Applies a trained Random Forest model.
- Provides posture-based assessment as part of the overall evaluation.

**Technology:** Random Forest.

### 6. Voice Analysis

The platform uses an LSTM-based model to process voice-related information.

Audio features are extracted using MFCC (Mel-Frequency Cepstral Coefficients) before being used in the voice analysis pipeline.

**Audio Configuration:**

| Parameter | Value |
|---|---|
| Model | LSTM |
| Feature Extraction | MFCC |
| Sampling Rate | 22,050 Hz |
| Input | Audio features |

**Main capabilities:**

- Extracts audio features using MFCC.
- Processes audio features through an LSTM-based model.
- Provides voice-related analysis for interview evaluation.

### 7. Interview Performance Report

The system generates a PDF report containing available interview evaluation results.

**Main capabilities:**

- Combines available evaluation information.
- Presents interview performance results.
- Provides a structured summary for candidate review.
- Generates a PDF report.

The report helps candidates review their interview performance and identify areas that may need improvement.

---

## 🧠 AI and Machine Learning Components

I Interviewer combines different AI and ML approaches, with each component responsible for a specific part of the interview evaluation process.

| Component | Technology | Purpose |
|---|---|---|
| Resume Processing | BERT | Contextual NLP processing of resume information |
| Question Generation | Groq LLM | Generates interview questions and feedback |
| Emotion Detection | CNN | Facial emotion classification |
| Posture Evaluation | Random Forest | Posture-related assessment |
| Voice Analysis | LSTM | Audio feature-based analysis |
| Audio Feature Extraction | MFCC | Extracts meaningful audio features |
| Speech Output | Edge TTS | Converts generated text into speech |
| Report Generation | PDF Generation | Creates interview evaluation reports |

### Understanding the AI Components

**BERT — Natural Language Processing**

BERT is used for contextual text processing. It helps the resume processing component understand candidate information and supports the preparation of relevant interview questions.

**Groq LLM — Generative AI**

The Groq-powered language model is used to generate interview questions and AI-assisted feedback.

**CNN — Deep Learning**

The Convolutional Neural Network processes facial information for emotion classification using the trained `.h5` model.

**Random Forest — Machine Learning**

The Random Forest model processes posture-related information and provides an assessment based on its trained patterns.

**LSTM — Sequential Data Processing**

The Long Short-Term Memory model is used for voice-related analysis. It works with audio features extracted through MFCC.

**MFCC — Audio Feature Extraction**

MFCC converts audio signals into numerical features that can be used by machine learning and deep learning models.

---

## 🏗️ System Architecture

The application follows a frontend-backend architecture in which the React frontend communicates with the FastAPI backend.

The backend coordinates resume processing, AI question generation, voice processing, facial emotion detection, posture evaluation, and report generation.

### High-Level Architecture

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

### Architecture Components

| Component | Responsibility |
|---|---|
| React Frontend | Provides the candidate-facing interview interface |
| FastAPI Backend | Handles application requests and coordinates backend operations |
| Resume Processing | Processes candidate resume information |
| BERT | Supports contextual resume text processing |
| Groq LLM | Generates interview questions and feedback |
| Voice Processing | Handles audio-related processing |
| MFCC | Extracts audio features |
| LSTM | Performs voice-related analysis |
| Edge TTS | Generates speech output |
| CNN Model | Performs facial emotion classification |
| Random Forest | Performs posture-related evaluation |
| Report Generation | Produces the interview performance PDF |

---

## 🔄 Application Workflow

The application follows a sequence of steps to process candidate information and generate an interview evaluation.

### Step-by-Step Workflow

1. **Candidate Access:** The candidate opens the interview platform through the React frontend.
2. **Resume Processing:** Candidate resume information is processed using the NLP component.
3. **Interview Preparation:** The Groq-powered LLM generates relevant interview questions.
4. **Interview Session:** The candidate participates in a voice-based mock interview.
5. **Voice Processing:** Audio information is processed using the voice analysis pipeline.
6. **Emotion Detection:** The CNN model analyzes facial information.
7. **Posture Evaluation:** The Random Forest model evaluates posture-related information.
8. **Performance Evaluation:** Available results are combined for assessment.
9. **Report Generation:** The system generates a PDF interview report.
10. **Candidate Review:** The candidate reviews the available evaluation results and feedback.

### Workflow Diagram

```mermaid
flowchart TD
    A[Start Interview] --> B[Upload or Provide Resume]
    B --> C[Resume Processing with BERT]
    C --> D[Generate Interview Questions]
    D --> E[Groq LLM]
    E --> F[Start Mock Interview]

    F --> G[Voice Interaction]
    F --> H[Facial Emotion Analysis]
    F --> I[Posture Evaluation]

    G --> J[MFCC Feature Extraction]
    J --> K[LSTM Voice Analysis]

    H --> L[CNN Emotion Prediction]
    I --> M[Random Forest Prediction]

    K --> N[Collect Evaluation Results]
    L --> N
    M --> N

    N --> O[Generate Performance Report]
    O --> P[PDF Report]
    P --> Q[End Interview]
```

---

## 🛠️ Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React.js | Frontend application development |
| Vite | Development server and build tool |
| JavaScript | Frontend programming |
| CSS | User interface styling |

### Backend

| Technology | Purpose |
|---|---|
| Python | Backend and AI/ML development |
| FastAPI | REST API development |
| Uvicorn | ASGI application server |

### Artificial Intelligence and Machine Learning

| Technology | Purpose |
|---|---|
| BERT | Resume-related NLP processing |
| CNN | Facial emotion classification |
| Random Forest | Posture-related evaluation |
| LSTM | Voice-related analysis |
| Groq LLM | Interview question generation and feedback |

### Speech and Audio Processing

| Technology | Purpose |
|---|---|
| Edge TTS | Text-to-speech generation |
| MFCC | Audio feature extraction |
| Audio Processing | Preparation of audio input for analysis |

### Model Resources

| Model Resource | Usage |
|---|---|
| `.h5` model | CNN-based emotion detection |
| Trained Random Forest model | Posture evaluation |
| LSTM model | Voice analysis |
| BERT resources | Resume-related NLP processing |

---

## 📂 Project Structure

The following structure is illustrative and should be adjusted to match the actual repository.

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
│   │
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
│   │
│   ├── main.py
│   └── requirements.txt
│
├── .gitignore
└── README.md
```

### Module Responsibilities

| Module | Responsibility |
|---|---|
| `frontend/` | Contains the React application and user interface |
| `backend/` | Contains FastAPI endpoints and backend application logic |
| `models/` | Stores trained machine learning and deep learning model files |
| `resume_processing/` | Handles resume-related NLP processing |
| `voice_processing/` | Handles audio processing and voice analysis |
| `emotion_detection/` | Contains facial emotion detection functionality |
| `posture_detection/` | Contains posture evaluation functionality |
| `report_generation/` | Handles interview report generation |
| `main.py` | FastAPI application entry point |
| `requirements.txt` | Python backend dependencies |
| `package.json` | Frontend dependencies and scripts |
| `.gitignore` | Excludes unnecessary and sensitive files |

---

## ⚙️ Installation and Setup

Follow these steps to configure the project locally.

### Prerequisites

Make sure the following tools are installed:

- Python 3.10 or later.
- Node.js and npm.
- Git.
- A Groq API key.
- Required model files and resources.

### 1. Clone the Repository

Replace the example URL with your actual GitHub repository URL.

```bash
git clone <YOUR_REPOSITORY_URL>
```

Navigate to the project directory:

```bash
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

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Make sure the required AI/ML model files are available in their expected directories.

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install the frontend dependencies:

```bash
npm install
```

---

## 🔐 Environment Configuration

Keep API keys and other sensitive configuration outside the source code.

Create a `.env` file inside the backend directory if that is where your application loads its environment configuration.

Example:

```env
GROQ_API_KEY=your_groq_api_key
```

Use the exact environment variable names expected by your backend implementation.

**Security recommendations:**

- Never commit your `.env` file to GitHub.
- Do not expose API keys in frontend source code.
- Keep private model resources and credentials secure.
- Use environment variables for sensitive configuration.
- Add `.env` and other sensitive files to `.gitignore`.

Example `.gitignore` entries:

```gitignore
# Environment variables
.env
.env.*

# Python
venv/
__pycache__/
*.pyc

# Node.js
node_modules/
dist/

# Local development
.vscode/
.DS_Store
```

---

## ▶️ Running the Application

The frontend and backend should run in separate terminals.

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

Vite will display the local frontend URL in the terminal.

Open that URL in your browser to access the application.

### Application Architecture at Runtime

```text
              REACT FRONTEND
                    |
                    | HTTP Requests
                    v
              FASTAPI BACKEND
                    |
          +---------+---------+
          |         |         |
          v         v         v
       RESUME    INTERVIEW   ANALYSIS
       PROCESS    LOGIC      MODULES
          |         |         |
          +---------+---------+
                    |
                    v
             EVALUATION DATA
                    |
                    v
              PDF REPORT
```

---

## 📊 Project Development Status

The project combines several AI/ML components into one interview preparation platform.

The following table summarizes the current implementation scope. Update individual statuses as modules are completed and tested.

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

---

## 🚀 Future Enhancements

The project can be extended with additional features to improve the interview experience and evaluation process.

- [ ] **Advanced Resume Analysis:** Improve skill extraction and candidate profile understanding.
- [ ] **More Interview Categories:** Add software engineering, data science, AI/ML, cybersecurity, and other interview domains.
- [ ] **Adaptive Question Generation:** Generate follow-up questions based on previous candidate responses.
- [ ] **Improved AI Feedback:** Provide more detailed and structured feedback for interview answers.
- [ ] **Voice Analytics:** Add more detailed analysis of speech clarity, pauses, and speaking patterns.
- [ ] **Enhanced Emotion Detection:** Improve facial analysis performance under different lighting conditions.
- [ ] **Improved Posture Analysis:** Enhance posture evaluation and feedback.
- [ ] **Interview Performance Dashboard:** Display performance trends and evaluation summaries.
- [ ] **Detailed PDF Reports:** Include structured feedback and recommendations.
- [ ] **Interview History:** Allow candidates to review previous interview sessions.
- [ ] **Multiple Interview Modes:** Support technical, behavioral, and HR interview simulations.
- [ ] **Evaluation Improvements:** Validate model predictions and improve evaluation reliability.

---

## ⚠️ Limitations

Although I Interviewer combines multiple AI and machine learning techniques, some limitations should be considered.

- Model predictions depend on the quality of input data and trained models.
- Facial emotion predictions cannot reliably determine a candidate's actual feelings, confidence, or personality.
- Posture predictions may be affected by camera position, lighting, and body visibility.
- Voice analysis can be affected by microphone quality, background noise, and recording conditions.
- AI-generated questions and feedback may contain inaccurate or incomplete information.
- Resume processing depends on the quality and structure of the provided resume.
- The quality of evaluation depends on the accuracy and reliability of individual models.

The platform should be treated as an interview preparation and practice tool, not as the sole basis for real hiring decisions.

---

## 🔒 Privacy and Responsible AI

I Interviewer processes candidate-related information, including resume content and interview input.

Responsible handling of this information is important.

The following practices should be considered:

- Inform candidates about the information being processed.
- Protect uploaded resumes and interview-related data.
- Secure audio and camera-derived information.
- Avoid retaining personal information longer than necessary.
- Do not expose candidate information to unauthorized users.
- Clearly communicate that AI-generated evaluations may contain errors.
- Allow human review of important evaluation results.

AI-generated feedback should be treated as assistance rather than a definitive judgment about a candidate's abilities.

---

## 🎓 Learning Outcomes

Through this project, we explore and apply different concepts in software engineering, artificial intelligence, and machine learning.

### Artificial Intelligence and NLP

- Understanding Natural Language Processing.
- Working with BERT-based text processing.
- Integrating Large Language Models through Groq.
- Generating interview questions using AI.
- Designing AI-assisted feedback workflows.

### Deep Learning and Machine Learning

- Understanding Convolutional Neural Networks.
- Applying CNN models for facial emotion classification.
- Working with Random Forest classifiers.
- Understanding LSTM-based sequential data processing.
- Integrating trained models into an application.

### Audio and Speech Processing

- Understanding audio signal processing.
- Extracting audio features using MFCC.
- Processing audio features for machine learning.
- Integrating text-to-speech functionality using Edge TTS.

### Full-Stack Development

- Developing frontend interfaces using React.
- Building REST APIs using FastAPI.
- Connecting frontend and backend applications.
- Integrating multiple AI/ML components.
- Generating structured PDF reports.

### Software Engineering

- Designing a modular application architecture.
- Organizing backend and frontend components.
- Managing model resources and dependencies.
- Integrating multiple technologies into one application.
- Understanding privacy and responsible AI considerations.

---

## 👨‍💻 Project Purpose

I Interviewer is developed as an AI-focused software engineering project to explore how multiple machine learning and AI technologies can work together to create a practical interview preparation platform.

By combining resume processing, AI-generated questions, voice analysis, facial emotion detection, posture evaluation, and performance reporting, the project aims to provide candidates with a broader understanding of their interview practice.

---

<p align="center">
  <strong>AI · NLP · Deep Learning · Machine Learning · Interview Intelligence</strong>
</p>

<p align="center">
  <em>Practice Smarter. Improve Continuously. Interview Better. 🎙️</em>
</p>

<p align="center">
  ⭐ If you find this project interesting, consider giving the repository a star!
</p>
