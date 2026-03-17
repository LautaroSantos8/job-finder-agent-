# 💼 Job Finder Agent

> LLM-powered career matching application. Upload your CV and chat with an AI agent that searches for relevant job opportunities, summarises your profile, and writes personalised cover letters — all in one conversation.

---

## 📌 The Problem

Job searching is time-consuming: sifting through hundreds of listings, figuring out which ones actually match your profile, and writing a tailored cover letter for each. This app automates the matching and outreach writing, letting candidates focus on the interviews.

---

## 🏗️ How It Works

```
User uploads CV (PDF)
        │
        ▼
Resume Summarizer Chain  ──► Structured profile summary
        │
        ▼
Job Finder Agent  ──► Semantic search over jobs vector DB (ChromaDB)
        │
        ▼
Top matching jobs returned
        │
        ▼
Cover Letter Writer  ──► Personalised message to recruiter
```

**Factory pattern for LLM providers:** The app uses a `get_llm()` factory function that selects OpenAI or Gemini based on the `.env` config — swap providers without touching the rest of the code.

---

## ✨ Features

- **CV parsing** — extracts text from PDF uploads and summarises the candidate profile
- **Semantic job matching** — vector search over job listings using the candidate's profile summary
- **Conversational interface** — multi-turn chat to refine search, ask about specific roles, or get more matches
- **Cover letter generation** — auto-generates a personalised recruiter message for any listed job
- **Multi-provider support** — works with OpenAI GPT or Google Gemini, configurable via `.env`

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| LLM | OpenAI GPT or Google Gemini (configurable) |
| Orchestration | LangChain (LLMChain, PromptTemplate) |
| Vector DB | ChromaDB |
| Embeddings | LangChain text splitter + embeddings |
| Chat interface | Chainlit |
| Data | Pandas (CSV ingestion) |
| Testing | Pytest |
| Language | Python 3.10+ |

---

## 🚀 Getting Started

### Requirements

- Python 3.10+
- OpenAI API Key or Google Gemini API Key

### Installation

```bash
git clone https://github.com/LautaroSantos8/job-finder-agent
cd job-finder-agent

pip install -r requirements.txt
```

### Configuration

```bash
cp .env.example .env
```

Edit `.env`:

```env
# Choose provider: "openai" or "gemini"
LLM_PROVIDER="openai"

OPENAI_LLM_MODEL="gpt-4o-mini"
OPENAI_API_KEY="your-openai-api-key"

# Or use Gemini:
# LLM_PROVIDER="gemini"
# GEMINI_LLM_MODEL="gemini-2.5-flash"
# GOOGLE_API_KEY="your-google-api-key"

LANGCHAIN_VERBOSE=true
```

### Build vector database

```bash
python backend/etl.py
```

### Run

```bash
python -m chainlit run -w backend/app.py
```

### Tests

```bash
python -m pytest tests/
```

---

## 📁 Project Structure

```
job-finder-agent/
├── backend/
│   ├── app.py                        # Chainlit entry point
│   ├── etl.py                        # ETL pipeline → ChromaDB
│   ├── llm_factory.py                # get_llm() factory (OpenAI / Gemini)
│   ├── models/
│   │   ├── chatgpt_clone.py          # Base chat assistant
│   │   ├── jobs_finder.py            # Job search agent
│   │   ├── jobs_finder_agent.py      # Cover letter writer
│   │   └── resume_summarizer_chain.py
│   └── utils.py                      # PDF text extraction
├── dataset/
│   └── jobs.csv                      # Job listings dataset
├── tests/
│   ├── test_utils.py
│   ├── test_chatgpt_clone.py
│   └── test_job_finder_agent.py
└── requirements.txt
```

---

## 💡 Key Technical Decisions

**Chain of responsibility pattern:** Three independent chains (summariser → finder → cover letter writer) are composed rather than crammed into a single prompt. Each chain does one thing well, making the system easier to debug and extend.

**ETL pipeline before runtime:** Job embeddings are pre-computed and stored in ChromaDB rather than computed at query time. This makes search responses near-instant regardless of dataset size.

**Multi-provider factory:** Abstracting LLM selection behind `get_llm()` means the rest of the codebase never references a specific provider — switching from OpenAI to Gemini is a one-line `.env` change, useful for cost and availability management.

---

## 👤 Author

**Lautaro Santos Da Silveira**
[LinkedIn](https://www.linkedin.com/in/lautaro-santos-da-silveira-2a0852201/) · [GitHub](https://github.com/LautaroSantos8)
