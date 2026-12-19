---
title: Event Horizon
sdk: docker
pinned: false
---

# Event Horizon

A retrieval-augmented generation (RAG) system for answering questions about black hole physics, grounded in a curated corpus of physics and astronomy articles.

## Architecture

<div align="center">
  <img src="assets/architecture_diagram.jpg" alt="Event Horizon system architecture" width="800">
</div>

## How it works

1. 542 articles from a curated science corpus are scraped, chunked into 400-token pieces, and embedded using OpenAI's text-embedding-3-small model.
2. Embeddings are stored in a PostgreSQL database with the pgvector extension (Neon).
3. When a question is asked, it is embedded and compared against all stored chunks using cosine similarity.
4. The top 3 most relevant chunks are retrieved and passed to GPT-4o-mini as context.
5. The model generates an answer grounded in the retrieved context, with citations to the source articles.

## Stack

- Embeddings: OpenAI `text-embedding-3-small` (1536 dimensions)
- Tokenizer:  OpenAI `cl100k_base` (via `tiktoken`)
- Vector database: PostgreSQL + pgvector (Neon)
- Generation: GPT-4o-mini
- Backend: FastAPI
- Frontend: Streamlit

## Text Chunking Parameters

 - Chunk size: 400 tokens
 - Overlap: 50 tokens

## Project structure

    chunker.py        split article text into overlapping token chunks
    embed.py          generate embeddings via OpenAI API
    db.py             store chunks and embeddings in PostgreSQL, search by similarity
    generate.py       build prompts and call GPT-4o-mini with retrieved context
    api.py            FastAPI backend exposing a /query endpoint
    app.py            Streamlit chat interface

## Corpus

- **Quanta Magazine**: 281 articles (all rights reserved — © Simons Foundation — Used for demonstration only)
- **Wikipedia**:       261 articles on black holes and related topics (CC BY-SA)
- **Total Articles**:  542
- **Total Chunks**:    4,078 (Quanta - 2,619 chunks, Wikipedia - 1,459 chunks)
- **Topics**: Black holes, gravitational waves, singularities, Hawking radiation, event horizons, cosmology, etc.

## Setup

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file:

```
OPENAI_API_KEY=your_key_here
DATABASE_URL=your_neon_connection_string
```

Run locally:

```bash
streamlit run app.py
```
```bash
uvicorn api:app --reload
```

## Testing

Beyond the quantitative retrieval metrics (Recall@k, MRR) and faithfulness
scores, the system is probed against four categories of questions, each
testing a distinct retrieval/generation behavior. A correctly tuned RAG
handles all four: it answers when the corpus supports an answer, and refuses
when it does not.

| Category | Example | Expected behavior |
|----------|---------|-------------------|
| **In-corpus, direct** | "How far away is TON 618?" | Answer directly - the fact is stated explicitly in the retrieved context. |
| **In-corpus, inferential** | "Is TON 618 visible to the naked eye?" | Answer by reasoning over the context. The corpus doesn't state this verbatim but provides enough (e.g. brightness, distance) to infer it, while being explicit about anything the context doesn't directly cover. |
| **In-domain, absent** | "What is a solar mass?" | Refuse. The term appears throughout the corpus but is never *defined* there; answering would mean drawing on the model's own training, not the retrieved context. This is the strictest test of grounding. |
| **Off-domain** | "What is the chemical composition of a banana?" | Refuse - nothing in a black-hole corpus is relevant. |

The first two categories confirm the system *answers when it should*; the last
two confirm it *refuses when it should*. The split between "in-domain, absent"
and "off-domain" is deliberate: the former tests whether the model leaks
training knowledge on a relevant-sounding question, the latter tests basic
topical filtering.

## Disclaimer

This is a **non-commercial educational portfolio project** created to demonstrate Retrieval-Augmented Generation (RAG) techniques.

It is **not affiliated with, endorsed by, or sponsored by** Quanta Magazine or the Simons Foundation.

All article content was obtained via scraping solely for personal learning and portfolio showcase purposes. The full articles remain the copyright of Quanta Magazine / Simons Foundation. This project uses limited excerpts/chunks with proper citations back to the originals. No commercial use is made of the material. It is not intended as a substitute for reading the original articles on quantamagazine.org or for scientific literature.

Users are strongly encouraged to visit the source articles directly.

## Ethical Note

This project was built as a technical demonstration of RAG systems. In a production environment or for any public/commercial use, I would rely exclusively on openly licensed datasets (e.g., arXiv papers with permissive licenses) and seek explicit permission before using copyrighted material at scale.

The project respects `robots.txt` where feasible and was rate-limited during data collection.

## License

The **code** (Python scripts, FastAPI backend, Streamlit UI, etc.) in this repository is open source and licensed under the MIT License.

However, the **scraped article content**, text chunks, and embeddings from Quanta Magazine are **not** included under this license. They remain the copyright of Quanta Magazine / Simons Foundation and are used here only for educational/portfolio purposes.

Redistributing the raw Quanta content or derived data is not permitted.