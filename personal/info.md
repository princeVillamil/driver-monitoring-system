# Drowsiness Detection & Attention Monitoring Project

This project is a real-time system designed to monitor driver alertness and provide feedback to prevent accidents caused by drowsiness or microsleep. It is designed to run on edge hardware (Raspberry Pi) for low-latency, privacy-focused monitoring.

## Core Objective
The system uses computer vision and machine learning to classify a driver's state into one of three categories:
- **Alert**: The driver is fully awake and attentive.
- **Drowsy**: Signs of tiredness (e.g., frequent yawning, drooping eyelids).
- **Microsleep**: Short episodes of sleep lasting a few seconds, which are extremely dangerous while driving.

## System Architecture

### 1. Input Layer (Hardware)
- **Raspberry Pi Camera Module**: Captures real-time video.
- **OpenCV**: Handles video capture at **30 to 60 FPS**.
- **Frame Processing**: Analyzes every frame for continuous monitoring without sampling gaps.

### 2. Computer Vision Layer (MediaPipe Face Mesh)
- **Landmark Extraction**: Uses MediaPipe to extract **468 facial landmarks**.
- **Feature Calculation**:
    - **EAR (Eye Aspect Ratio)**: Detects eye closure (Threshold: 0.2 to 0.3).
    - **Mouth Openness**: Detects yawning.
    - **Head Pose Estimation**: Detects nodding or head tilt behaviors.
- **Data Structuring**: Packages these features into a structured vector for real-time analysis.

### 3. LLM Reasoning Layer (TinyLlama & RAG)
- **Edge LLM**: **TinyLlama** runs locally on the Raspberry Pi.
- **RAG (Retrieval Augmented Generation)**: Enhances reasoning using a knowledge base of **Driver Fatigue Studies (PDF Dataset)** and embeddings.
- **Context-Aware Analysis**: Converts CV data into JSON/Text format for the LLM to perform situation analysis and risk classification (Normal, Warning, Critical).

### 4. Output Layer (Audio-Only Alert System)
- **Alert Decision Engine**: Determines when to trigger alarms based on state and risk level.
- **Suppression System**: Includes a cooldown timer to prevent repetitive or annoying notifications.
- **TTS (Text-to-Speech)**: Converts alerts into audio warnings (Speaker/Earphones), requiring no visual UI for the driver.

## Technical Stack
- **Hardware**: Raspberry Pi, Raspberry Pi Camera Module.
- **Computer Vision**: MediaPipe Face Mesh, OpenCV.
- **Machine Learning**: Scikit-learn (Logistic Regression), TinyLlama (Local LLM).
- **Reasoning**: RAG with PDF-based knowledge embeddings.
- **Output**: TTS Engine for audio-only feedback.

## Project Pipeline
1.  **Dataset Collection**: Landmarks are extracted from the **DMD (Driver Monitoring Dataset)**.
2.  **Preprocessing**: Features like EAR, MAR, and Head Pose are calculated and normalized.
3.  **Modeling**: A Logistic Regression classifier and a temporal rolling window handle state prediction.
4.  **Edge Inference**: The system runs live on a Raspberry Pi, combining CV triggers with LLM-based RAG reasoning to provide context-aware safety advisories.

## Key Insights
- **Temporal Awareness**: Uses rolling windows to distinguish between natural blinks and true drowsiness.
- **Local & Private**: All processing (CV and LLM) happens locally on the edge device; no data is sent to the cloud.
- **Safety First**: The RAG system ensures that advisories are grounded in actual driver fatigue research.
