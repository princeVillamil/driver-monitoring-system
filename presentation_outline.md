# PowerPoint Presentation Outline: Driver Advisory LLM & RAG Pipeline
## Presentation Title: Real-Time Driver Advisory System: Combining ZeroMQ, Scored RAG, and Edge LLMs

This presentation outline covers the software architecture, data models, retrieval mechanisms, and performance tuning for the driver warning system.

---

### Slide 1: Title Slide
*   **Slide Title**: AI Vehicle Co-Pilot: Real-Time Driver Advisory & RAG Pipeline
*   **Subtitle**: Connecting Telemetry to Intelligent, Contextual Spoken Warnings at the Edge
*   **Content**:
    *   **Speaker Name / Title**: [Your Name]
    *   **System Overview**: A real-time safety pipeline that processes driver drowsiness metrics, matches current risk profiles against a vehicle safety database, and generates natural spoken warnings on local hardware.
*   **Visual Asset**:
    ![AI Co-Pilot HUD Cover Slide](/Users/jeffreyvillamil/.gemini/antigravity-cli/brain/192d2375-2fb1-4cd7-bd78-f91edb071fa2/cover_slide_1782560642947.jpg)
*   **Speaker Notes**:
    > "Hello everyone. Today I am presenting the AI Advisor portion of our Driver Drowsiness Detection system. We are going beyond simple warning buzzers. By combining Computer Vision telemetry, a localized Retrieval-Augmented Generation (RAG) system, and a lightweight edge LLM, we've built a system that analyzes a driver's fatigue level and generates natural, context-aware spoken advice to help them stay safe, all running entirely offline in the vehicle."

---

### Slide 2: Pipeline Overview (Data Flow)
*   **Slide Title**: End-to-End System Data Flow
*   **Content**:
    *   **Phase 1 — Detection**: Camera $\rightarrow$ FaceMesh $\rightarrow$ SVM model classifies frames (Alert/Drowsy/Microsleep).
    *   **Phase 2 — Messaging**: A 30s aggregate telemetry payload is published via ZeroMQ on port `5555`.
    *   **Phase 3 — Processing**: The LLM Advisor subscribes to ZMQ, runs severity checks, and retrieves relevant safety references.
    *   **Phase 4 — Generation**: A local quantized LLM (Qwen 2.5 1.5B) produces a structured JSON response containing an actionable tip ready for Text-to-Speech (TTS).
*   **Visual / Image Recommendation**: A horizontal flowchart or block diagram showing the data path: `Camera Input` $\rightarrow$ `inference.ipynb` $\rightarrow$ `ZMQ Publisher` $\rightarrow$ `ZMQ Subscriber` $\rightarrow$ `RAG & LLM Engine` $\rightarrow$ `Audio Speakers`.
*   **Speaker Notes**:
    > "Here is how data moves through our system. Our camera feed runs at 30 FPS under `inference.ipynb`. Every 30 seconds, it sends a summarized diagnostic packet over a local ZeroMQ socket. The Advisor script listening on the other side parses this data, determines if the driver is in danger, queries our safety database, and prompts our local LLM to generate a customized warning. The output is structured as JSON so that downstream TTS systems can read the text warning directly."

---

### Slide 3: Inside the RAG Knowledge Base (`rag_knowledge_base.json`)
*   **Slide Title**: Grounding the AI: The RAG Knowledge Base
*   **Content**:
    *   **Database Profile**:
        *   Contains **35 high-quality chunks** focused on sleep science, road safety, and driver fatigue mitigation.
        *   Sources include NHTSA, Sleep Foundation, and state driver manuals.
    *   **Metadata Schema**: Each knowledge chunk includes:
        *   `id` & `source` (for citation and tracking).
        *   `title` & `topic` (for thematic grouping).
        *   `type` (e.g., `risk_explanation`, `short_term_intervention`, `preventative_guideline`).
        *   `tags` (e.g., `high-risk`, `caffeine`, `nap`, `circadian-dip`).
        *   `text` (the actual grounding advice, average ~60–80 tokens).
*   **Visual Asset**:
    ![RAG Local Intelligence Concept Map](/Users/jeffreyvillamil/.gemini/antigravity-cli/brain/192d2375-2fb1-4cd7-bd78-f91edb071fa2/advisor_concept_1782560656982.jpg)
*   **Speaker Notes**:
    > "To ensure our LLM gives medically and scientifically accurate advice, we ground it using a localized RAG knowledge base. Instead of connecting to a cloud vector database, we maintain a small, highly curated JSON file containing 35 entries from authorities like the NHTSA. Each entry contains specific metadata, such as type and tags. This allows us to target specific driving conditions dynamically without exceeding the token limits of small edge models."

---

### Slide 4: Scored Keyword Retrieval
*   **Slide Title**: Smart Retrieval Strategy without a Vector Database
*   **Content**:
    *   **Scored Keyword Matching**: Chunks are scored dynamically against the ZMQ telemetry metrics:
        *   **Active Microsleep**: Boosts chunks tagged `high-risk`, `micro-sleep`, and `stop-driving`.
        *   **Drowsiness Count**: Boosts `short_term_intervention`, `nap`, `caffeine`, and `rest-stop`.
        *   **Worsening Trend**: Boosts `risk_explanation` and `sleep-deprivation` chunks.
        *   **Active Impairment Penalty**: Negatively weights general `preventative_guideline` chunks, as active events require immediate recovery strategies, not pre-trip planning tips.
    *   **Controlled Randomness (Anti-Repetitive Advice)**:
        *   Filters out zero-relevance chunks and sorts by score.
        *   Collects the **top 5** highest-scoring candidates.
        *   **Randomly samples 2** (`RAG_TOP_K = 2`) to pass to the LLM.
*   **Visual / Image Recommendation**: An infographic showing a balance scale. On one side are telemetry values (e.g., `microsleep_events = 2`), and on the other side, corresponding tags like `high-risk (+3)` and `stop-driving (+2)` are highlighted, leading into a folder labeled "Selected Context".
*   **Speaker Notes**:
    > "Because our knowledge base is lightweight, we don't need a heavy vector search engine. We implement a custom keyword-scoring algorithm in Python. Chunks get positive score boosts based on current telemetry. If the driver is actively falling asleep, we boost 'stop-driving' chunks. If they are just mildly drowsy, we boost 'caffeine' or 'nap' chunks. To prevent the driver from hearing the exact same tip over and over, we take the top 5 relevant candidates and randomly choose 2. This keeps the advice varied and engaging."

---

### Slide 5: Dynamic Prompts & JSON Constraints
*   **Slide Title**: Prompt Engineering & Structured JSON Output
*   **Content**:
    *   **Telemetry to Narrative Conversion**: Telemetry numbers are parsed into a plain-English story: *"The driver had 2 drowsy episodes... and was alert for approximately 15 seconds."*
    *   **System Prompt & ChatML**: Uses ChatML templates (`<|im_start|>system...`) to establish the LLM's persona as an empathetic vehicle co-pilot.
    *   **Strict JSON Formatting**:
        *   Forces the LLM to write a single JSON object.
        *   Pre-fills the assistant prompt with `{` to guarantee the model outputs a valid JSON completion.
    *   **Output Parameters**:
        1.  `actionable_tip`: Exactly 2–3 natural spoken sentences.
        2.  `estimated_urgency`: Low, Moderate, High, or Critical.
        3.  `intervention_type`: Nap, Caffeine, Focus, Rest, Pullover, or Stimulate.
*   **Visual / Image Recommendation**: A dual-panel diagram. On the left is the raw text prompt (ChatML structure), and on the right is the clean, parsed output JSON displaying the safety message.
*   **Speaker Notes**:
    > "Our prompt engineering serves two goals: making the text sound natural for a voice assistant and ensuring the output is programmatically structured. We convert raw telemetry numbers into a readable driving summary, inject RAG context, and define strict output rules. By pre-filling the LLM response with an opening curly brace, we force the model to complete it as a valid JSON object, which we then parse cleanly in Python."

---

### Slide 6: Impairment Severity & Performance Gatekeeping
*   **Slide Title**: Severity Scoring & Real-Time Optimization
*   **Content**:
    *   **Hybrid Severity Scoring Engine**:
        *   Weights event counts, durations (in frames), and worsening trends.
        *   Corrects the score based on the `alert_ratio` (percentage of alert frames).
        *   Maps scores to four bands: `LOW`, `MODERATE`, `HIGH`, or `CRITICAL`.
    *   **Pre-Advisory Spoken Announcements**:
        *   Immediately spoken to the driver while the LLM is processing.
        *   Eliminates latency gap for critical events.
    *   **Adaptive Gatekeeping**:
        *   If the driver is fully alert (`is_all_clear` matches a clean state), the LLM generation is **bypassed completely**.
        *   Saves compute, extends hardware life, and prevents nagging.
*   **Visual / Image Recommendation**: A gauge chart showing the four bands of severity (`LOW` to `CRITICAL`), next to a warning symbol representing the "Pre-Advisory Announcement".
*   **Speaker Notes**:
    > "To make the system responsive and resource-efficient, we compute driver impairment severity in code using a custom scoring matrix. Since LLM inference takes a few seconds on edge hardware, the code immediately prints a 'pre-advisory warning' the moment a payload lands. This is spoken immediately. More importantly, we implement adaptive gatekeeping: if the driver is completely alert, we skip the LLM entirely. This keeps our processor cool and prevents the system from nagging the driver when they don't need it."

---

### Slide 7: Model Evolution & Edge Hardware Tuning
*   **Slide Title**: Optimization for Edge Deployment (Raspberry Pi 5)
*   **Content**:
    *   **Model Iteration**:
        *   *SmolLM2-135M*: Fast but failed negative constraints, repeated prompt texts, and looped.
        *   *Qwen2.5-1.5B (Current)*: Excellent instruction follower. Respects JSON schemas and outputs high-quality prose.
    *   **Edge Optimization Settings (`llama-cpp-python`)**:
        *   `n_threads=4`: Forces the model to occupy all physical CPU cores on a Raspberry Pi 5.
        *   `n_ctx=512`: Constrains context to 512 tokens to speed up prompt evaluation.
        *   `n_batch=256`: Evaluates prompts in 256-token batches, reducing latency.
        *   **Quantization**: Uses 4-bit integer quantization (`Q4_K_M`) to keep memory footprint under ~1GB.
*   **Visual / Image Recommendation**: A comparison bar chart showing:
    *   *Inference speed*: SmolLM2 (blazing fast) vs. Qwen2.5 (a few seconds slower).
    *   *Instruction Compliance*: SmolLM2 (fails JSON/rules) vs. Qwen2.5 (100% compliant).
*   **Speaker Notes**:
    > "Finally, let's look at hardware optimizations. We originally wanted to use the ultra-small SmolLM2 model because it is incredibly fast. However, at 135M parameters, it was too small to follow complex JSON schemas and would repeat advice in loops. We upgraded to Qwen 2.5 1.5B with 4-bit quantization. To keep latency low on a Raspberry Pi 5, we run 4 threads, cap the context window at 512 tokens, and batch processing at 256. This gives us the perfect balance of robust intelligence and offline speed."
