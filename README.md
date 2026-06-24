# SDG RAG Assistant

A local, offline Retrieval-Augmented Generation (RAG) pipeline that answers questions about the **UN Sustainable Development Goals (SDGs)** using your own PDF documents — no internet connection or API keys required.

## How it works

1. **Load** — PDF documents are loaded from the `data/` folder using `PyPDFLoader`.
2. **Split** — Text is chunked into overlapping segments (`RecursiveCharacterTextSplitter`) for better retrieval granularity.
3. **Embed** — Chunks are embedded locally using Ollama's `nomic-embed-text` model.
4. **Store** — Embeddings are persisted in a local **Chroma** vector database.
5. **Retrieve & Answer** — On each query, the top-k most relevant chunks are retrieved and passed as context to a local **Llama 3.2** model (via Ollama), which answers strictly from that context.

## Tech stack

- [LangChain](https://www.langchain.com/) (community + Ollama integrations)
- [Ollama](https://ollama.com/) — local embeddings (`nomic-embed-text`) and LLM (`llama3.2`)
- [Chroma](https://www.trychroma.com/) — local vector store
- Python 3.11

## Setup

```bash
# 1. Create and activate a virtual environment
py -3.11 -m venv venv
venv\Scripts\activate   # Windows

# 2. Install dependencies
pip install -r requirements.txt

# 3. Pull required Ollama models
ollama pull nomic-embed-text
ollama pull llama3.2

# 4. Add your SDG PDF documents to the data/ folder

# 5. Run the pipeline
python rag.py
```

## Usage

Once running, ask questions directly in the terminal:

```
Ask a question (type 'exit' to quit): What is SDG 13 about?
```

Type `exit` to quit.

## Project structure

```
.
├── data/             # SDG PDF source documents
├── chroma_db/        # Persisted vector store (auto-generated, gitignored)
├── rag.py            # Main pipeline script
├── requirements.txt
└── README.md
```

## Notes

- Answers are generated **only** from retrieved document context — if the answer isn't in the provided PDFs, the model responds with "I don't know."
- Fully offline after initial model downloads — no API costs, no data leaves your machine.

