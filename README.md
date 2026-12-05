# I Interviewer 🎙️🤖

<div align="center">

<img src="https://img.shields.io/badge/React-Vite-blue" alt="React">
<img src="https://img.shields.io/badge/Python-3.x-yellow" alt="Python">
<img src="https://img.shields.io/badge/Computer_Vision-CNN-green" alt="Computer Vision">
<img src="https://img.shields.io/badge/NLP-BERT-orange" alt="BERT">
<img src="https://img.shields.io/badge/AI-LLM-purple" alt="LLM">
<img src="https://img.shields.io/badge/Status-In_Development-yellow" alt="Status">

</div>

<p align="center">
  An AI-powered mock interview platform that observes, listens, and evaluates candidates by combining computer vision, speech processing, and large language models to simulate a realistic interview experience.
</p>

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Development Status](#development-status)
- [Motivation](#motivation)

## Overview

I Interviewer is an AI-powered mock interview platform designed to simulate real-world interview scenarios through multiple AI-driven evaluation techniques.

Unlike traditional interview preparation tools that focus primarily on question-and-answer interactions, this platform combines computer vision, natural language processing (NLP), and generative AI to evaluate candidates across different aspects of an interview.

It captures live video and audio input, analyzes posture and spoken responses, generates relevant interview questions, and provides feedback based on the candidate's performance.

## Features

- **Live Camera Feed:** Captures and monitors the candidate's video feed throughout the interview session.

- **Real-Time Posture Detection:** Identifies and flags potential posture-related issues using a trained computer vision model.

- **Voice Recording and Transcription:** Captures spoken responses through the microphone and processes audio input for transcription and analysis.

- **BERT-Based Response Evaluation:** Analyzes candidate responses using a fine-tuned BERT model to evaluate the content and relevance of answers.

- **LLM-Powered Question Generation:** Dynamically generates interview questions and relevant follow-up questions based on the interview flow.

- **AI-Generated Feedback:** Provides feedback based on the candidate's responses and interview performance.

- **Live Prediction Pipeline:** Processes incoming data and performs real-time model inference during the interview rather than relying exclusively on post-interview analysis.

- **Interactive Dashboard:** Presents interview results and evaluation insights through a dedicated dashboard after the session.

## Tech Stack

### Frontend
- **React (Vite):** Used to build the interactive user interface and interview experience.
- **WebSockets:** Enables real-time communication between the frontend and backend.

### Backend and Machine Learning
- **Python:** Primary programming language for backend processing and AI model integration.
- **CNN:** Used for posture detection and computer vision-based analysis.
- **BERT:** Used for natural language processing and candidate response evaluation.
- **LLM Integration:** Handles dynamic interview question generation and AI-powered feedback.

### Communication and Integration
- **REST API:** Connects the React frontend with the Python-based backend and machine learning components.
- **WebSockets:** Supports real-time data exchange during interview sessions.

## Project Structure

| File | Purpose |
|---|---|
| `CameraFeed.jsx` | Handles live video capture through the browser's camera. |
| `MicRecorder.jsx` | Captures and streams audio input from the candidate's microphone. |
| `Interview.jsx` / `QuestionBox.jsx` | Manages the core interview workflow and displays interview questions. |
| `Dashboard.jsx` | Displays post-interview results and evaluation insights. |
| `cnn.py` | Implements the CNN-based posture and computer vision model. |
| `Bert1.py` | Handles BERT-based evaluation of candidate responses. |
| `llm.py` | Manages LLM-powered question generation and feedback logic. |
| `live_predict.py` | Implements the real-time prediction and inference pipeline. |
| `posture1.py` | Handles posture detection and related analysis. |
| `voice.py` | Manages voice processing and audio-related operations. |
| `socket.jsx` / `api.jsx` | Handles communication between the frontend and backend through WebSockets and REST APIs. |

## Development Status

<badge>🚧 Actively in Development</badge>

The core machine learning and processing components have been implemented, including:

- Posture detection using computer vision.
- BERT-based candidate response evaluation.
- Real-time prediction and inference pipeline.
- Voice recording and audio capture.

Further development is focused on refining the user interface, improving individual components, and completing end-to-end integration to deliver a seamless interview experience.

## Motivation

This project was developed to explore how computer vision, natural language processing, and generative AI can work together within a unified, real-time evaluation system.

The goal is to move beyond conventional chatbot-based interview platforms by introducing a more comprehensive evaluation approach that considers multiple aspects of candidate performance, including posture, spoken responses, and answer content.

By combining these technologies, I Interviewer aims to create a more interactive and realistic interview preparation experience.
