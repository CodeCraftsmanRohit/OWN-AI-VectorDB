
```markdown
# C++ Vector Database & Local RAG Engine

A lightweight, from-scratch vector database engine designed to explore the internal mechanics of production systems like Pinecone, Weaviate, and Chroma.

This project implements core spatial search algorithms (HNSW, KD-Tree, Brute Force) in pure C++ and exposes them via a REST API. It also features an integrated Retrieval-Augmented Generation (RAG) pipeline, connecting the custom C++ indexing engine with local Large Language Models via Ollama.

## 🚀 System Architecture & Capabilities

The engine is built around a unified interface that supports dynamically switching between indexing strategies and distance metrics to benchmark performance in high-dimensional spaces.

### Core Features
* **Algorithmic Benchmarking:** Side-by-side implementation and execution of HNSW (approximate, O(log N)), KD-Tree (exact, O(log N)), and Brute Force (exact, O(N*d)) search algorithms.
* **Distance Metrics:** Supports Cosine Similarity, Euclidean, and Manhattan distance calculations.
* **Document Chunking & Embedding:** Automates the ingestion of raw text, chunking it into overlapping segments, and embedding it using `nomic-embed-text` (768D).
* **End-to-End RAG Pipeline:** Takes user queries, performs semantic search against the HNSW index to retrieve context, and streams generative answers via `llama3.2`.
* **Data Visualization:** Projects high-dimensional vectors down to 2D space using PCA for visual cluster analysis.

### Data Flow
```text
Raw Text Input
   │
   ▼
Embedding Model (nomic-embed-text) ──> Translates text to 768D float vector
   │
   ▼
C++ Indexing Engine ──> Inserts vector into multilayer HNSW graph
   │
   ▼
Semantic Search ──> Retrieves K-Nearest Neighbors based on query vector
   │
   ▼
Generative LLM (llama3.2) ──> Synthesizes retrieved context into final response

```

## 🛠️ Build & Installation

### Prerequisites

* **C++17 Compiler** (e.g., GCC/MinGW via MSYS2 on Windows, or standard `g++` on Linux/macOS)
* **Ollama** running locally.

### Required Local Models

Before running the engine, ensure the required models are pulled:

```bash
ollama pull nomic-embed-text
ollama pull llama3.2

```

### Compilation

Clone the repository and compile the backend using the included single-header HTTP library:

```bash
# Windows (requires winsock2)
g++ -std=c++17 -O2 main.cpp -o vectordb_server -lws2_32

# Linux / macOS
g++ -std=c++17 -O2 main.cpp -o vectordb_server -lpthread

```

Run the executable to start the server on `http://localhost:8080`.

## 🧠 Algorithm Deep Dive

### HNSW (Hierarchical Navigable Small World)

The primary index used for the 768D document embeddings. Nodes are inserted into a progressively sparse multilayer graph. Search utilizes a greedy descent from the top layer to quickly locate the correct neighborhood, dropping to layer 0 for an exhaustive beam search. This bypasses the curse of dimensionality that plagues standard tree-based approaches.

### KD-Tree

Implemented for lower-dimensional baseline testing. Uses binary space partitioning along cycling dimensions. While exact and highly efficient for low-dimensional data (≤20D) through spatial pruning, it degrades near Brute Force speeds when applied to the 768D embedding space due to overlapping hypersphere boundaries.

## 📡 REST API Reference

The C++ backend serves a fully functional JSON API for programmatic access.

| Method | Endpoint | Payload / Params | Description |
| --- | --- | --- | --- |
| `POST` | `/doc/insert` | `{"title":"...","text":"..."}` | Chunks, embeds, and indexes a document. |
| `POST` | `/doc/ask` | `{"question":"...","k":3}` | Triggers the RAG pipeline. |
| `GET` | `/search` | `?v=[vector]&k=5&algo=hnsw` | Performs K-NN search. |
| `GET` | `/benchmark` | `?v=[vector]&k=5` | Runs a latency comparison across all 3 algorithms. |
| `GET` | `/hnsw-info` | — | Returns current HNSW graph layer sparsity statistics. |

## 🔮 Future Enhancements

* **Frontend Overhaul:** Replace the current vanilla HTML/JS interface with a dedicated React dashboard for more complex state management during document ingestion and benchmarking.
* **Persistent Storage:** Currently, the index is held entirely in memory. Future iterations will map the graph structure to disk for persistence across server restarts.
* **Expanded Model Support:** Abstract the Ollama client layer to support external API providers.

```

***

Since the backend is written in C++ and you have strong experience with the MERN stack, replacing the basic HTML file with a standalone React dashboard would be a massive, authentic upgrade. Would you like me to help outline the architecture for connecting a new React frontend to this C++ API?

```