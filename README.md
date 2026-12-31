# Zeeshan Haider

**Software Engineer — Full-Stack Web Platforms & Applied AI**

I design and build end-to-end software under [ShanMade](https://shanmade.web.app), connecting modern web applications with grounded generative AI: offline-first workspaces, semantic retrieval pipelines, and constrained LLM tool calling.

[Portfolio](https://shanmade.web.app) · [GitHub](https://github.com/ShanMade) · [Email](mailto:zeeshanmadeit@gmail.com)

---

## About

My work starts with concrete engineering problems: keeping study workspaces usable offline and in sync, constraining language models to verifiable tool lookups, and turning raw audio into structured, editable documents. Each repository is built as a complete system study with explicit trade-offs, clear architectural boundaries, and documented scope.

I focus on shipping working systems rather than interface mockups — with real inputs, resilient error handling, automated tests, and honest documentation of what is and is not implemented.

---

## Core Competencies

| Area | Capabilities |
| :--- | :--- |
| **Full-Stack Web Engineering** | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, offline-first Service Workers, real-time cloud sync, Firebase Hosting and Vercel deployment |
| **Applied AI & LLM Systems** | Google Gemini API, Groq API, allow-listed function/tool calling, bounded multi-turn loops, strict JSON schema contracts |
| **RAG & Semantic Retrieval** | Qdrant Cloud, ChromaDB, local HNSW indexing (USearch), Gemini embeddings, cosine-similarity and keyword search, confidentiality-filtered AI context |
| **Backend, Data & Audio Pipelines** | Python FastAPI, Streamlit, Supabase PostgreSQL, Drizzle ORM, SQLite, Firebase Auth / RTDB / Firestore, `ffmpeg` 16 kHz audio processing |
| **Reliability & Security** | Allow-listed tool dispatch, BYOK secret scrubbing in error paths, Firestore Security Rules, `pytest` contract and integration testing, `ruff` linting, GitHub Actions |

---

## Selected Projects

Interactive case studies, architecture diagrams, and live previews are available at [shanmade.web.app](https://shanmade.web.app).

| Project | Description | Stack | Links |
| :--- | :--- | :--- | :--- |
| **ByNote** *(formerly NoteZ)* | Authenticated block editor with AI assistant, semantic workspace search, and voice transcription | Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 · Supabase PostgreSQL · Drizzle ORM · Qdrant Cloud · Gemini API · FastAPI bridge | [Source](https://github.com/ShanMade/NoteZ) |
| **Ai-NoteZ** | Offline-capable study workspace and PDF reader with cloud sync and optional local semantic indexing | JavaScript · Service Worker · Firebase Hosting / Auth / RTDB · Optional FastAPI + SQLite + USearch | [Live](https://ai-notez.web.app/) · [Source](https://github.com/ShanMade/Ai-NoteZ) |
| **Notive** | Multi-user conversation recorder producing speaker-labelled transcripts and structured meeting notes, with optional private history and audio replay | Python · Streamlit · Gemini API · Groq Whisper · `ffmpeg` · Supabase Auth / Storage / PostgreSQL · `pytest` | [Live](https://notive.streamlit.app) · [Source](https://github.com/ShanMade/Notive) |
| **ParcelPilot** | Conversational parcel assistant grounded in data via allow-listed LLM tool calls | Python 3.11+ · Streamlit · `google-genai` · Groq SDK · BYOK secret scrubbing · `pytest` | [Live](https://parcel-pilot.streamlit.app/) · [Source](https://github.com/ShanMade/ParcelPilot) |
| **PolicyFinder** | Policy search assistant combining Gemini embeddings, exact keyword matching, and cited answers grounded in retrieved text | Python 3.12+ · Streamlit · Gemini API · ChromaDB | [Live](https://policy-finder.streamlit.app/) · [Source](https://github.com/ShanMade/PolicyFinder) |
| **VoiceNote AI** *(Voice-To-Note)* | Stateless audio normalization, transcription, speaker diarization, and strict JSON note generation | Python · Streamlit · `ffmpeg` (16 kHz) · Gemini multimodal audio · Groq Whisper (`whisper-large-v3`) · `pytest` | [Source](https://github.com/ShanMade/Voice-To-Note) |
| **ShanMade Portfolio** | Interactive portfolio with an AI guide and Firebase-backed content management | React · Vite · TypeScript · Tailwind CSS · Express · Firebase Auth & Firestore · Gemini API | [Live](https://shanmade.web.app) |

> ParcelPilot and PolicyFinder use fictional demonstration datasets to showcase retrieval and tool-calling behavior.

---

## Engineering Approach

- **End-to-end systems** — Features such as tool calling, retrieval-augmented generation, and offline caching are validated through working pipelines with real inputs and resilient error handling.
- **Grounded AI by design** — AI capabilities operate behind explicit allow-lists, retrieved context, and strict output schemas, prioritizing reliability and clear boundaries over guesswork.
- **Iterative craft** — Each build advances the architectural patterns of the last, from local-first Firebase applications to full-stack Next.js, Drizzle ORM, and FastAPI services.

**Currently exploring:** multi-step AI agents, evaluation and guardrails, hybrid retrieval systems, and Firebase AI Logic.

---

## Technology Stack

- **Languages:** Python, TypeScript, JavaScript, SQL, HTML5, CSS3
- **Web & APIs:** Next.js, React, Vite, Tailwind CSS, FastAPI, Streamlit, Express
- **AI & Retrieval:** Google Gemini API, Groq API, Qdrant, ChromaDB, USearch, RAG, tool calling
- **Data & Cloud:** Supabase, PostgreSQL, Drizzle ORM, Firebase, SQLite, FFmpeg
- **Tooling & Quality:** pytest, ruff, GitHub Actions, Docker

---

## Recent Milestones (2026)

| Date | Milestone | Summary |
| :--- | :--- | :--- |
| **Dec 31, 2026** | [Notive](https://github.com/ShanMade/Notive) | Extended the VoiceNote pipeline into a multi-user product with optional Supabase accounts, private history, and audio replay; deployed to Streamlit Cloud |
| **Dec 29, 2026** | [PolicyFinder](https://github.com/ShanMade/PolicyFinder) | Published semantic policy retrieval with Gemini embeddings, ChromaDB, and cited grounded answers |
| **Dec 29, 2026** | [ParcelPilot](https://github.com/ShanMade/ParcelPilot) | Released allow-listed LLM tool-calling assistant across Gemini and Groq with `pytest` coverage |
| **Nov 3–5, 2026** | [ByNote / NoteZ](https://github.com/ShanMade/NoteZ) | Expanded the workspace into a Next.js 16 block editor with Supabase PostgreSQL, Qdrant Cloud, and a FastAPI bridge |
| **Nov 1–3, 2026** | [Ai-NoteZ](https://github.com/ShanMade/Ai-NoteZ) | Shipped an offline-capable study workspace to Firebase Hosting with optional FastAPI and USearch indexing |
| **Oct 23, 2026** | [Voice-To-Note](https://github.com/ShanMade/Voice-To-Note) | Delivered stateless audio normalization, Gemini/Whisper transcription, diarization, and JSON note generation |
| **Oct 18, 2026** | [@ShanMade](https://github.com/ShanMade) | Established the public GitHub workspace for full-stack builds and applied AI case studies |

---

## Contact

Source code, architecture notes, and live demos are published at [github.com/ShanMade](https://github.com/ShanMade) and [shanmade.web.app](https://shanmade.web.app). For collaboration or technical inquiries, email [zeeshanmadeit@gmail.com](mailto:zeeshanmadeit@gmail.com).
