AI Interviewer 🎙️🤖

An AI-powered mock interview platform that watches, listens, and evaluates — combining computer vision, speech processing, and large language models to simulate a real interview experience.

What it does
Live camera feed — monitors the candidate during the interview session
Posture detection — flags posture issues in real time using a trained model
Voice recording & transcription — captures spoken answers via the mic
BERT-based analysis — evaluates response content using a fine-tuned BERT model
LLM-generated questions & feedback — dynamically generates interview questions and follow-ups
Live prediction pipeline — real-time inference during the session, not just post-hoc scoring
Interactive dashboard — review session results after the interview
Tech Stack

Frontend: React (Vite), WebSockets for real-time communication Backend / ML: Python, CNN (posture/vision model), BERT (NLP evaluation), LLM integration for question generation Other: REST API layer connecting the React frontend to the Python ML backend
Project Structure
File	Purpose
CameraFeed.jsx	Handles live video capture in the browser
MicRecorder.jsx	Captures and streams audio input
Interview.jsx / QuestionBox.jsx	Core interview flow and question UI
Dashboard.jsx	Post-interview results view
cnn.py	Posture/vision model
Bert1.py	BERT-based response evaluation
llm.py	LLM question generation / feedback logic
live_predict.py	Real-time inference pipeline
posture1.py	Posture detection logic
voice.py	Voice processing pipeline
socket.jsx / api.jsx	Frontend-backend communication layer
Project Structure
File	Purpose
CameraFeed.jsx	Handles live video capture in the browser
MicRecorder.jsx	Captures and streams audio input
Interview.jsx / QuestionBox.jsx	Core interview flow and question UI
Dashboard.jsx	Post-interview results view
cnn.py	Posture/vision model
Bert1.py	BERT-based response evaluation
llm.py	LLM question generation / feedback logic
live_predict.py	Real-time inference pipeline
posture1.py	Posture detection logic
voice.py	Voice processing pipeline
socket.jsx / api.jsx	Frontend-backend communication layer

Status

🚧 Actively in development — core pipelines (posture detection, BERT evaluation, live prediction, voice capture) are implemented; UI polish and end-to-end integration ongoing.

Motivation

Built to explore how computer vision, NLP, and generative AI can combine into a single real-time evaluation system — going beyond a chatbot Q&A format into something that reads posture, tone, and content together.
