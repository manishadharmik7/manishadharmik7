# Hi, I'm Manisha 👋

**GenAI Engineer · AI Agents · LangGraph · RAG · Python · FastAPI**

Full-stack engineer and technical team lead with **4+ years** of experience. I'm the sole engineer behind a US client's 4 production apps, backends and web platforms, including an **LLM-assisted data pipeline running in production**.

I now specialize in **Generative AI and agentic systems**: tool-calling agents, LangGraph workflows with human-in-the-loop approval and persistent memory, and RAG pipelines with grounded, cited answers.

📍 Nagpur, India · Open to remote & relocation

---

## 🚀 Featured Projects

### 🤖 [AI Operations Agent](https://github.com/manishadharmik7/ai-operations-agent): IT/HR helpdesk agent
`LangGraph` `Tool Calling` `Human-in-the-Loop` `RAG` `ChromaDB` `Pydantic` `SQLAlchemy` `FastAPI`
- Built first as a **from-scratch ReAct loop** (no framework), then rebuilt as a **LangGraph StateGraph** with conditional routing
- Reads leave balances and tickets from SQL. Creates tickets only after **human approval** (interrupt/resume), with duplicate detection
- **Persistent memory** with a SQLite checkpointer and thread IDs. **Agentic RAG** over company runbooks with mandatory citations
- Hallucinations reduced with **code guards**, not only prompts: validated tool arguments, similarity thresholds, re-prompt node
- *In progress:* FastAPI streaming service, multi-agent supervisor, MCP server, evaluation & tracing, cloud deployment

### 📄 [Enterprise RAG API](https://github.com/manishadharmik7/enterprise-agentic-rag): question answering over company documents
`FastAPI` `LangChain` `ChromaDB` `BM25` `Groq` `Pytest`
- **Hybrid retrieval:** vector search + BM25 keyword search, merged with Reciprocal Rank Fusion
- PDF upload with validation, page-level citations, conversation memory and streaming responses
- Offline pytest suite covering retrieval, citations, upload security and error handling

### 🧠 [Personal Knowledge Base RAG](https://github.com/manishadharmik7/personal-kb-rag)
`LangChain` `ChromaDB` `Hugging Face` `Streamlit`
- RAG that classifies documents at ingestion time and routes queries by intent, running fully local with open-source models

### 📝 [Resume Screening & Matching](https://github.com/manishadharmik7/resume-screening-nlp)
`Sentence-BERT` `NLP` `Streamlit`
- Matches résumés to job descriptions with semantic similarity, and lists matched and missing skills

---

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| **Agentic AI** | LangGraph, Tool Calling, ReAct, Human-in-the-Loop, Agent Memory, Structured Output |
| **GenAI & LLMs** | LangChain, RAG, Prompt Engineering, Groq, OpenAI SDK, Claude, Hugging Face |
| **Retrieval** | ChromaDB, Embeddings, Sentence-Transformers, Hybrid Search (BM25 + vector), Chunking |
| **Backend** | Python, FastAPI, Flask, Pydantic, SQLAlchemy, SQLite, REST APIs |
| **ML & NLP** | Scikit-learn, Pandas, NumPy, Sentence-BERT, XGBoost |
| **Cloud & DevOps** | Docker, AWS (basics), GitHub Actions, Netlify, Cloudflare, Linode |
| **Mobile & Web** | Flutter, Dart, Riverpod, Firebase, Appwrite, Stripe |

---

## 💼 Experience

**Technical Team Lead (Full-Stack, Mobile & AI) · Swazei** · *Nov 2023 – present · Remote (US client)*
- Built an **LLM-assisted data pipeline** in production: Instagram Graph API sync → event extraction → LLM verification with strict structured output → human review before publishing
- Shipped 4 Flutter apps to the App Store and Google Play. Built a serverless backend with 15 functions. Run 6+ live sites

**Flutter Developer · MedCab** · *Jun 2022 – Oct 2023*
- Apps used by 50,000+ consumers and 500+ drivers (50K+ downloads)

---

## 📚 Currently Learning
Multi-agent systems · MCP · LLM evaluation (RAGAS) & tracing · Cloud LLM platforms (Azure OpenAI / AWS Bedrock)

---

## 🌐 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/manishadharmik)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?logo=githubpages&logoColor=white)](https://manishadharmik7.github.io/manishadharmik7.manisha_portfolio/)

📄 Résumé available on request via LinkedIn.
