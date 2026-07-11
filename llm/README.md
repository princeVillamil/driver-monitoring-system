## 📦 Model Setup (Qwen2.5 Update)

This project has been upgraded to use **Qwen2.5-1.5B** as the primary LLM for the advisory system, replacing the older SmolLM2 setup. 

Before running the project, you need to download the required model file:
**`Qwen2.5-1.5B-Instruct-Q4_K_M.gguf`**

It should be placed inside the `Models/` directory.

---

### Download Instructions

Run the following commands in your terminal:

```bash
mkdir -p Models

wget [https://huggingface.co/bartowski/Qwen2.5-1.5B-Instruct-GGUF/resolve/main/Qwen2.5-1.5B-Instruct-Q4_K_M.gguf](https://huggingface.co/bartowski/Qwen2.5-1.5B-Instruct-GGUF/resolve/main/Qwen2.5-1.5B-Instruct-Q4_K_M.gguf) \
  -O Models/Qwen2.5-1.5B-Instruct-Q4_K_M.gguf

```

---

## 🔄 Model Evolution & Changelog

The system architecture underwent significant testing to find the optimal balance between speed and instruction compliance. Below is the iteration history detailing the transition.

### Phase 1: SmolLM2-135M (Baseline)

The initial setup utilized the ultra-lightweight SmolLM2-135M (105MB) to maximize speed.

* **Pros:** Exceptionally fast generation times and a minimal memory footprint.
* **Cons:** At only 135 million parameters, the model lacked the capacity to simultaneously read RAG context, understand the safety rules, and generate novel text. It consistently failed negative constraints (e.g., "Do not repeat"), regurgitated the prompt headers verbatim, and frequently fell into repetition loops (e.g., *"You're safe. You're safe. You're safe."*).

### Phase 2: Upgrading to Qwen2.5-1.5B (Current)

To resolve the instruction-following failures while maintaining Pi 5 compatibility, the LLM was swapped to Qwen2.5-1.5B.

* **Pros:** Qwen2.5-1.5B possesses exceptional structural understanding for its size. It perfectly follows complex prompt architectures (like ChatML), successfully executes strict JSON schemas, and generates natural, empathetic, and TTS-ready sentences without hallucinating or repeating the prompt.
* **Cons:** The model file is significantly larger and generation takes a few seconds longer compared to the 135M baseline. However, this trade-off is required to achieve functional, structured data output.

```

```


## 📦 Model Setup - SmolLM2

Before running the project, you need to download the required model file:

**`SmolLM2-135M-Instruct-Q4_K_M.gguf`**

It should be placed inside the `Models/` directory.

---

## Download Instructions

Run the following commands in your terminal:

```bash
mkdir -p Models

wget https://huggingface.co/unsloth/SmolLM2-135M-Instruct-GGUF/resolve/main/SmolLM2-135M-Instruct-Q4_K_M.gguf \
  -O Models/SmolLM2-135M-Instruct-Q4_K_M.gguf