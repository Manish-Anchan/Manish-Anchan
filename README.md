<h1 align="center">Hi, I'm Maneesh Anchan B 👋</h1>

<p align="center">
  <b>AI / Generative AI / Agentic AI Engineer</b><br/>
  B.E. in Artificial Intelligence & Machine Learning · Based in Mangalore, Karnataka<br/>
  Open to entry-level AI/ML roles in Bangalore
</p>

---

## 🧠 About Me

I build LLM-powered systems that go beyond demos: RAG pipelines, multi-step agents, guardrails, and observability. My projects cover agent orchestration with LangGraph, MCP tooling, vector search, and real-time streaming backends.

- 🎓 B.E. in AI & ML, Vivekananda College of Engineering and Technology, Puttur 
- 🏅 GitHub Foundations certified (Microsoft Learn, Oct 2026) · [Verify](https://learn.microsoft.com/api/credentials/share/en-in/ManeeshAnchanB-2685/79533AA7419A72F?sharingId=11C6A410D1D56DD8)
- 🔧 Started with C++, then moved into AI/ML
- 🦙 Hands-on with local LLM inference using Ollama

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Azure](https://img.shields.io/badge/Azure_AI-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)

**GenAI & Agents:** RAG pipelines · LangGraph state machines · ReAct agents · MCP (Model Context Protocol) · human-in-the-loop workflows
**Retrieval:** Qdrant · FAISS · Azure AI Search · FlashRank reranking
**Safety & Observability:** NVIDIA NeMo Guardrails · Pydantic Logfire
**Backend:** FastAPI · REST · WebSockets · SSE · Streamlit · React + Vite

---

## 🚀 Featured Projects

### 🎭 [Ensemble](https://github.com/Manish-Anchan/Ensemble): AI Audio Drama Engine
Turns EPUB/PDF fiction into multi-voice dramatic audiobooks, streamed to the browser in real time over WebSockets.
- Pipeline: parser → scene chunking → LLM Casting Producer → LLM Scene Director (emotion tags, pacing, pauses, rolling multi-scene memory) → Kokoro-82M ONNX TTS
- FastAPI backend (REST + WebSocket), React 19 + TypeScript + Vite frontend with a synced teleprompter and audio visualizer
- CLI for batch production with auto-resume and WAV/MP3 export; 42 tests passing
- **Stack:** Python, FastAPI, React, TypeScript, Kokoro TTS, Gemini, Groq

### 🏢 NovaTech KnowledgeHub: Enterprise RAG System
Full-stack enterprise knowledge assistant with guarded, observable retrieval.
- LangGraph state-machine routing, Qdrant vector search with FlashRank reranking, Gemini embeddings
- NVIDIA NeMo Guardrails for safety, Pydantic Logfire for observability
- Generation with gpt-oss-120B served through Groq
- **Stack:** LangGraph, Qdrant, FastAPI, React/Vite, NeMo Guardrails, Logfire

### 🚪 [NoulGate](https://github.com/Manish-Anchan/NoulGate): MCP Tool-Pruning Gateway
An OpenAI-compatible gateway proxy that trims MCP tool schemas before they reach the LLM, so prompts carry only the 1–2 tools they need. Pruning decisions come from TypeSafe AI's Jev model; the gateway handles the proxying, provider routing, and rate limiting around it.
- Routes per request to Groq, OpenAI, OpenRouter, DeepSeek, Together, or any custom endpoint
- Benchmarked on 36 MCP tools across 8 domains with a 10-query suite: 10/10 routing accuracy, up to 97.2% schema token reduction per turn
- **Stack:** Python, FastAPI, uv, Docker, Render

### 🔍 GitPulse: MCP Codebase Intelligence Agent
Answers natural-language questions about a git repo by inspecting it with tools.
- FastMCP server exposing 6 tools (`read_file`, `list_directory`, `git_log`, `git_diff`, `find_todos`, `search_code`) behind a path sandbox, traversal checks, and size limits
- ReAct agent loop with runtime tool discovery, structured Pydantic responses, and SSE streaming via FastAPI
- **Stack:** FastMCP, FastAPI, Pydantic, Anthropic Messages protocol

### 🎬 Brand Guardian: Video Compliance Auditor
Audits YouTube videos against regulatory rules and returns a structured PASS/FAIL report.
- Pipeline: yt-dlp → Azure Video Indexer (transcript + OCR) → Azure AI Search vector retrieval (RAG) → Groq LLM analysis → JSON report with category and severity
- FastAPI `POST /audit` endpoint, Streamlit UI, and CLI
- **Stack:** Azure OpenAI embeddings, Azure AI Search, Azure Video Indexer, LangChain, LangGraph, FastAPI

### 📧 [Email Agent](https://github.com/Manish-Anchan/EmailAgent): AI-Powered Email Automation · [Live Demo](https://email-agent-1.streamlit.app/)
Processes incoming Gmail messages with a LangGraph agent pipeline that classifies intent, pulls sender history, and drafts context-aware replies. A human approves or rejects each draft before anything is sent.
- LLM structured-output classification by intent (`question`, `bug`, `billing`, `feature`, `complex`, `notification`) and urgency (`low` → `critical`)
- Conditional routing with LangGraph `Command`, so bugs go through ticket tracking and high-urgency or complex emails go to human review
- Retrieves up to 5 previous emails from the same sender in PostgreSQL to ground the draft reply
- Human-in-the-loop approval using LangGraph `interrupt` / `resume`, with one-click send that keeps Gmail thread continuity
- FastAPI backend (`/agent/process-latest`, `/agent/review`, `/agent/send`), Streamlit dashboard with a Fetch → Review → Send wizard, and a Docker Compose setup for the full stack
- **Stack:** LangGraph, LangChain, FastAPI, Streamlit, PostgreSQL, SQLAlchemy, Groq (Llama 3.3 70B), Composio (Gmail), Docker

---

## 📫 Let's Connect

I'm looking for entry-level **AI Engineer**, **Generative AI Engineer**, and **Agentic AI Engineer** roles in Bangalore. Feel free to reach out.

<p align="center">
  <a href="https://www.linkedin.com/in/maneesh-anchan-b-9a8b35265/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:manishanchan789@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://github.com/Manish-Anchan"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
</p>
