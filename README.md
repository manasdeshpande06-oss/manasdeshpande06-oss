# Hi, I'm Manas Deshpande 👋

**Computer Engineering student (graduating 2027) building end-to-end AI/ML systems: RAG, Text-to-SQL, and predictive analytics.**

I design, build, and deploy AI products, from retrieval pipelines and evaluation harnesses to the live web apps on top. I'm looking for **AI/ML Engineer, Data Science, and Data Analyst** roles.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-manas--deshpande-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/manas-deshpande-764219330)
[![Email](https://img.shields.io/badge/Email-manasdeshpande06%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:manasdeshpande06@gmail.com)

---

## 🚀 Featured Projects

### [Datrix: AI-Powered Data Analytics Platform](https://github.com/manasdeshpande06-oss/ai-data-analyst) · [Live Demo](https://datrix-alpha.vercel.app/)
Ask business questions in plain English and get answers with no manual SQL. Each query is routed across 4 intent paths (data, document, hybrid, ambiguous).

- **98% Recall@5** (MRR 0.975) and **96.7% LLM-judged answer correctness** on 30 policy questions across 4 documents
- **100% intent-routing accuracy (110/110)**, including 40 unseen questions
- Per-user isolation with **PostgreSQL Row-Level Security**, session auth with CSRF protection, and an **80-test** automated suite
- Supports CSV uploads up to 10 MB, 100,000 rows, and 100 columns

`Python` `FastAPI` `Next.js` `TypeScript` `PostgreSQL` `Gemini API` `FAISS` `Sentence Transformers`

### [LearnSphere: Grounded RAG & Active Recall Platform](https://github.com/manasdeshpande06-oss/learnsphere) · [Live Demo](https://learnsphereai-app.vercel.app)
A study platform for PDFs and YouTube lectures that answers with citations, refuses when the sources don't support an answer, and turns your material into spaced-repetition flashcards.

- **100% Recall@5, 0.89 MRR@5, and 93.3% faithfulness & citation accuracy** on a 30-query evaluation suite
- Page- and timestamp-aware chunking, **pgvector** retrieval, and token streaming over **SSE**
- Runs within a **512 MB RAM / 0.1 CPU** free tier using batched Gemini embeddings and 25 MB / 150-page upload guards
- **67 passing pytest tests** covering cross-user and cross-document isolation, with CI on GitHub Actions
- SM-2-style spaced-repetition flashcards and a 2-tier YouTube ingestion pipeline (captions, with Gemini video fallback)

`Python` `FastAPI` `React` `PostgreSQL (pgvector)` `Gemini API` `LangGraph` `Docker` `GitHub Actions`

### [EV Guardian: AI-Powered Digital Twin for EV Predictive Maintenance](https://github.com/chaitru05/EV-Guardian)
Predictive-maintenance system built on battery, motor, thermal, and vehicle telemetry.

- Isolation Forest for anomaly detection; Random Forest and XGBoost for fault classification
- Battery SOC/SOH analytics and **LSTM** models for degradation trends and Remaining Useful Life (RUL) estimation

`Python` `Scikit-learn` `XGBoost` `LSTM` `React`

### 📊 Data Analytics
- [E-Commerce Sales Analysis](https://github.com/manasdeshpande06-oss/ecommerce-sales-analysis): 100,000+ transactions, 20+ SQL queries, and a 3-page Power BI dashboard with 15+ KPIs
- [Ola Data Analytics](https://github.com/manasdeshpande06-oss/Ola-analysis): 50,000+ ride-booking records, 15+ SQL queries, and an interactive Power BI dashboard

---

## 🛠️ Tech Stack

| Area | Tools |
| --- | --- |
| **Languages** | Python, SQL, JavaScript, TypeScript |
| **Machine Learning** | Scikit-learn, XGBoost, Random Forest, Isolation Forest, LSTM, Time-Series |
| **Generative AI & NLP** | Gemini API, Llama 3.2 / Ollama, RAG, Text-to-SQL, pgvector, FAISS, Sentence Transformers, LangGraph |
| **Backend & Frontend** | FastAPI, REST APIs, SSE, Pydantic, SQLAlchemy, React, Next.js, Node.js |
| **Data & BI** | Pandas, NumPy, Matplotlib, Plotly, Power BI, Excel |
| **Databases** | PostgreSQL (Neon, pgvector), MySQL, MongoDB |
| **Tools & Deployment** | Git, GitHub Actions, Docker, Render, Vercel, pytest |

---

## 🎓 Education & Certifications
- **B.E. in Computer Engineering**, MCT's Rajiv Gandhi Institute of Technology, University of Mumbai (CGPA 8.32/10, 2023 to 2027)
- Google Cloud Career Launchpad: Data Analytics and Cloud Engineering tracks (2026)

---

## 📫 Get in touch
Open to AI/ML Engineer, Data Science, and Data Analyst roles. Reach me on [LinkedIn](https://www.linkedin.com/in/manas-deshpande-764219330) or at [manasdeshpande06@gmail.com](mailto:manasdeshpande06@gmail.com).
