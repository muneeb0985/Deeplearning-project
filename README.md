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
