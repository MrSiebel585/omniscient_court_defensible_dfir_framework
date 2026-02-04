# Omniscient  
**Court-defensible, AI-augmented investigative & operational intelligence framework**

Omniscient is an **offline-first, Linux-native intelligence system** designed to help professionals collect, analyze, and reason over complex information **without sacrificing evidentiary integrity, auditability, or human decision authority**.

It combines deterministic system controls with **local AI assistance** (LM Studio / Ollama) to create **continuous, memory-aware workflows** for investigations, research, operations, and technical analysis.

> **AI assists. Humans decide. Evidence stays pristine.**

---

## Core Philosophy

Omniscient is built around a few non-negotiable principles:

- Original data is never altered  
- AI output is advisory, not authoritative  
- All actions are traceable  
- Everything works offline  
- Memory is explicit, inspectable, and revocable  
- The operator remains in control  

This makes Omniscient suitable for:

- Investigations & OSINT  
- DFIR & log analysis  
- Research & long-running technical projects  
- Regulated or adversarial environments  
- Anyone who needs AI **without surrendering control**

---

## What Omniscient Is (and Is Not)

### ✔ What it *is*
- A **control plane** for AI-assisted workflows  
- A **conversation-aware system** that remembers prior work  
- A **framework**, not a chatbot  
- **Local-model first** (LM Studio, Ollama)  
- Designed for **long-term projects**, not one-off prompts  

### ✘ What it is *not*
- A hosted SaaS  
- A black-box AI agent  
- A system that modifies evidence  
- A replacement for human judgment  
- A fine-tuning platform (by default)  

---

## Architecture Overview



/opt/omniscient/
├── bin/ # omniscientctl (primary control plane)
├── ai/ # AI pipelines & adapters
├── logs/
│ ├── ai/
│ │ └── sessions/ # Persistent conversation memory (JSON)
│ └── system/ # Execution & audit logs
├── data/
│ ├── ingest/ # Training / reference material
│ └── index/ # Vector & metadata stores (optional)
├── modules/ # Pluggable capability modules
└── ui/ # Optional Streamlit / web interfaces


Design boundaries:

- **Bash controls the system**  
- **Python observes, analyzes, and summarizes**  
- **AI never controls system state**

---

## Conversational Memory (LM Studio)

Omniscient supports **persistent, inspectable conversations** with LM Studio.

This is **not model fine-tuning**. Instead, Omniscient uses:

- Conversation replay  
- Session persistence  
- Optional summarization  
- Retrieval-Augmented Generation (RAG)  

### How it works
- Each conversation is stored as a **JSON session**
- New prompts automatically include prior context
- Sessions can be listed, reviewed, summarized, archived, or deleted
- Memory is **explicit**, not hidden

Example session file:


/opt/omniscient/logs/ai/sessions/lmstudio_project_alpha.json


### Why this matters
You can:
- Pick up where you left off **days or weeks later**
- Ask *“What did we conclude last time?”*
- Keep project-specific reasoning intact
- Avoid re-explaining complex work

---

## Training Data & Knowledge Recall

Omniscient does **not silently retrain models**.

Instead, it supports **controlled knowledge grounding** via:

- Document ingestion  
- Vector embeddings  
- Retrieval-Augmented Generation (RAG)  

This allows LM Studio conversations to:
- Reference **previously ingested material**
- Answer questions based on **your data**
- Maintain strict separation between **source data** and **AI output**

You always know:
- What data was used  
- When it was ingested  
- How it influenced a response  

---

## CLI: `omniscientctl`

`omniscientctl` is the heart of the system.

### Example commands

```bash
# Talk to LM Studio with memory
omniscientctl ai lmstudio-chat project_alpha "Summarize our findings so far"

# Continue later
omniscientctl ai lmstudio-chat project_alpha "What are the next steps?"

# Manage sessions
omniscientctl ai session list
omniscientctl ai session view project_alpha
omniscientctl ai session summarize project_alpha
omniscientctl ai session archive project_alpha


The CLI is designed to be:

Scriptable

Auditable

Predictable

Shell-native

Safety & Governance

Omniscient enforces structural guardrails:

No silent data modification

No implicit AI actions

No hidden memory

No irreversible automation

Optional controls include:

Immutable filesystems

Hash manifests

Session locking

Manual review checkpoints

Status

Active development.
APIs, structures, and commands may evolve.

This repository represents:

A working system

A reference architecture

A foundation for expansion

Roadmap (High Level)

Session-aware RAG pipelines

Case / project containers

Workflow templates

Court-ready export tooling

Voice-driven command interface

Modular licensing layer (feature-gated, offline)

License

License information will be published prior to stable release.

Until then:

Code is provided for evaluation and development

No warranty is expressed or implied

Final Note

Omniscient is built for people who think deeply, work methodically, and refuse to outsource judgment to machines.

If that’s you — you’re in the right place. - https://nexusinstruments.store/
