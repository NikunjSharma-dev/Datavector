# Datavector 🧠⚡

> **Interactive Document Question Answering & Context Retrieval Engine** — Built on Streamlit, OpenAI GPT APIs, Streaming Response Pipelines, and In-Memory Vector Context Processing.

[![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12-blue.svg)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.35+-red.svg)](https://streamlit.io)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--3.5%2F4-green.svg)](https://platform.openai.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 🎯 Candidate Showcase & Engineering Highlights

Datavector provides a zero-friction interface for LLM-powered document understanding, context extraction, and real-time streaming question answering:

- **Real-Time Streaming Response Pipeline:** Uses OpenAI `chat.completions.create` with `stream=True` and Streamlit `st.write_stream` to stream token responses with zero perceptual latency.
- **Dynamic Context Injection:** Safely parses uploaded `.txt` and `.md` documents, formats structural prompt wrappers, and injects clean context bounds before dispatching queries to the LLM.
- **Secure Key Management:** Implements secure password masking for user API keys and supports Streamlit `.streamlit/secrets.toml` connection management.

---

## 🏛️ System Architecture & Workflow

```
[ User Input Document (.txt/.md) ]
                │
                ▼
┌─────────────────────────────────┐
│   Streamlit Ingestion Layer     │
│   · Text Decoding & Sanitization│
└───────────────┬─────────────────┘
                │
                ▼
┌─────────────────────────────────┐
│     Prompt Context Engine       │
│   · Role Framing & System Bounds│
└───────────────┬─────────────────┘
                │
                ▼
┌─────────────────────────────────┐
│      OpenAI Stream Client       │
│   · GPT-3.5-Turbo Streaming     │
└───────────────┬─────────────────┘
                │
                ▼
┌─────────────────────────────────┐
│    Streamlit UI Token Output    │
│   · Real-Time Character Stream  │
└─────────────────────────────────┘
```

---

## 🛠️ Technology Stack

| Layer | Component | Details |
|-------|-----------|---------|
| **UI Framework** | Streamlit | Reactive Web Interface, File Uploaders, Real-time Stream Renderers |
| **LLM Provider** | OpenAI API | GPT-3.5-Turbo / GPT-4o Chat Completions API |
| **Language** | Python 3.12 | Type hints, IO streaming, UTF-8 text processing |

---

## ⚡ Quick Start

### 1. Clone Repository & Install Dependencies

```bash
git clone https://github.com/NikunjSharma-dev/Datavector.git
cd Datavector

python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Launch Streamlit Application

```bash
streamlit run streamlit_app.py
```

### 3. Open Browser
Navigate to `http://localhost:8501`, enter your OpenAI API key, upload a document, and begin asking real-time context-aware questions.

---

## 📄 License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.
