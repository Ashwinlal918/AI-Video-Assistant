# 🎥 AI Video Assistant — RAG-Based Video Q&A

An end-to-end Retrieval-Augmented Generation (RAG) web application that turns any long-form online video into an interactive knowledge base. Paste a video link, let the pipeline transcribe and index the content, and ask natural-language questions to extract key insights in seconds.

---

## ✨ Features

- **Automated Audio Extraction:** Fetches audio streams directly from video URLs using `yt-dlp`.
- **Speech-to-Text Transcription:** Converts spoken audio into accurate, structured text via **OpenAI Whisper**.
- **Semantic Chunking & Vector Search:** Splits long transcripts into overlapping chunks (`pydub` + text splitter) and embeds them for fast context retrieval.
- **Context-Aware Q&A:** Answers user queries grounded strictly in the video's transcript using a RAG pipeline—minimizing hallucinations.
- **Interactive UI:** Clean, real-time web interface built with **Streamlit**.

---

## 🏗️ Architecture & Pipeline

1. **Input:** User provides a video URL in the Streamlit UI.
2. **Extract:** `yt-dlp` downloads the audio track locally.
3. **Chunk & Transcribe:** `pydub` segments longer audio files, and **OpenAI Whisper** generates the full transcript.
4. **Embed & Store:** Transcript chunks are converted into vector embeddings and indexed in a vector store.
5. **Retrieve & Generate:** User questions retrieve the top-$k$ relevant chunks, which are passed as context to the LLM to generate accurate answers.

---

## 🛠️ Tech Stack

- **Language:** Python
- **Frontend:** Streamlit
- **Audio & Transcription:** `yt-dlp`, `pydub`, OpenAI Whisper
- **AI / RAG Pipeline:** Vector Embeddings, Semantic Search, LLM API

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone [https://github.com/](https://github.com/)<Ashwinlal918>/<AI-Video-Assistant>.git
cd <AI-Video-Assistant>
### 2. Install dependencies
```bash
pip install -r requirements.txt
