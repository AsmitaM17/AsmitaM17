# Asmita Mukherjee

AI Engineer (fresher) | Python, RAG, LLM applications, evaluation | Computer Science Engineering, 2026

I build AI applications that answer from real data, and I measure whether they are right. My focus is retrieval-augmented generation (RAG), evaluation, and tool-using assistants.

**Open to:** AI Engineer, GenAI Developer, Software Engineer roles. Remote or on-site.
**LinkedIn:** [linkedin.com/in/asmita-mukherjee-job](https://linkedin.com/in/asmita-mukherjee-job)

## Projects

### [URL RAG Chatbot](https://github.com/AsmitaM17/url-rag-chatbot)
**Problem:** Getting answers from a web page means reading the whole page.
**What it solves:** Paste a URL, ask a question, and get an answer grounded in that page's content. Retrieval uses ChromaDB and MiniLM embeddings; answers come from a local Ollama model (gemma2:2b).
**Stack:** Python, Streamlit, ChromaDB, sentence-transformers, Ollama, BeautifulSoup
**In progress:** an evaluation harness that measures retrieval recall@k and answer faithfulness on a fixed question set, to choose chunk size and top-k with numbers.

### [Semantic Job Finder](https://github.com/AsmitaM17/semantic-job-finder)
**Problem:** Job listings are ranked by keywords, which misses good matches.
**What it solves:** Ranks job listings by semantic similarity to a profile, stores results in SQLite, and can write short fit notes with a local model.
**Stack:** Python, Streamlit, SQLite, ChromaDB, Ollama

### [College Management System](https://github.com/AsmitaM17/college-Management-system)
**Problem:** Student and faculty records are managed across paper forms and spreadsheets.
**What it solves:** Role-based login and CRUD for students and faculty, with a REST API between the front end and the database.
**Stack:** React, Flask, MySQL, REST APIs
**In progress:** a records assistant that answers questions by calling the same API, with role checks enforced in the backend.

### [Job Tracker](https://github.com/AsmitaM17/job-tracker)
**Problem:** Job applications get lost across inboxes and spreadsheets, and follow-ups get missed.
**What it solves:** Tracks each application with status, follow-up dates, and a keyword match against the job description.
**Stack:** Python (in progress)

## Skills

- **AI:** RAG, embeddings, vector search (ChromaDB), LLM applications, Ollama, evaluation
- **Languages:** Python, Java, JavaScript, SQL, C
- **Web:** Flask, React, Streamlit, REST APIs
- **Data:** MySQL, SQLite, MongoDB
- **Tools:** Git, GitHub, Docker

## Currently learning

- Measuring LLM output quality: retrieval metrics, faithfulness checks, adversarial testing
- Tool-calling assistants with permission checks in the backend

I write about what I build on LinkedIn, mostly AI engineering with honest notes on what failed.
