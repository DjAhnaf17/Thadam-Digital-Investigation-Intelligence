# THADAM (தடம்) — Digital Investigation Intelligence

> **Every trace tells a story.**  
> *TN Police Hackathon 2026 • AI Investigation Chat & CoWork System*

This repository contains the interactive, single-page animated showcase for **THADAM (தடம்)** — a local-first, offline desktop application designed to turn fragmented cybercrime evidence (CDR, IPDR, CAF, and bank statements) into organized, searchable, and verifiable investigative intelligence.

### Key Highlights Showcased
- **100% Offline & Local-First Privacy:** Runs locally via `llama.cpp` and PostgreSQL with zero external APIs or cloud dependencies.
- **Evidence-Grounded Agentic AI:** Orchestrates 9 specialist agents using LangGraph (Intent, Evidence, Telecom, Financial, Correlation, Guidance, Document, Verification, and Supervisor).
- **Multilingual Support:** Seamless querying and cited answers in **Tamil**, **English**, and mixed-language prompts.
- **Cryptographic Integrity:** Read-only original handling with SHA-256 hashing, row/page-level traceability, and append-only audit logs.
- **Human-in-the-Loop Control:** Highlights mandatory officer checkpoints before file processing and final reporting.

### Visual & Motion Stack
Built as a single-file interactive experience using:
- **Three.js** — Interactive 3D forensic particle constellation
- **GSAP + ScrollTrigger** — Smooth staggered reveals, 3D layered architecture, and scroll choreography
- **Anime.js** — Live SVG workflow drawing, SHA-256 hash scrambler, and multi-agent data packet bursts
- **Tailwind CSS & Lucide Icons** — Responsive dark-mode cyber-forensic UI

### Core App Architecture (Represented)
- **Desktop & UI:** Tauri 2, React, TypeScript, Tailwind CSS
- **Backend:** Python, FastAPI, Pydantic (Modular Monolith)
- **Data & OCR:** PostgreSQL, Pandas, Polars, Docling, RapidOCR / Tesseract
- **AI & Docs:** `llama.cpp`, LangGraph, ReportLab, `python-docx`

### Team
- Sylvester Jones
- Selva Rejo
- Godwin Rufus
- Jawwad Ahnaf

---
*Thadam assists investigative decisions. It does not make them.*
```[cite: 1, 2, 3, 4, 7]

---

### Suggested GitHub Topics (Tags)
`tn-police-hackathon-2026` `digital-forensics` `local-ai` `langgraph` `llama-cpp` `tauri` `threejs` `gsap` `animejs` `cybercrime-investigation` `tamil-ai`
