# RAG
# 🚀 RAG Career Advisor — 2026 High-Tech Job Skills

> A production-grade **Retrieval-Augmented Generation (RAG)** system built in Python that answers career questions about landing high-tech jobs in 2026. Built using FAISS, sentence-transformers, LangChain, and HuggingFace Transformers — the exact stack used in real-world AI products.

---

## 📌 What Is This Project?

This project is a **question-answering AI system** that reads a curated knowledge base (`tech_skills_2026.txt`) covering essential skills, salaries, tools, certifications, and roles in the tech industry — and answers your questions about them intelligently.

Instead of a generic chatbot that might make things up, this system uses **RAG** to:
1. Search the knowledge base for the most relevant information
2. Hand that information to an AI language model as context
3. Generate a grounded, accurate answer — based only on what's in the document

It's a beginner-friendly yet production-realistic implementation that demonstrates skills hiring managers actively look for in 2026.

---

## ✨ Features

- 📄 **Custom knowledge base** — 9 sections covering AI/ML, Cloud, DSA, Data Engineering, Security, Soft Skills, Salaries, Certifications, and Tools
- 🔍 **Semantic search** — finds the most *meaningfully relevant* chunks, not just keyword matches
- 🧠 **Local LLM** — runs entirely on your machine, no API key required
- 📊 **Retrieval evaluation** — scores each answer with cosine similarity metrics
- 🚨 **Hallucination testing** — out-of-scope queries return "I do not have that information" instead of invented answers
- ⚡ **Latency tracking** — measures response time per query
- 🎛️ **Single CONFIG dict** — all settings in one place for easy tuning

---

## 🗂️ Project Structure

```
rag-career-advisor-2026/
│
├── tech_skills_rag_2026.ipynb   # Main Jupyter notebook (15 cells, fully commented)
├── tech_skills_2026.txt         # Knowledge base — 2026 high-tech job skills guide
└── README.md                    # This file
```

---

## 🧱 Tech Stack

| Component | Library / Tool | Purpose |
|---|---|---|
| Document chunking | `langchain-text-splitters` | Splits the knowledge base into overlapping pieces |
| Embeddings | `sentence-transformers` (all-MiniLM-L6-v2) | Converts text to 384-dimensional semantic vectors |
| Vector search | `faiss-cpu` (IndexFlatL2) | Finds the most similar chunks to a query |
| Text generation | `transformers` (google/flan-t5-base) | Reads context + writes natural language answers |
| Evaluation | `sentence-transformers` cosine similarity | Scores retrieval quality per query |
| Numerics | `numpy` | Vector math and averaging scores |

---

## How It Works

The pipeline follows the classic **R → A → G** pattern:

```
Your Question
     │
     ▼
┌─────────────────────────────────────┐
│  RETRIEVE                           │
│  Embed the question into a vector.  │
│  Search FAISS for top-3 matching    │
│  chunks from the knowledge base.    │
└──────────────┬──────────────────────┘
               │  (top 3 relevant passages)
               ▼
┌─────────────────────────────────────┐
│  AUGMENT                            │
│  Build a structured prompt:         │
│  "Context: [passages]               │
│   Question: [your question]         │
│   Answer:"                          │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  GENERATE                           │
│  Send augmented prompt to flan-t5.  │
│  Model writes answer grounded in    │
│  the provided context only.         │
└──────────────┬──────────────────────┘
               │
               ▼
          Your Answer ✅
```

---

## 🚀 Getting Started

### Option 1: Google Colab (Recommended for beginners)

1. Open [Google Colab](https://colab.research.google.com/)
2. Upload `tech_skills_rag_2026.ipynb`
3. Upload `tech_skills_2026.txt` (or let Cell 3 auto-generate it)
4. Click **Runtime → Run all**
5. Watch the system build and answer questions live

### Option 2: Run Locally

**Prerequisites:** Python 3.8+, pip

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/rag-career-advisor-2026.git
cd rag-career-advisor-2026

# Install dependencies
pip install transformers sentence-transformers faiss-cpu langchain langchain-text-splitters numpy

# Launch Jupyter
jupyter notebook tech_skills_rag_2026.ipynb
```

> **Note:** The embedding model (~90MB) and generation model (~300MB) download automatically on first run from HuggingFace Hub.

---

## 📓 Notebook Walkthrough

| Cell | Title | What It Does |
|---|---|---|
| 1 | Install dependencies | Installs all required libraries via pip |
| 2 | Import & configure | Loads libraries, sets up the CONFIG dict |
| 3 | Create knowledge base | Writes tech_skills_2026.txt to disk |
| 4 | Chunk the document | Splits into 300-char overlapping pieces using LangChain |
| 5 | Generate embeddings | Converts every chunk to a 384-dim vector |
| 6 | Build FAISS index | Indexes all vectors for fast similarity search |
| 7 | Load generator | Loads google/flan-t5-base for answer generation |
| 8 | rag_answer() function | The full RAG pipeline wired together |
| 9 | Query 1 | "What skills do I need to become an AI/ML Engineer?" |
| 10 | Query 2 | "What is the salary for a Data Scientist in 2026?" |
| 11 | Query 3 | "Which certifications are most valuable?" |
| 12 | Query 4 | Hallucination test — out-of-scope restaurant question |
| 13 | Evaluation dashboard | Prints similarity scores + latency for all queries |
| 14 | Interactive mode | Change YOUR_QUESTION and get custom answers |
| 15 | Summary | What you built and next steps to level up |

---

## 📚 Knowledge Base Contents (tech_skills_2026.txt)

The knowledge base covers 9 sections curated for 2026 hiring trends:

- **Section 1 — AI & Machine Learning** — LLMs, RAG, AI Agents, Vector DBs, MLOps, Evaluation
- **Section 2 — Cloud & Infrastructure** — AWS, GCP, Azure, Docker, Kubernetes, CI/CD
- **Section 3 — Software Engineering** — Python, System Design, DSA, Databases, TypeScript
- **Section 4 — Data Engineering** — Spark, Airflow, dbt, Kafka, SQL, Snowflake
- **Section 5 — Security & Responsible AI** — LLM Security, GDPR, Bias Mitigation
- **Section 6 — Soft Skills** — Communication, Open Source, Continuous Learning
- **Section 7 — Roles & Salaries** — 6 in-demand roles with US salary ranges
- **Section 8 — Certifications** — AWS ML, Google ML Engineer, CKA, HuggingFace, and more
- **Section 9 — Tools & Frameworks** — Full AI/ML, backend, frontend, DevOps, data, and monitoring stacks

---

## 🎯 Example Queries to Try

```python
# Paste any of these into Cell 14 as YOUR_QUESTION

"What skills do I need for an AI/ML Engineer role?"
"What is the salary range for a Full-Stack AI Engineer?"
"Which cloud certifications are most valuable in 2026?"
"What tools should I learn for MLOps?"
"How important is Kubernetes for a backend engineer?"
"What is the fastest growing job in tech in 2026?"
"What databases should I learn as a data engineer?"
"How can I prepare for FAANG system design interviews?"
```

---

## 📊 Sample Output

```
=================================================================
🔍 QUERY: What skills do I need to become an AI ML Engineer?
=================================================================

📚 RETRIEVED CONTEXT (top-3 chunks):

  Chunk 1 | Similarity: 0.812 ████████████████
  MLOps and Model Deployment: Deploying ML models with FastAPI,
  serving them via Docker containers, monitoring with MLflow...

  Chunk 2 | Similarity: 0.774 ███████████████
  Large Language Models LLMs: Understanding transformer architecture,
  fine-tuning LoRA QLoRA, and prompt engineering is mandatory...

  Chunk 3 | Similarity: 0.751 ███████████████
  AI/ML Engineer: Median salary $185,000 to $280,000 in the US.
  Requires Python, PyTorch, LLM fine-tuning, RAG, MLOps...

🤖 ANSWER:
  Python, PyTorch, LLM fine-tuning, RAG pipelines, MLOps,
  and cloud deployment.

⚡ Latency: 3241ms
=================================================================
```

---

## 🔧 Configuration

All tuneable parameters live in the `CONFIG` dict in Cell 2:

```python
CONFIG = {
    'knowledge_file'  : 'tech_skills_2026.txt',  # Path to your knowledge base
    'embed_model'     : 'all-MiniLM-L6-v2',       # Embedding model (local, 90MB)
    'gen_model'       : 'google/flan-t5-base',     # Generation model (local, 300MB)
    'chunk_size'      : 300,                        # Max characters per chunk
    'chunk_overlap'   : 50,                         # Overlap between chunks
    'top_k'           : 3,                          # Chunks retrieved per query
    'max_new_tokens'  : 200,                        # Max answer length
}
```

### Swapping the Generator (Recommended Upgrades)

| Model | How to use | Quality |
|---|---|---|
| google/flan-t5-base | Default, free, local | ⭐⭐ |
| google/flan-t5-large | Change gen_model in CONFIG | ⭐⭐⭐ |
| OpenAI gpt-4o | Use openai library + API key | ⭐⭐⭐⭐⭐ |
| Anthropic claude-3-5-sonnet | Use anthropic library + API key | ⭐⭐⭐⭐⭐ |
| Llama 3 via Ollama | Install Ollama, run locally | ⭐⭐⭐⭐ |

---

## 🔍 Retrieval Quality Scores

After running all queries, the Evaluation Dashboard (Cell 13) shows:

```
=================================================================
📊 RAG EVALUATION DASHBOARD
=================================================================
Query                               Avg Similarity      Latency
-----------------------------------------------------------------
AI/ML Engineer skills                    0.782 ████████████   3241ms
Data Scientist salary                    0.751 ████████████   2987ms
Valuable certifications                  0.768 ████████████   3102ms
Out-of-scope (restaurant)                0.187 ███             2844ms
=================================================================

Score guide:
   > 0.70   Excellent — very relevant context found
   0.50-0.70  Good — mostly relevant context
   0.30-0.50  Moderate — some relevant context
   < 0.30   Poor — query likely out of scope
```

---

## 🧠 Skills This Project Demonstrates

This project was specifically designed to showcase the skills that hiring managers at top tech companies evaluate in 2026:

| Skill | Where It Appears |
|---|---|
| RAG pipeline architecture | Cell 8 — rag_answer() function |
| Semantic chunking strategy | Cell 4 — RecursiveCharacterTextSplitter |
| Embedding generation | Cell 5 — SentenceTransformer.encode() |
| FAISS vector indexing | Cell 6 — IndexFlatL2 |
| Prompt engineering | Cell 8 — structured prompt with role + rules + context |
| HuggingFace Transformers | Cell 7 — pipeline('text2text-generation') |
| Retrieval evaluation | Cell 13 — cosine similarity dashboard |
| Hallucination prevention | Cell 12 — out-of-scope query handling |
| MLOps best practices | Cell 2 — CONFIG dict, timing, structured returns |
| Clean, documented code | All cells — docstrings, comments, type hints |

---

## 🚧 Limitations

- `google/flan-t5-base` is a small model — answers are factual but can feel short. Swap for GPT-4o or Claude for polished natural language.
- The knowledge base is static text. For real-time updates, integrate a live data source and re-embed on change.
- `IndexFlatL2` does exact search — fast enough for small datasets but not scalable to millions of chunks. Use `IndexIVFFlat` or Pinecone for production scale.
- No persistent storage — the FAISS index is rebuilt every session. Add `faiss.write_index()` / `faiss.read_index()` to save it to disk.

---

## 🛤️ Next Steps to Level Up

```
Level 1 (Done ✅)  →  Local RAG with FAISS + flan-t5
Level 2            →  Swap flan-t5 with OpenAI / Claude API
Level 3            →  Replace FAISS with Pinecone or Chroma (persistent)
Level 4            →  Add RAGAS evaluation (faithfulness, answer relevance)
Level 5            →  Wrap in a FastAPI endpoint (/ask)
Level 6            →  Dockerize and deploy to AWS Lambda or Render
Level 7            →  Build a React/Next.js chat UI on top
Level 8            →  Add multi-document support + metadata filtering
```

---

## 📦 Dependencies

```
transformers
sentence-transformers
faiss-cpu
langchain
langchain-text-splitters
numpy
```

Install all at once:

```bash
pip install transformers sentence-transformers faiss-cpu langchain langchain-text-splitters numpy
```

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙌 Acknowledgements

- [HuggingFace](https://huggingface.co/) — for open-source models and the `transformers` library
- [Facebook AI Research](https://github.com/facebookresearch/faiss) — for FAISS
- [LangChain](https://python.langchain.com/) — for the text splitter
- [Google](https://huggingface.co/google/flan-t5-base) — for the flan-t5 model family
- [sentence-transformers](https://www.sbert.net/) — for the all-MiniLM-L6-v2 embedding model

---

## 👤 Author

Built as a portfolio project demonstrating production RAG skills for high-tech job applications in 2026.

> ⭐ If this project helped you understand RAG, consider starring it on GitHub!
