# 🛡️ Sarthi Astra

<div align="center">

**The Ultimate Secure AI Knowledge & Decision-Support Ecosystem**

*Empowering Government & Mission-Critical Operations with Responsible AI*

[![Status](https://img.shields.io/badge/Status-Development--85%25-blue.svg?style=for-the-badge)](https://github.com/yourusername/sarthi-astra)
[![Security](https://img.shields.io/badge/Security-Government%20Grade-green.svg?style=for-the-badge)](https://github.com/yourusername/sarthi-astra)
[![AI](https://img.shields.io/badge/AI-Gemini%20RAG-orange.svg?style=for-the-badge)](https://github.com/yourusername/sarthi-astra)

[Overview](#-overview) • [The Goal](#-our-actual-goal) • [Key Features](#-key-features) • [Architecture](#-project-architecture) • [Structure](#-backend--frontend-structure) • [Installation](#-quick-start)

</div>

---

## 📋 Overview

**Sarthi Astra** is a sophisticated, end-to-end secure AI ecosystem designed for high-stakes environments. It bridges the gap between massive document repositories and actionable intelligence, specifically tailored for government infrastructure and restricted network environments (like MERA stations).

At its core, it leverages **Retrieval-Augmented Generation (RAG)** to provide precise, context-aware answers derived exclusively from authorized internal data, ensuring zero leakage and maximum confidentiality.

---

## 🎯 Our Actual Goal

The mission of Sarthi Astra is to revolutionize how government agencies interact with their data.

**Our primary objectives are:**
1.  **Eliminate Information Silos**: Transform static documents into a dynamic, searchable, and intelligent knowledge base.
2.  **Accelerate Decision Making**: Provide officials with instant, data-backed summaries, risk assessments, and SOPs.
3.  **Ensure Sovereignty**: Build an AI system that respects data boundaries, working entirely within authorized "Vaults" without exposing sensitive information to public models.
4.  **Enhance Collaboration**: Create "TeamSpaces" where departments can securely share intelligence and collaborate in real-time.

---

## 🏗️ Project Architecture

Sarthi Astra is built on a modern, decoupled architecture designed for scale and security.

### 🧠 The AI Engine (RAG Pipeline)
- **Document Ingestion**: Multi-format support (PDF, DOCX, TXT, Audio/Video).
- **Processing**: Intelligent chunking and semantic embedding.
- **Vector Storage**: **ChromaDB** for lightning-fast similarity search.
- **Generation**: **Google Gemini Pro** for high-reasoning response generation.

### 💻 Technology Stack
- **Backend**: Python, FastAPI, LangChain, JWT Authentication.
- **Frontend**: HTML5, Modern CSS, Vanilla JS, Three.js (3D Graphics).
- **Communication**: WebSockets for real-time chat and processing updates.
- **Auth**: Google OAuth 2.0 & Secure JWT tokens.

---

## 📂 Backend & Frontend Structure

The project is organized into a modular structure to separate concerns and facilitate development.

```text
sarthi-astra/
├── backend/                # FastAPI Application (Logic & AI)
│   ├── api/                # API Endpoints (Auth, Notebooks, Chat)
│   ├── core/               # AI Engine & RAG Logic (LangChain)
│   ├── db/                 # Vector DB (ChromaDB) & Cache
│   ├── models/             # Data Models & Schemas
│   ├── main.py             # Entry point
│   └── requirements.txt    # Python dependencies
├── frontend/               # Client-side Application (UI/UX)
│   ├── css/                # Modern Styles & Themes
│   ├── js/                 # Interaction & WebSocket Logic
│   ├── images/             # Assets & Logos
│   ├── videos/             # 3D Backgrounds & Intros
│   ├── index.html          # Dashboard (Spaces)
│   └── document.html       # The main Workspace/Chat UI
├── README.md               # You are here
└── logotest.html           # Logo testing utility
```

---

## ✨ Key Features

- **🛡️ Secure Vaults**: Organize documents into private, encrypted "Spaces".
- **🤖 Intelligence Reports**: Generate Executive Briefs, Safety Protocols, and Budgets with one click.
- **👥 TeamSpaces**: Department-level collaboration with granular access control.
- **⚡ Real-time Processing**: Interactive status updates for file indexing and AI analysis.
- **🌍 Multi-lingual**: Full support for English, Hindi, Marathi, and Malayalam.
- **🎨 Immersive UX**: A beautiful, theme-aware interface with interactive 3D visualizations.

---

## 🚀 Quick Start

### 1. Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate # or .\venv\Scripts\activate on Windows
pip install -r requirements.txt
# Set your .env with GOOGLE_API_KEY and OAUTH credentials
python main.py
```

### 2. Frontend Access
The frontend is served directly by the FastAPI backend. Navigate to:
`http://localhost:8000`

---

<div align="center">

**Sarthi Astra** - *Empowering Governance with Secure Intelligence*

Made with ❤️ for a smarter, safer future.

</div>