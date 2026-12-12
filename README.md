# Bookworm: Alice in Wonderland

> A lightweight NLP engine that turns Project Gutenberg books into structured **book cards**: vocabulary metrics, topics, characters, a summary and similar titles, from a single book ID.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Poetry](https://img.shields.io/badge/Poetry-dependency%20management-60A5FA?logo=poetry&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-REST%20API-009688?logo=fastapi&logoColor=white)
![spaCy](https://img.shields.io/badge/spaCy-NER-09A3D5?logo=spacy&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-preprocessing-154F5B)
![scikit-learn](https://img.shields.io/badge/scikit--learn-TF--IDF%20%2F%20LSA-F7931E?logo=scikitlearn&logoColor=white)
![pytest](https://img.shields.io/badge/tested%20with-pytest-0A9EDC?logo=pytest&logoColor=white)

---

## Overview

**Bookworm** helps editors and publishers make sense of large book catalogs without reading every book. Give it a [Project Gutenberg](https://www.gutenberg.org/) book ID and it will:

1. download the book text (and strip the Gutenberg header/footer),
2. preprocess it with NLTK (tokenization, stopwords, lemmatization),
3. run a set of NLP analyses,
4. cache every intermediate result on disk so that subsequent calls are instant.

It is usable both as a **command-line tool** (Click) and as a **REST API** (FastAPI).

```bash
python bookworm.py --card 11
# Full book card for "Alice's Adventures in Wonderland"
```

## Features

| Feature | CLI flag | How it works |
|---|---|---|
| **Lexical diversity** | `--lexdiv` | Token counts on preprocessed text: `tok`, `typ`, `hap`, `ttr`, `mwl`, `mwf` |
| **Topic modeling** | `--topics` | Splits the book into chapters (or 1000-token chunks), then TF-IDF + Truncated SVD (LSA); 10 words per topic |
| **Named entities** | `--entities` | spaCy `en_core_web_sm` NER, filtered for false positives, sorted by frequency (characters and locations) |
| **Summarization** | `--summarize` | Extractive 3-sentence summary with sumy's LSA summarizer |
| **Similar books** | `--similar` | TF-IDF (5000 features) + cosine similarity against a 21-book curated corpus; works for any Gutenberg ID |
| **Book card** | `--card` | Aggregates Gutendex metadata and all of the above into one dict |

Other highlights:

- **Disk cache** (joblib) for raw books, preprocessed tokens and every NLP result.
- **Configurable data directory** through the `BOOKWORM_DATA_DIR` environment variable (defaults to `data/`).
- **Error mapping** in the API: unknown book -> `404`, Gutenberg unreachable -> `503`, timeout -> `504`.
- **Unit and integration tests** with pytest; Black + Ruff enforced via pre-commit.

## Tech Stack

- **Language:** Python 3.11
- **NLP / ML:** NLTK, spaCy, scikit-learn, sumy, NumPy
- **Interfaces:** Click (CLI), FastAPI + Uvicorn (REST API)
- **Data sources:** Project Gutenberg (book text), Gutendex API (metadata)
- **Tooling:** Poetry, joblib, pytest, pytest-cov, Black, Ruff, pre-commit

## Pipeline Diagrams

Each NLP task has its own pipeline diagram in [`diagrams/`](./diagrams).

<p align="center">
  <img src="diagrams/card.png" alt="Book card pipeline" width="600">
</p>

| Lexical diversity | Topics | Entities |
|:---:|:---:|:---:|
| <img src="diagrams/lexdiv.png" alt="Lexical diversity pipeline" width="260"> | <img src="diagrams/topics.png" alt="Topic modeling pipeline" width="260"> | <img src="diagrams/entities.png" alt="Entity extraction pipeline" width="260"> |
| **Summarizer** | **Similarity** | |
| <img src="diagrams/summarizer.png" alt="Summarization pipeline" width="260"> | <img src="diagrams/similarity.png" alt="Similarity pipeline" width="260"> | |

## Project Structure

```
.
├── bookworm.py              # CLI entry point (Click)
├── pyproject.toml           # Poetry: dependencies and dev tools
├── poetry.lock
├── CONTRIBUTING.md          # Git workflow, branches, commit conventions
├── .pre-commit-config.yaml  # Black + Ruff hooks
│
├── src/bookworm/
│   ├── fetcher.py           # Gutenberg download + Gutendex metadata + disk storage
│   ├── cache.py             # @cache_result decorator (joblib)
│   ├── preprocessor.py      # NLTK tokenization, stopwords, lemmatization
│   ├── card.py              # Book card aggregator
│   └── nlp/
│       ├── lexdiv.py        # Lexical diversity metrics
│       ├── topics.py        # LSA topic modeling (LDA variant for comparison)
│       ├── entities.py      # spaCy named entity recognition
│       ├── summarizer.py    # sumy LSA extractive summarization
│       └── similarity.py    # TF-IDF cosine similarity over the 21-book corpus
│
├── api/
│   ├── main.py              # FastAPI app, CORS, /health
│   ├── utils.py             # Exception -> HTTP status mapping
│   └── routers/
│       ├── books.py         # /books endpoints
│       └── analysis.py      # /analysis endpoints
│
├── tests/                   # pytest unit + integration tests
├── diagrams/                # Pipeline diagrams (one per task)
└── data/                    # books/, cache/, covers/ (generated, gitignored)
```

## Getting Started

### Prerequisites

- **Python 3.11** (spaCy is not compatible with Python 3.14)
- [Poetry](https://python-poetry.org/docs/#installation)
- An internet connection for the first run (books are downloaded from Gutenberg)

### Installation

```bash
git clone https://github.com/mathis091/alice-in-wonderland.git
cd alice-in-wonderland

# Install dependencies in a Poetry virtual environment
poetry env use 3.11
poetry install

# Download the spaCy English model (required for --entities and --card)
poetry run python -m spacy download en_core_web_sm

# Optional: install the pre-commit hooks (Black + Ruff)
poetry run pre-commit install
```

The NLTK resources (`punkt`, `punkt_tab`, `stopwords`, `wordnet`, `omw-1.4`) are downloaded automatically when the CLI starts.

### Run the CLI

```bash
poetry run python bookworm.py --help
poetry run python bookworm.py --card 11
```

### Run the API

```bash
poetry run uvicorn api.main:app --reload --host 0.0.0.0 --port 8000
```

Interactive Swagger documentation is then available at `http://localhost:8000/docs`.

## Usage

### CLI

```bash
python bookworm.py --lexdiv 11      # Lexical diversity
python bookworm.py --topics 11      # Topic modeling
python bookworm.py --entities 11    # Named entities
python bookworm.py --summarize 11   # 3-sentence summary
python bookworm.py --similar 11     # 5 most similar books
python bookworm.py --card 11        # Full book card
```

Replace `11` with any valid Gutenberg book ID. Several flags can be combined in one call.

| Flag | Output |
|---|---|
| `--lexdiv <ID>` | `{tok, typ, hap, ttr, mwl, mwf}` |
| `--topics <ID>` | `{1: [w1 … w10], 2: [...], ...}` |
| `--entities <ID>` | `{characters: [...], locations: [...]}` |
| `--summarize <ID>` | `string` |
| `--similar <ID>` | `[title1, …, title5]` |
| `--card <ID>` | `{info, lexdiv, topics, entities, summary, similar}` |

> The first `--similar` or `--card` call downloads and preprocesses the whole 21-book corpus, so it can take a while. Results are cached, so later calls return immediately.

### REST API

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Health check, returns `{"status": "ok"}` |
| `GET` | `/books/` | List the 21 curated books `{"books": [{id, title}, ...]}` |
| `GET` | `/books/{id}` | Gutendex metadata `{id, title, authors, bookshelves}` |
| `GET` | `/books/{id}/text` | Cleaned text `{"text": "..."}` |
| `GET` | `/analysis/{id}/lexdiv` | Lexical diversity metrics |
| `GET` | `/analysis/{id}/topics` | Topic modeling results |
| `GET` | `/analysis/{id}/entities` | Characters and locations |
| `GET` | `/analysis/{id}/summarize` | `{"summary": "..."}` |
| `GET` | `/analysis/{id}/similarity` | 5 most similar titles |
| `GET` | `/analysis/{id}/card` | Full book card |

```bash
curl http://localhost:8000/analysis/11/lexdiv
```

### Caching

| Cache file | Content |
|---|---|
| `data/books/{id}.txt` | Cleaned book text |
| `data/cache/preprocessed_{id}.joblib` | Clean token list |
| `data/cache/{lexdiv,topics,entities,summarize,similarity,card}_{id}.joblib` | NLP results |
| `data/cache/similarity_matrix_0.joblib` | 21 x 21 cosine similarity matrix |

Delete `data/cache/` to force a recomputation.

### Similarity Corpus

| Category | Books (Gutenberg ID) |
|---|---|
| Children / Young Adult | Alice's Adventures in Wonderland (11), Through the Looking-Glass (12), Peter Pan (16), The Wonderful Wizard of Oz (55), The Secret Garden (113), Treasure Island (120), The Jungle Book (236) |
| Crime & Mystery | The Return of Sherlock Holmes (108), The Memoirs of Sherlock Holmes (834), The Mysterious Affair at Styles (863), The Adventures of Sherlock Holmes (1661), Poirot Investigates (61262), The Murder of Roger Ackroyd (69087), The Big Four (70114) |
| Science-Fiction & Fantasy | The Time Machine (35), The War of the Worlds (36), Frankenstein (84), The Island of Doctor Moreau (159), Twenty Thousand Leagues under the Sea (164), Dracula (345), The Call of Cthulhu (68283) |

## Testing and Code Quality

```bash
# Unit tests only (fast, no internet required)
poetry run pytest tests/ -m "not integration" -v

# Integration tests (slow, require internet)
poetry run pytest tests/ -m integration -v

# Coverage report
poetry run pytest tests/ -m "not integration" --cov=src/bookworm --cov-report=term-missing

# Format and lint
poetry run black .
poetry run ruff check . --fix
```

## Screenshots

The project is a CLI and a JSON API with no graphical interface; the [pipeline diagrams](#pipeline-diagrams) above illustrate how each result is produced.

## Team

| Member | GitHub / git author | Main areas |
|---|---|---|
| Pornraksa Suksawaeng | `PornraksaSuksawaeng` | Data layer, named entities, book card, tests |
| Léo Bellard | `Leo Bellard` | Lexical diversity, summarization, REST API |
| Mathis Monnin | [@mathis091](https://github.com/mathis091) | Data layer, topic modeling, similarity, CLI |

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the branch strategy, commit conventions and PR rules.

## Context

This project was built in March 2026 as part of the second-year **Alice in Wonderland** AI module at [Epitech](https://www.epitech.eu/) Montpellier (Bachelor, promo 2028). It is a school project and is not intended for production use.
