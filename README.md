<div align="center">

# Abhinav Marlingaplar

**B.Tech CS (AI & Data Science) · IIIT Kottayam · Pune, India**

Interested in agentic AI, RAG, and making LLM systems reliable.

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://abhinav-portfolio-nine-gules.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abhinav-marlingaplar1/)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/Abhinav-Marlingaplar/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abhinavsm0503@gmail.com)

</div>

---

## Experience

**R&D Intern · Airspan Networks** · *Jul 2026 – Present · Bangalore*
- Building **Jenkins-AI**, a CI/CD failure analysis and remediation platform that ingests Jenkins webhooks and pulls diagnostic logs via REST APIs.
- Engineering an RCA pipeline (Django, PostgreSQL) that combines deterministic failure-signature matching with retrieval-based analysis to produce structured, grouped incident reports.
- Developing a 2-stage LLM-assisted remediation workflow: patch generation, human approval, deterministic patch application, and automated GitHub PR creation with configurable safety controls.

**Agentic AI Intern · Koorier Inc.** · *May 2026 – Jul 2026 · Pune*
- Deployed a production multi-agent system (LangGraph) that remediates invalid shipping addresses, handling 100–120 flagged orders daily out of a 3,000-package workload.
- Designed a 4-stage workflow (Researcher → Validator → Critic → Communicator) mixing LLM reasoning, deterministic rules, and human-in-the-loop escalation.
- Shipped on AWS (EC2, Lambda, Secrets Manager) with GitHub Actions CI/CD, plus a React dashboard for accuracy and escalation monitoring.

---

## Projects

**[StreamRAG](https://github.com/Abhinav-Marlingaplar/StreamRAG)** — Real-Time Streaming RAG System

*React, FastAPI, Apache Kafka, PostgreSQL + pgvector, Sentence Transformers, Groq API, Docker*

- Continuously ingests, processes, and indexes streaming data via Kafka without interrupting the running application.
- Supports time-aware retrieval with temporal data versioning, so you can query historical state using `as-of` timestamps.
- React dashboard tracks ingestion, processing, and indexing states, with event simulation and evidence-grounded LLM answers.
- 16/16 backend tests passing; **19–165 ms** publish-to-persistence latency in local integration tests.

**[NLP Studio](https://nlp-studio.vercel.app)** — AI-Powered NLP Platform

*MERN, Supabase pgvector, Groq API, Redis, JWT*

- RAG document chatbot (MiniLM + pgvector) returning answers in 5–6 s after indexing, plus a paraphrasing engine and sentiment/urgency/NPS analytics.
- Implemented Redis caching to improve response performance and reduce repeated retrieval overhead
- Added Redis caching, JWT authentication with HTTP-only session cookies, and automatic token refresh for secure and efficient sessions

---

## 🛠️ Technical Skills

- **Languages:** C++, Python, JavaScript, SQL
- **AI/LLM:** RAG, Agentic AI, Multi-Agent Systems, LangGraph
- **Web & Backend:** React.js, Node.js, Django, REST APIs, Webhooks
- **Databases:** PostgreSQL, pgvector, MongoDB
- **Automation & CI/CD:** Jenkins, Playwright, Selenium, GitHub Actions
- **Tools:** Git, GitHub, Postman

---

<div align="center">

Pune, India · [abhinavsm0503@gmail.com](mailto:abhinavsm0503@gmail.com)

</div>
