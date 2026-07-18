# Semantic Search System

A FastAPI-based semantic search engine that combines sentence embeddings, a FAISS vector index, fuzzy clustering, and a semantic query cache to return relevant documents for natural-language queries.

## How It Works

1. **Data loading** — Loads the [20 Newsgroups](https://scikit-learn.org/stable/datasets/real_world.html#the-20-newsgroups-text-dataset) dataset (first 2000 documents) via scikit-learn and cleans the text (lowercasing, removing emails, stripping non-alphabetic characters).
2. **Embedding** — Encodes documents and queries into dense vectors using the `all-MiniLM-L6-v2` Sentence-Transformers model.
3. **Vector search** — Stores document embeddings in a FAISS `IndexFlatL2` index for fast nearest-neighbor lookup.
4. **Clustering** — Groups document embeddings into 10 clusters using fuzzy c-means (`scikit-fuzzy`), and tags each query with its dominant cluster.
5. **Semantic caching** — Before running a full vector search, checks whether a semantically similar query (cosine similarity above a threshold) has already been answered, and returns the cached result if so.

## Project Structure

```
semantic_search_system/
├── api/
│   └── main.py                 # FastAPI app and endpoints
├── data_loader.py               # Loads and cleans the dataset
├── embeddings/
│   └── embedder.py              # Sentence-Transformer wrapper
├── vector_store/
│   └── faiss_store.py           # FAISS index wrapper
├── clustering/
│   └── fuzzy_cluster.py         # Fuzzy c-means clustering
├── cache/
│   └── semantic_cache.py        # Similarity-based query cache
├── utils/
│   └── preprocessing.py         # Text cleaning utilities
├── index.html                   # Simple front-end for querying the API
└── requirements.txt
```

## API Endpoints

| Method | Endpoint       | Description                                              |
|--------|----------------|------------------------------------------------------------|
| POST   | `/query`       | Runs a semantic search for a given query. Body: `{"query": "your text here"}` |
| GET    | `/cache/stats` | Returns cache statistics (total entries, hits, misses, hit rate) |
| DELETE | `/cache`       | Clears the semantic cache                                  |

### Example query response

```json
{
  "query": "graphics card driver issue",
  "cache_hit": false,
  "matched_query": null,
  "similarity_score": null,
  "result": "...top matching document...",
  "dominant_cluster": 3
}
```

## Getting Started

### Prerequisites

- Python 3.9+
- pip

### Installation

```bash
git clone https://github.com/<your-username>/semantic-search-system.git
cd semantic-search-system
pip install -r requirements.txt
```

### Run the API

```bash
uvicorn api.main:app --reload
```

The API will be available at `http://localhost:8000`. On startup it downloads the dataset, generates embeddings, builds the FAISS index, and fits the clustering model — this may take a minute or two the first time.

Interactive API docs are available at `http://localhost:8000/docs`.

### Try it out

```bash
curl -X POST http://localhost:8000/query \
  -H "Content-Type: application/json" \
  -d '{"query": "space shuttle launch"}'
```

You can also open `index.html` in a browser for a simple front-end to send queries to the running API.

## Notes

- The dataset and models are loaded into memory at startup, so the first request after launch will be slower while embeddings and the index are built.
- The cache threshold (cosine similarity > 0.85 by default) can be tuned in `cache/semantic_cache.py`.
- The number of clusters (default 10) can be tuned in `api/main.py` where `FuzzyCluster` is instantiated.

