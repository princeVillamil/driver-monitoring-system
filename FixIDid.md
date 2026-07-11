# Fix Message Delivery Delay from ~1 Minute to ~30 Seconds


## 1. Changes in `inference.ipynb`
Find the **Output Delivery** cell and update the socket type.

**Old Code:**
```python
socket = context.socket(zmq.PUSH)
```

**New Code:**
```python
socket = context.socket(zmq.PUB) # Changed to PUB
```

---

## 2. Changes in `llm/llm_advisor_rag_v4.ipynb`
Find the **Main Loop** cell and update the socket type and subscription.

**Old Code:**
```python
socket = context.socket(zmq.PULL)
socket.connect(f"tcp://localhost:{ZMQ_PORT}")
```

**New Code:**
```python
socket = context.socket(zmq.SUB) # Changed to SUB
socket.connect(f"tcp://localhost:{ZMQ_PORT}")
socket.setsockopt_string(zmq.SUBSCRIBE, "") # Added: Listen to everything
```

---

## 3. Changes in `recieve_payload.ipynb`
Update the connection cell to match the subscriber pattern.

**Old Code:**
```python
socket = context.socket(zmq.PULL)
socket.connect("tcp://localhost:5555")
```

**New Code:**
```python
socket = context.socket(zmq.SUB) # Changed to SUB
socket.connect("tcp://localhost:5555")
socket.setsockopt_string(zmq.SUBSCRIBE, "") # Added: Listen to everything
```

---

## Startup Order Chart
In PUB/SUB, the **Subscribers must be listening before the Publisher starts** to ensure no data is missed.

| Step | Notebook | Role | Action |
| :--- | :--- | :--- | :--- |
| **1** | `llm_advisor_rag_v4.ipynb` | Subscriber | Run all cells (Start listening) |
| **2** | `recieve_payload.ipynb` | Subscriber | Run all cells (Optional monitor) |
| **3** | `inference.ipynb` | Publisher | Run all cells (Start broadcasting) |

> **Note:** If you restart the Inference notebook, you don't need to restart the others. But if you restart the LLM, it will simply wait for the *next* 30-second broadcast to appear.
