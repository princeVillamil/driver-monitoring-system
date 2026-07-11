# Changes Made to Inference System for macOS Compatibility

I have performed the following modifications to `inference.ipynb` to resolve errors and ensure the system runs on macOS (Apple Silicon).

### 1. File Path & OS Compatibility
*   **The Issue:** The notebook was using Windows-style backslashes (`\`), which macOS does not recognize.
*   **The Change:** Updated `MODEL_PATH` to use forward slashes (`/`).
    *   *Old:* `Models\\LinearSVMModel.joblib`
    *   *New:* `Models/LinearSVMModel.joblib`

### 2. Hardware Access (Webcam)
*   **The Issue:** The code was pointing to a specific MP4 video file path that didn't exist locally.
*   **The Change:** Enabled the local webcam by default.
    *   *Old:* `CAMERA_INDEX = "../Video Dataset/..."`
    *   *New:* `CAMERA_INDEX = 0`

### 3. Critical Dependency Fixes (Version Conflicts)
This resolved the `AttributeError`, `ImportError`, and `RuntimeError` by fixing a version mismatch between NumPy, MediaPipe, and Protobuf.

*   **NumPy Downgrade:** Your system had NumPy 2.3.3. MediaPipe is currently incompatible with NumPy 2.0+ and requires version **< 2.0**.
*   **Specific MediaPipe Version:** Installed `mediapipe==0.10.14`, which is the most stable version for M1/M2 Macs with Python 3.11.
*   **Protobuf Cleanup:** Added logic to uninstall `tensorflow` and `protobuf` before installing MediaPipe to prevent version shadowing that causes "module 'mediapipe' has no attribute 'solutions'".

### 4. Implementation Cell Update
The first code cell in `inference.ipynb` was updated to perform a clean setup:
```python
import sys
# Clean uninstall to prevent version shadowing
!{sys.executable} -m pip uninstall -y mediapipe protobuf tensorflow numpy
# Install stable dependencies
!{sys.executable} -m pip install "numpy<2.0" opencv-python joblib pyzmq
# Install specific MediaPipe for macOS arm64
!{sys.executable} -m pip install mediapipe==0.10.14
```

---
**Note:** Ensure you **Restart the Kernel** in Jupyter after running the installation cell to load the correct versions into memory.

## Architecture: How the Notebooks Interact

The system uses a **Producer-Consumer** architecture to separate the heavy Computer Vision processing from the higher-level Advisory (LLM) logic.

### 1. `inference.ipynb` (The Producer)
*   **Role:** Real-time Vision AI & Feature Extraction.
*   **Function:** 
    *   Captures live video from the webcam.
    *   Uses **MediaPipe** to track landmarks and calculates EAR (Eye Aspect Ratio) and MAR (Mouth Aspect Ratio).
    *   Feeds data into the **Linear SVM Model** to classify states: Alert, Drowsy, or Microsleep.
*   **Communication:** It "pushes" data to a local network port every **30 seconds**.

### 2. `recieve_payload.ipynb` (The Consumer)
*   **Role:** Data Aggregation & Advisory Bridge.
*   **Function:** 
    *   Sits in a "pulling" loop, waiting for data.
    *   Receives the 30-second summary from the Vision AI.
    *   Acts as the hand-off point for an **LLM** to provide personalized advice.
### The Data Payload
Every 30 seconds, the Vision AI sends a JSON object like this:
```json
Received: {'microsleep_events': 2, 'drowsy_events': 3, 'longest_microsleep_frames': 45, 'longest_drowsy_frames': 44, 'drowsy_trend': 24}
{'microsleep_events': 2, 'drowsy_events': 3, 'longest_microsleep_frames': 45, 'longest_drowsy_frames': 44, 'drowsy_trend': 24}
Received: {'microsleep_events': 3, 'drowsy_events': 0, 'longest_microsleep_frames': 90, 'longest_drowsy_frames': 0, 'drowsy_trend': 0}
{'microsleep_events': 3, 'drowsy_events': 0, 'longest_microsleep_frames': 90, 'longest_drowsy_frames': 0, 'drowsy_trend': 0}
Received: {'microsleep_events': 1, 'drowsy_events': 1, 'longest_microsleep_frames': 398, 'longest_drowsy_frames': 76, 'drowsy_trend': -80}
{'microsleep_events': 1, 'drowsy_events': 1, 'longest_microsleep_frames': 398, 'longest_drowsy_frames': 76, 'drowsy_trend': -80}
Received: {'microsleep_events': 0, 'drowsy_events': 3, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 185, 'drowsy_trend': 200}
{'microsleep_events': 0, 'drowsy_events': 3, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 185, 'drowsy_trend': 200}
Received: {'microsleep_events': 0, 'drowsy_events': 0, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 0, 'drowsy_trend': 17}
{'microsleep_events': 0, 'drowsy_events': 0, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 0, 'drowsy_trend': 17}
Received: {'microsleep_events': 0, 'drowsy_events': 0, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 0, 'drowsy_trend': 0}
{'microsleep_events': 0, 'drowsy_events': 0, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 0, 'drowsy_trend': 0}
Received: {'microsleep_events': 0, 'drowsy_events': 1, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 67, 'drowsy_trend': -67}
{'microsleep_events': 0, 'drowsy_events': 1, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 67, 'drowsy_trend': -67}
Received: {'microsleep_events': 0, 'drowsy_events': 0, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 0, 'drowsy_trend': 0}
{'microsleep_events': 0, 'drowsy_events': 0, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 0, 'drowsy_trend': 0}
Received: {'microsleep_events': 0, 'drowsy_events': 0, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 0, 'drowsy_trend': 1}
{'microsleep_events': 0, 'drowsy_events': 0, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 0, 'drowsy_trend': 1}
Received: {'microsleep_events': 0, 'drowsy_events': 2, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 32, 'drowsy_trend': -100}
{'microsleep_events': 0, 'drowsy_events': 2, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 32, 'drowsy_trend': -100}
Received: {'microsleep_events': 0, 'drowsy_events': 0, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 0, 'drowsy_trend': 5}
{'microsleep_events': 0, 'drowsy_events': 0, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 0, 'drowsy_trend': 5}
Received: {'microsleep_events': 0, 'drowsy_events': 1, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 17, 'drowsy_trend': -7}
{'microsleep_events': 0, 'drowsy_events': 1, 'longest_microsleep_frames': 0, 'longest_drowsy_frames': 17, 'drowsy_trend': -7}
```

---

## Technical Detail: The Kernel Connection

The two notebooks run in separate Python kernels and connect using **ZeroMQ (ZMQ)**, a high-performance messaging library. They use a **Push-Pull pattern**:

### Connection Protocol:
*   **Transport:** TCP/IP
*   **Address:** `localhost` (Internal loopback)
*   **Port:** `5555`

### How it's established:
1.  **Server Side (`inference.ipynb`):**
    *   Creates a `zmq.PUSH` socket.
    *   **Binds** to the port: `socket.bind("tcp://*:5555")`.
    *   The Vision AI "owns" the mailbox and pushes updates into it.
2.  **Client Side (`recieve_payload.ipynb`):**
    *   Creates a `zmq.PULL` socket.
    *   **Connects** to the port: `socket.connect("tcp://localhost:5555")`.
    *   It waits for the mailbox to be filled and processes the JSON data immediately upon arrival.

### Why this is effective:
*   **Decoupling:** The Vision AI doesn't care if the receiver is a notebook, a web server, or a mobile app.
*   **Performance:** ZMQ is extremely fast and handles the background networking so the video processing doesn't lag.
*   **JSON Serialization:** Data is sent as standard JSON strings, making it easy to share complex dictionaries between different Python processes.

---

### How to Run the Test
1.  Open and run **`recieve_payload.ipynb`** first.
2.  Open and run **`inference.ipynb`**.
3.  Wait **30 seconds** for the first batch to process.
4.  Verify the payload appears in the `recieve_payload.ipynb` terminal.