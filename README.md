# RAG-AI

Ask questions about a PDF from the terminal. A small retrieval-augmented generation (RAG) pipeline: the PDF is split into chunks, embedded, stored in a Qdrant vector database, and the closest chunks are given to the model as context. Answers point you to the page they came from.

```
PDF ──> chunks (1000 chars, 400 overlap) ──> OpenAI embeddings ──> Qdrant
                                                                     │
question ──> embedding ──> similarity search ──> top chunks ──> GPT-4.1 ──> answer + page number
```

## Stack

Python, LangChain, OpenAI (`text-embedding-3-large`, `gpt-4.1`), Qdrant in Docker.

## Run it

```bash
docker compose up -d                 # Qdrant on localhost:6333
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env                 # add your OpenAI key

python qdrant.py path/to/file.pdf    # index the PDF (run once per file)
python chat.py                       # ask a question
```

## Files

| File | What it does |
|---|---|
| `qdrant.py` | Loads the PDF, chunks it, embeds the chunks and stores them in Qdrant |
| `chat.py` | Embeds the question, fetches the closest chunks, and asks the model to answer from them only |

## Limits

- One question per run, with no chat history.
- One collection, so indexing a second PDF mixes it with the first.
- No evaluation yet, so answer quality is unmeasured.
