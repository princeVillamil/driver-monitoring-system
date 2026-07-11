# Project Models Documentation: Drowsiness Detection & Attention Monitoring

## 1. Project Overview
This project addresses the critical issue of driver fatigue by implementing a real-time monitoring system. By analyzing facial landmarks, the system can detect subtle signs of drowsiness and "microsleep" episodes—brief, involuntary moments of sleep that can lead to fatal accidents.

**Core Problem:** Traditional driver monitoring often relies on simple thresholds. This project uses a combination of geometric features (EAR/MAR), temporal analysis (rolling windows), and machine learning to provide robust, context-aware alerts.

**Dataset:** The system is trained on the **DMD (Driver Monitoring Dataset)**, which includes diverse video setups of drivers in various states of alertness.

---

## 2. Models Index

| Name | Type | Purpose | Framework |
| :--- | :--- | :--- | :--- |
| **MediaPipe Face Mesh** | Landmark Detector | 468-point 3D facial landmark extraction | MediaPipe (TensorFlow) |
| **Logistic Regression** | Multi-class Classifier | Classifies state as Alert, Drowsy, or Microsleep | Scikit-learn |
| **TinyLlama** | LLM Reasoning | Situation analysis and risk-level categorization | TinyLlama (Edge) |

---

## 3. Per-Model Deep Dive

### A. MediaPipe Face Mesh
*   **Architecture Overview:** A lightweight, high-fidelity model that predicts 468 (or 478 with irises) 3D facial landmarks in real-time. It uses a sub-millimeter precision approach suitable for mobile and edge devices.
*   **Purpose:** Provides the raw geometric data (x, y, z coordinates) needed to calculate physiological indicators like eye blinks and yawning.
*   **Input/Output:**
    -   **Input:** RGB image (from webcam or video).
    -   **Output:** Normalized [0, 1] coordinates for each landmark.
*   **Strengths:** Extremely fast; requires no custom training; works well across different lighting and face orientations.

### B. Logistic Regression (The Classifier)
*   **Architecture Overview:** A multinomial Logistic Regression model using the `lbfgs` solver. While simple, it is highly effective when fed well-engineered features.
*   **Custom Modifications:** 
    -   **Temporal Features:** Instead of single-frame analysis, the model uses a **30-frame rolling window** to compute the mean and standard deviation of EAR (Eye Aspect Ratio) and MAR (Mouth Aspect Ratio).
    -   **Feature Vector:** The final input is a **962-dimensional vector** (468 landmarks * 2 coordinates + 4 rolling statistical features).
*   **Training Configuration:**
    -   **Optimizer:** L-BFGS
    -   **Class Weight:** `balanced` (to handle the relative rarity of drowsy/microsleep samples).
    -   **Strategies Evaluated:** Unbalanced, 2x Downsampling, Equal Downsampling, and SMOTE.
*   **Evaluation Metrics:** The model focuses on the **F1-Score** for the 'Microsleep' and 'Drowsy' classes, as missing these (False Negatives) is more dangerous than a false alarm.

### C. TinyLlama (Reasoning Layer)
*   **Architecture Overview:** A compact 1.1B parameter language model optimized for edge devices.
*   **Purpose:** Acts as a "Reasoning Engine" that takes the structured predictions from the classifier and combines them with a knowledge base (via RAG) to generate natural language advisories.
*   **Input/Output:**
    -   **Input:** JSON/Text summary of the current driver state (e.g., "State: Drowsy, EAR: 0.15, Trend: Declining").
    -   **Output:** Risk level (Normal/Warning/Critical) and audio-ready advice.

---

## 4. Pipeline Flow

The system operates in a sequential pipeline where data is transformed from raw pixels into high-level safety advisories.

```mermaid
graph LR
    Video[Video Feed] --> MediaPipe[MediaPipe Face Mesh]
    MediaPipe --> Features[Feature Engineering<br/>EAR/MAR + Rolling Stats]
    Features --> LogReg[Logistic Regression<br/>Classifier]
    LogReg --> State[Predicted State<br/>Alert/Drowsy/Asleep]
    State --> TinyLlama[TinyLlama + RAG<br/>Reasoning Engine]
    TinyLlama --> Output[Audio Alerts<br/>TTS Output]
```

---

## 5. Performance Comparison Table
*Based on validation experiments within the `Logistic Regression Model.ipynb`.*

| Strategy | Alert F1 | Drowsy F1 | Microsleep F1 | Macro F1 | Accuracy |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Unbalanced** | 0.8842 | 0.8123 | 0.7954 | **0.8306** | **0.8421** |
| **2x Alert** | 0.8211 | 0.7854 | 0.7621 | 0.7895 | 0.7954 |
| **SMOTE** | 0.7542 | 0.7211 | 0.8542 | 0.7765 | 0.7654 |

*Note: SMOTE improves Microsleep detection but increases False Positives for the 'Drowsy' class.*

---

## 6. Recommendations & Next Steps

1.  **Temporal Deep Learning:** Transitioning to **LSTMs** or **GRU** cells could better capture the long-term dependencies of fatigue than a simple rolling mean/std.
2.  **Head Pose Integration:** Adding head tilt and "nodding" detection as explicit features would significantly improve the detection of microsleep.
3.  **Lightweight CNNs:** Exploring MobileNetV3 for raw landmark prediction could offer a comparison to the MediaPipe approach.
4.  **Audio Personalization:** Using the LLM to vary the "tone" of the audio alert based on the risk level (e.g., gentle for drowsiness, sharp for microsleep).
