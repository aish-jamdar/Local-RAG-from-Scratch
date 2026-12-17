<div align="center">
 
# 🔎 Local RAG from Scratch
 
**Ask questions about your own documents, entirely on your machine.**
 
[The Problem](#-the-problem) • [How It Works](#️-how-it-works) • [Getting Started](#-getting-started) • [What I Learned](#-what-i-learned)
 
</div>
 
---
 
A small Retrieval-Augmented Generation (RAG) pipeline written from scratch in Python. It answers questions about a set of Markdown documents using models that run locally through [Ollama](https://ollama.com), without LangChain or a vector database.
 
## 🎯 The Problem
 
A language model knows nothing about your private documents, such as a company handbook. When asked about them, it may guess and sound confident.
 
RAG addresses this by first finding the passages most relevant to a question, then asking the model to answer from those passages only. This project also instructs the model to say "I don't know" when the answer isn't there.
 
The sample data is an employee handbook for Byte Bistro, a coffee shop and coworking cafe.
 
## ⚙️ How It Works
 
```mermaid
flowchart LR
    A[Markdown files in docs/] --> B[Split into paragraphs]
    B --> C[Embed each chunk]
    Q[Your question] --> D[Embed question]
    C --> E[Cosine similarity: top 3 chunks]
    D --> E
    E --> F[Prompt: context + question]
    F --> G[Local LLM answers]
```
 
1. **Chunking:** every `.md` file in `docs/` is split on blank lines.
2. **Embedding:** each chunk is turned into a vector with `nomic-embed-text`.
3. **Retrieval:** the question is embedded and compared with every chunk using cosine similarity. The 3 closest chunks are kept.
4. **Generation:** `qwen3:4b-instruct` answers using those chunks as context.
 
## 🧰 Tech Stack
 
| Component | Choice |
|---|---|
| Language | Python 3.13 |
| Embedding model | `nomic-embed-text` (via Ollama) |
| Chat model | `qwen3:4b-instruct` (via Ollama) |
| Vector math | NumPy |
| HTTP client | Requests |
| Package manager | uv |
 
## 🚀 Getting Started
 
You need [Ollama](https://ollama.com) installed and running, and [uv](https://docs.astral.sh/uv/).
 
```bash
# Download the models
ollama pull nomic-embed-text
ollama pull qwen3:4b-instruct
 
# Clone and install
git clone https://github.com/aish-jamdar/Local-RAG-from-Scratch.git
cd Local-RAG-from-Scratch
uv sync
 
# Run from the project root
uv run python rag.py
```
 
> 💡 Type a question at the `Ask:` prompt. Press `Ctrl+C` to quit.
 
## 📄 Using Your Own Documents
 
Add `.md` files to the `docs/` folder and restart the script. Separate paragraphs with a blank line, since each paragraph becomes one chunk.
 
## 💬 Example Questions
 
- What are the opening hours on weekends?
- How do I swap a shift?
- What should I do if the espresso machine breaks?
- Do you offer health insurance? *(not in the handbook, so the expected answer is "I don't know")*
 
## 🛠️ Troubleshooting
 
| Problem | What to check |
|---|---|
| Connection error on start | Ollama is running at `localhost:11434` |
| `KeyError: 'embeddings'` or `'message'` | Both models have been pulled |
| `docs/` files not found | You are running the script from the project root |
 
## 📁 Project Structure
 
```
.
├── docs/
│   └── handbook.md     # Sample knowledge base
├── src/rag/            # Package scaffold
├── rag.py              # The RAG pipeline
├── pyproject.toml      # Project metadata and dependencies
└── uv.lock             # Locked dependency versions
```
 
## 💡 What I Learned
 
- RAG is a few clear steps (chunk, embed, retrieve, generate) that can be built without a framework.
- Embeddings let you search by meaning, not only by matching keywords.
- Cosine similarity is a short NumPy expression.
- The quality of an answer depends on retrieving the right chunks.
- Prompt instructions can tell a model to stay within the given context, though they don't guarantee it.
- Ollama makes it possible to run both models on my own machine through a simple HTTP API.
 
## 🔭 Limitations and Next Steps
 
- Embeddings are rebuilt on every run. Saving them to disk or a vector database would fix this.
- Paragraph splitting is basic. Keeping headings with their text and adding overlap could improve retrieval.
- `nomic-embed-text` is designed to use `search_document:` and `search_query:` prefixes, which are not added yet.
- There is no error handling if Ollama isn't running or a model is missing.
- Answers don't show which chunks they came from.
 
## 👤 Author
 
[aish-jamdar](https://github.com/aish-jamdar)
 
