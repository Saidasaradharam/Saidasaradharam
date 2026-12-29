# Sai Dasaradharam G

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-336791?logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

**Backend & Applied AI Engineer** · 📍 Bengaluru, India  
Technical Support Engineer @ **Salesforce** · Previously Member Technical Staff @ **Zoho**

Building RAG pipelines, multi-agent systems, and multi-tenant backend services with measurable evaluations, low-latency serving, and strict failure gating.

[🌐 Portfolio](https://g-dasaradh.github.io) · [💼 LinkedIn](https://www.linkedin.com/in/sai-dasaradharam-g) · [✉️ Email](mailto:saidasaradharam9@gmail.com)

---

### 🧭 Focus & Background

- **Currently (May 2026–Present):** Technical Support Engineer at **Salesforce** (Bengaluru), investigating enterprise customer escalations and root-cause failures across production deployments.
- **Previously (2022–2025):** Progressed from Intern/Trainee to Member Technical Staff at **Zoho** (Chennai) on multi-tenant Identity & Access Management (IAM). Cut bulk user import latency by **67%** via batched database operations and built directory provisioning integrations for Azure AD, Exchange Online Management, and Salesforce.
- **Current Focus:** Forward Deployed AI Engineering: reliable retrieval, agent orchestration (MCP, Google ADK, A2A), evaluation harnesses, and backend systems in Python and Java.

---

### 🚀 Featured Projects

#### [enterprise-rag-bench](https://github.com/Saidasaradharam/enterprise-rag-bench) (`v1.0.0`)
[![CI](https://github.com/Saidasaradharam/enterprise-rag-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/Saidasaradharam/enterprise-rag-bench/actions/workflows/ci.yml)

Empirical RAG benchmarking and serving sandbox over 159 FastAPI docs (754 parent / 2,904 child chunks). Every stage is measured against simple baselines before adding complexity.
- 🧩 **Chunking & Retrieval:** Structure-aware parent-child splitting reduced broken code blocks from **5.83%–6.64%** (fixed-token) to **1.06%**. BM25 cleanup + per-doc diversity capping lifted `N=20` hybrid RRF `MRR@5` from **0.747 to 0.804** (`100.0%` `Recall@10`).
- 🔬 **Reranking Reality Check:** Scoring ~180-token child chunks with ONNX `MiniLM-L-6-v2` ran **~1.9x faster** on CPU than 750-token parents (`1,259 ms` vs. `2,340 ms` p50, `N=20`). Scaling evaluation to `N=50` narrowed reranker `MRR@5` lift from **+0.050 to +0.003** (`0.775 → 0.778`, `66.0%` `Hit@1`, `738.7 ms` p50).
- ⚙️ **Serving Stack:** Dockerized FastAPI + `pgvector 1.0` HNSW (**99.6%** `Recall@10` at **1.62 ms** p50 vs. `7.79 ms` sequential scan) + filter-partitioned Redis semantic cache (**11–13 ms** semantic hit vs. `937.91 ms` cold miss), validated `[chunk_id]` citations, `-5.0` logit refusal gate (`8/8` OOD, `0/50` in-domain on the calibration set), and **30 passing offline CI tests**.
- **Stack:** `Python` · `FastAPI` · `pgvector` · `Redis` · `ONNX` · `PyMuPDF` · `Docker` · `GitHub Actions`

#### [ReRoute](https://github.com/TheExceptionHandlers/ReRoute)
Autonomous multi-agent reverse logistics platform (Google Cloud AI Builder Cup 2026) replacing return mega-hubs with decentralized local repair and artisan networks.
- Multimodal AI triage via Gemini 2.5 Flash (**1.2s–1.8s** vision triage latency, **>90%** OCR accuracy) and geospatial dispatch via Google ADK 2.0 and Places API.
- **Stack:** `Python` · `Google ADK 2.0` · `Gemini 2.5 Flash` · `Vertex AI` · `FastAPI` · `Streamlit` · `Google Cloud Run`

#### (ShadowEconomy AI)[https://github.com/TheExceptionHandlers/Shadow-Economy]
Multi-agent financial identity platform helping informal workers establish verifiable financial profiles.
- **Stack:** `Python` · `Google ADK` · `Gemini 2.5 Flash` · `FastAPI` · `React` · `Google Cloud Run`

#### [Karate School Management System](https://github.com/Saidasaradharam/Karate-School-App) & Voluntra
- **Karate School Management System (Kodokan):** Multi-branch SaaS web app with 3-tier RBAC, branch isolation, attendance tracking, and automated monthly billing (`FastAPI`, `React`, `PostgreSQL`, `Docker`).
- **Voluntra:** Decoupled NGO management platform with RBAC and scoped query filtering (`Django REST Framework`, `React`, `PostgreSQL`).

---

### 🛠️ Tech Stack

- **Languages:** Python, Java, C++, JavaScript, SQL
- **AI & Retrieval:** Google ADK, Model Context Protocol (MCP), A2A Protocol, Gemini / Vertex AI, FastEmbed (ONNX), Cross-Encoder Reranking, Hybrid BM25 + RRF
- **Backend & Data:** FastAPI, Spring Boot, Django REST Framework, PostgreSQL (`pgvector`), MySQL, Redis, Apache Tomcat
- **Frontend, Infra & CI:** React, Ember.js, Docker, Google Cloud Run, GitHub Actions, pytest

---

### 🎓 Education

**B.E. in Instrumentation and Control Engineering** · Sri Sai Ram Engineering College · **9.28 CGPA** (Department Rank Holder, IEEE Robotics Society Chairperson)
