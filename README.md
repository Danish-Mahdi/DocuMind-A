# DocuMind AI

AI-powered Document Intelligence & Retrieval-Augmented Generation (RAG) platform.

Upload documents, automatically classify and index them, then chat with your documents using semantic search and LLM-powered question answering.

---

## Features

- PDF, DOCX, and TXT document support
- Automatic document classification
- Structured information extraction
- Semantic search using vector embeddings
- Retrieval-Augmented Generation (RAG)
- Source-grounded answers
- Multi-document querying
- Clean and responsive web interface

---

## Tech Stack

| Layer | Technology |
|---------|------------|
| Backend | FastAPI |
| LLM | Groq |
| Embeddings | FastEmbed (BGE Small) |
| Vector Store | In-Memory Vector Database |
| Frontend | HTML, CSS, JavaScript |
| Deployment | Docker |

---

## Architecture

```text
Document Upload
      ↓
Text Extraction
      ↓
Chunking
      ↓
Embeddings
      ↓
Vector Store
      ↓
Semantic Retrieval
      ↓
Groq LLM
      ↓
Grounded Response
```

---

## Project Structure

```text
backend/
├── extraction.py
├── chunking.py
├── embeddings.py
├── classifier.py
├── vectorstore.py
├── rag.py
├── requirements.txt

frontend/
├── index.html
├── style.css
├── app.js
```

---

## Configuration

```bash
cp .env.example .env
```

Edit `.env` and set:

```bash
GROQ_API_KEY=your_groq_api_key
PORT=7893
```

`PORT` is the listen port. On a server, set it to whatever port your host assigns (for example `7893` or `3000`).

---

## Run Locally

```bash
git clone https://github.com/Danish-Mahdi/DocuMind-AI.git
cd DocuMind-AI

python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install -r backend/requirements.txt

cp .env.example .env
# edit .env and add GROQ_API_KEY (+ PORT if needed)

uvicorn main:app --reload --host 0.0.0.0 --port ${PORT:-7893}
```

Open:

```text
http://localhost:7893
```

---

## Run on a Server

Set the port your host gives you in `.env` (or export it in the shell), then bind to all interfaces:

```bash
cd DocuMind-AI

python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt

cp .env.example .env
# set GROQ_API_KEY and PORT in .env

# load PORT from .env, then start
export $(grep -v '^#' .env | xargs)
uvicorn main:app --host 0.0.0.0 --port ${PORT}
```

Example if the host assigns port `7893`:

```bash
# in .env
PORT=7893

# or one-shot without editing .env:
PORT=7893 uvicorn main:app --host 0.0.0.0 --port 7893
```

Open:

```text
http://YOUR_SERVER_IP:PORT
```

Keep the process running with something like `systemd`, `tmux`, or `nohup`:

```bash
nohup uvicorn main:app --host 0.0.0.0 --port ${PORT} > documind.log 2>&1 &
```

### Docker (optional)

```bash
docker build -t documind .
docker run --rm -p ${PORT:-7893}:${PORT:-7893} \
  -e PORT=${PORT:-7893} \
  -e GROQ_API_KEY=your_groq_api_key \
  documind
```

---

## Demo

Add your Groq API key in `.env`, upload a document, and start asking questions.

### Example Queries

- What type of document is this?
- Summarize this document.
- What are the key requirements?
- Explain the implementation plan.
- What dates or entities are mentioned?

---

## Future Enhancements

- Persistent vector database (ChromaDB, Qdrant, Pinecone)
- OCR support for scanned PDFs
- Multi-user authentication
- Cloud deployment
- Advanced document analytics
- Hybrid search (keyword + semantic retrieval)

---
**Built with FastAPI, Groq, and FastEmbed**
