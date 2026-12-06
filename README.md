
# 🎙️ I Interviewer

### AI-Powered Mock Interview & Candidate Evaluation Platform

<div align="center">

<img src="https://img.shields.io/badge/React-Vite-blue?style=flat-square&logo=react&logoColor=white" alt="React" />
<img src="https://img.shields.io/badge/Python-3.x-yellow?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Computer_Vision-CNN-green?style=flat-square" alt="Computer Vision" />
<img src="https://img.shields.io/badge/NLP-BERT-orange?style=flat-square" alt="BERT" />
<img src="https://img.shields.io/badge/AI-LLM-purple?style=flat-square" alt="LLM" />
<img src="https://img.shields.io/badge/Status-In_Development-yellow?style=flat-square" alt="Development Status" />

</div>

<p align="center">
An AI-powered mock interview platform that observes, listens, and evaluates candidates by combining computer vision, speech processing, natural language processing, and large language models to simulate a realistic interview experience.
</p>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [System Workflow](#-system-workflow)
- [Application Architecture](#-application-architecture)
- [Project Structure](#-project-structure)
- [Development Status](#-development-status)
- [Project Objectives](#-project-objectives)
- [Key Learning Outcomes](#-key-learning-outcomes)
- [Future Enhancements](#-future-enhancements)
- [Motivation](#-motivation)
- [Disclaimer](#-disclaimer)

---

## 🎯 Overview

**I Interviewer** is an AI-powered mock interview platform designed to simulate real-world interview scenarios through multiple AI-driven evaluation techniques.

Unlike traditional interview preparation tools that focus primarily on question-and-answer interactions, this platform combines **Computer Vision, Natural Language Processing (NLP), Speech Processing, and Generative AI** to evaluate candidates across different aspects of an interview.

The system captures live video and audio input, analyzes posture and spoken responses, generates relevant interview questions, and provides AI-powered feedback based on the candidate's performance.

The primary goal is to create a more interactive interview preparation experience by evaluating not only what candidates say but also incorporating visual and audio-based analysis.

---

## 🚀 Key Features

### 🎥 Computer Vision & Posture Analysis

- **Live Camera Feed:** Captures the candidate's video feed through the browser's camera during interview sessions.
- **Real-Time Posture Detection:** Uses a trained CNN-based computer vision model to identify and flag potential posture-related issues.
- **Visual Analysis:** Processes camera input to perform posture-related analysis.
- **Live Prediction Pipeline:** Supports model inference during the interview session rather than relying exclusively on post-interview processing.

### 🎤 Voice Recording & Speech Processing

- **Microphone Integration:** Captures spoken responses using the candidate's microphone.
- **Voice Recording:** Records audio input during interview sessions.
- **Audio Processing:** Processes captured audio for transcription and further analysis.
- **Response Analysis:** Makes spoken responses available for NLP-based evaluation.

### 🧠 NLP-Based Response Evaluation

- **BERT Integration:** Uses a fine-tuned BERT model to analyze candidate responses.
- **Response Evaluation:** Evaluates the content and relevance of answers.
- **Contextual Analysis:** Uses NLP techniques to understand candidate responses in relation to interview questions.
- **Automated Assessment:** Supports AI-driven evaluation of submitted responses.

### 🤖 LLM-Powered Interview Generation

- **Dynamic Question Generation:** Generates interview questions using large language models.
- **Follow-Up Questions:** Generates relevant follow-up questions based on the interview flow.
- **Interactive Interview Experience:** Supports a more dynamic conversation rather than relying entirely on predefined questions.
- **AI-Generated Feedback:** Provides feedback based on candidate responses and interview performance.

### ⚡ Real-Time Processing & Communication

- **Live Data Processing:** Processes incoming audio and video data during interview sessions.
- **REST API Integration:** Connects the React frontend with Python-based backend services.
- **WebSocket Communication:** Supports real-time communication and data exchange between application components.
- **Model Inference:** Integrates machine learning components into the interview processing pipeline.

### 📊 Interactive Dashboard

- **Interview Results:** Displays post-interview results and evaluation insights.
- **Performance Feedback:** Presents feedback generated through the AI evaluation components.
- **Centralized Results:** Provides a dedicated interface for reviewing interview performance.

---

## 🛠️ Technology Stack

The application combines modern frontend technologies with Python-based machine learning components to build an interactive and AI-powered interview platform.

### Frontend Development

<div align="left">

<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
<img src="https://img.shields.io/badge/WebSockets-Real_Time_Communication-blue?style=flat-square" alt="WebSockets" />

</div>

| Technology | Purpose |
|---|---|
| **React** | Builds the interactive user interface using reusable components. |
| **Vite** | Provides the frontend development and build environment. |
| **WebSockets** | Enables real-time communication between frontend and backend components. |

### Backend & Machine Learning

<div align="left">

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/CNN-Computer_Vision-green?style=flat-square" alt="CNN" />
<img src="https://img.shields.io/badge/BERT-NLP-orange?style=flat-square" alt="BERT" />
<img src="https://img.shields.io/badge/LLM-Generative_AI-purple?style=flat-square" alt="LLM" />

</div>

| Technology | Purpose |
|---|---|
| **Python** | Handles backend processing, machine learning workflows, and AI model integration. |
| **CNN** | Supports computer vision-based posture detection and visual analysis. |
| **BERT** | Performs NLP-based candidate response evaluation. |
| **LLM** | Handles dynamic interview question generation and AI-powered feedback. |

### Communication & Integration

| Technology | Purpose |
|---|---|
| **REST APIs** | Enables communication between the frontend and Python backend services. |
| **WebSockets** | Supports real-time data exchange during interview sessions. |

---

## ⚙️ System Workflow

The platform follows a multi-stage workflow that combines audio processing, visual analysis, NLP, and generative AI.

1. **Interview Initialization:** The candidate starts an interview session through the React application.
2. **Camera & Microphone Access:** The application captures live video and audio input from the candidate.
3. **Visual Processing:** Camera input is processed by the computer vision component for posture-related analysis.
4. **Voice Processing:** Spoken responses are captured and processed for transcription and further analysis.
5. **Response Evaluation:** The BERT-based component analyzes candidate responses in relation to the interview questions.
6. **Question Generation:** The LLM component generates interview questions and relevant follow-up questions.
7. **AI Feedback:** The system generates feedback based on the available interview evaluation results.
8. **Results Presentation:** The dashboard displays interview results and evaluation insights.

---

## 🏗️ Application Architecture

The application is organized into frontend, backend, AI processing, and communication components.

```text
                  ┌─────────────────────────┐
                  │       Candidate         │
                  └────────────┬────────────┘
                               │
                               ▼
                  ┌─────────────────────────┐
                  │      React + Vite       │
                  │                         │
                  │   Interview Interface   │
                  │   Camera Feed           │
                  │   Microphone Recorder   │
                  │   Question Display      │
                  │   Results Dashboard     │
                  └────────────┬────────────┘
                               │
                      REST API / WebSockets
                               │
                               ▼
                  ┌─────────────────────────┐
                  │     Python Backend      │
                  │                         │
                  │   Request Processing    │
                  │   Audio Processing      │
                  │   AI Model Integration  │
                  └────────────┬────────────┘
                               │
             ┌─────────────────┼─────────────────┐
             │                 │                 │
             ▼                 ▼                 ▼
    ┌────────────────┐ ┌────────────────┐ ┌────────────────┐
    │ Computer Vision│ │ NLP Evaluation │ │ Generative AI  │
    │                │ │                │ │                │
    │ CNN            │ │ BERT           │ │ LLM            │
    │ Posture        │ │ Response       │ │ Questions      │
    │ Detection      │ │ Evaluation     │ │ Feedback       │
    └────────────────┘ └────────────────┘ └────────────────┘
             │                 │                 │
             └─────────────────┼─────────────────┘
                               │
                               ▼
                  ┌─────────────────────────┐
                  │    Interview Results    │
                  │                         │
                  │  Evaluation Insights    │
                  │  AI-Generated Feedback  │
                  └─────────────────────────┘
```

---

## 📂 Project Structure

The following table describes the main frontend and backend files used in the project.

| File | Purpose |
|---|---|
| `CameraFeed.jsx` | Handles live video capture through the browser's camera. |
| `MicRecorder.jsx` | Captures and streams audio input from the candidate's microphone. |
| `Interview.jsx` | Manages the main interview workflow. |
| `QuestionBox.jsx` | Displays interview questions during the session. |
| `Dashboard.jsx` | Displays post-interview results and evaluation insights. |
| `cnn.py` | Implements the CNN-based posture and computer vision model. |
| `Bert1.py` | Handles BERT-based evaluation of candidate responses. |
| `llm.py` | Manages LLM-powered question generation and feedback logic. |
| `live_predict.py` | Implements the real-time prediction and inference pipeline. |
| `posture1.py` | Handles posture detection and related analysis. |
| `voice.py` | Manages voice processing and audio-related operations. |
| `socket.jsx` | Handles WebSocket communication between application components. |
| `api.jsx` | Manages REST API communication with the backend. |

---

## 🚧 Development Status

<img src="https://img.shields.io/badge/Development-Active-yellow?style=flat-square" alt="Development Status" />

**I Interviewer is currently under active development.**

The core machine learning and processing components have been implemented, including:

- [x] CNN-based posture detection component.
- [x] BERT-based candidate response evaluation component.
- [x] Real-time prediction and inference pipeline.
- [x] Voice recording and audio capture functionality.
- [ ] Further refinement of the frontend interface.
- [ ] Improvement of individual AI processing components.
- [ ] Complete end-to-end integration and testing.
- [ ] Refinement of the overall interview experience.

Further development is focused on improving the individual components, refining the user interface, and completing end-to-end integration to deliver a seamless interview experience.

---

## 🎯 Project Objectives

The primary objective of this project is to explore how multiple artificial intelligence technologies can work together to simulate a realistic interview environment.

The project focuses on:

- Combining computer vision and NLP for multi-dimensional candidate evaluation.
- Using CNN-based techniques for posture-related visual analysis.
- Applying BERT for contextual response evaluation.
- Integrating LLMs for dynamic interview question generation.
- Processing audio and video input during interview sessions.
- Developing real-time communication between frontend and backend components.
- Presenting interview insights through an interactive dashboard.

---

## 💡 Key Learning Outcomes

Through this project, I gained practical experience in:

- Building interactive frontend applications using React and Vite.
- Integrating Python-based machine learning components into a web application.
- Working with CNN-based computer vision models.
- Exploring BERT for natural language processing tasks.
- Integrating large language models into application workflows.
- Capturing audio and video input through browser APIs.
- Implementing real-time communication using WebSockets.
- Connecting frontend applications with backend services through REST APIs.
- Designing multi-component AI processing pipelines.
- Integrating different AI technologies into a unified application.

---

## 🔮 Future Enhancements

Potential improvements to extend the platform include:

- **Advanced Interview Personalization:** Generating questions based on job roles, experience levels, and technical domains.
- **Improved Response Evaluation:** Incorporating additional evaluation criteria for answer quality, relevance, and completeness.
- **Enhanced Speech Analysis:** Improving speech transcription and analyzing additional speech-related characteristics.
- **Interview Performance Analytics:** Providing more detailed performance reports and historical progress tracking.
- **Expanded Computer Vision Analysis:** Exploring additional visual indicators for interview-related feedback.
- **Improved Real-Time Experience:** Optimizing audio, video, and model-processing workflows.
- **Comprehensive Evaluation Reports:** Combining different evaluation components into a unified interview performance report.

---

## 🎓 Motivation

This project was developed to explore the practical application of artificial intelligence in interview preparation and candidate evaluation.

Traditional mock interview platforms often focus primarily on the content of spoken answers. However, real-world interviews involve several dimensions, including communication, response relevance, presentation, and overall interaction.

**I Interviewer** explores how computer vision, natural language processing, speech processing, and generative AI can work together within a unified system to provide a more comprehensive and interactive interview preparation experience.

The project also provides practical experience in building an integrated AI application rather than working with individual machine learning models in isolation.

---

## ⚠️ Disclaimer

This application is an experimental interview preparation and feedback tool. Its AI-generated evaluations and posture-related observations are intended for practice and educational purposes only.

The results should not be treated as definitive measures of a candidate's professional ability, personality, or suitability for employment.

---

## 👨‍💻 Author

**Developed as an AI and full-stack development project** to explore the integration of computer vision, natural language processing, speech processing, and generative AI into a real-time interview preparation platform.
