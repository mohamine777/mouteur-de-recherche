# Information Retrieval Lab

**Compare classical search models, inspect TF-IDF weights, and evaluate ranking quality.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-111827?style=flat-square&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

An interactive academic laboratory for exploring how different information-retrieval models rank documents. It combines a Python search backend with a Next.js frontend and document-management workflow.

## Retrieval models

| Model | What it explores |
| --- | --- |
| Boolean | Exact logical query matching |
| Vector Space | TF-IDF ranking with cosine and alternative similarities |
| Extended Boolean | Graded Boolean relevance using a configurable p-norm |
| Fuzzy | Zadeh and Łukasiewicz variants |
| Probabilistic BIR | Relevance scoring based on probabilistic retrieval |

## Engineering highlights

- Upload, parse, index and manage PDF, DOCX, XLSX, CSV and TXT documents.
- Explore query suggestions, ranked snippets and per-document/term TF-IDF statistics.
- Compare retrieval models against ground-truth judgments.
- Apply relevance-feedback search and inspect precision, recall and F1 metrics.
- React/Next.js UI with charting and PDF-generation dependencies.

## Run locally

Requires Python 3 and Node.js.

```bash
git clone https://github.com/mohamine777/mouteur-de-recherche.git
cd mouteur-de-recherche/backend
python -m venv .venv
# Linux / macOS:
source .venv/bin/activate
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

In a second terminal, from the repository root:

```bash
cd frontend
npm ci
npm run dev
```

- Frontend: http://localhost:3000
- Interactive API documentation: http://localhost:8000/docs
- Optional frontend configuration: set `NEXT_PUBLIC_API_BASE=http://localhost:8000` in `frontend/.env.local`.

### Validate the frontend

```bash
cd frontend
npm run build
```

## Architecture

```mermaid
flowchart LR
    UI["Next.js interface"] --> API["FastAPI REST API"]
    API --> IDX["Document parsing and index"]
    IDX --> MODELS["Retrieval models"]
    MODELS --> API
    API --> UI
```


## Try the API

```bash
curl http://localhost:8000/health
curl -X POST http://localhost:8000/search -H "Content-Type: application/json" -d '{"query":"information retrieval","model":"vsm","measure":"cosine","top_k":5}'
```

| Endpoint | Purpose |
| --- | --- |
| `POST /index`, `POST /documents/upload` | Index documents |
| `POST /search` | Execute a selected retrieval model |
| `POST /search/feedback` | Search with relevance feedback |
| `POST /evaluation` | Compare models |
| `GET /stats/tfidf`, `GET /stats/term-tfidf` | Inspect index statistics |
| `GET /documents` | Browse the corpus |

## Scope and related work

This is an academic prototype using local files and a JSON index, intended for experimentation rather than production-scale search. Use sample or non-sensitive documents. For a focused VSM/BIR implementation with a written report, see [Document Search Engine](https://github.com/mohamine777/search_engine).

---

Explore more projects on [@mohamine777](https://github.com/mohamine777).
