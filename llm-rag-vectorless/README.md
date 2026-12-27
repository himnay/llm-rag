# <span style="color:hsl(216,80%,58%)">LLM Vectorless RAG</span>

Two vectorless retrieval approaches backed by Claude for generation — no embeddings, no vector databases, no GPU.

<img src="images/tables/README/llm-vectorless-rag.webp" width="700" alt="Table: LLM Vectorless RAG (BM25, PageIndex)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: LLM Vectorless RAG -->
| Retriever | Endpoint                       | How it works                                   |
|-----------|--------------------------------|------------------------------------------------|
| BM25      | `POST /api/rag/chat`           | In-process keyword ranking — always available  |
| PageIndex | `POST /api/rag/chat-pageindex` | Cloud tree-reasoning — enabled with an API key |

</details>

---

<a id="what-is-vectorless-rag"></a>
## <span style="color:hsl(354,80%,58%)"><a name="h-00-what-is-vectorless-rag"><img src="images/icons/heading/README/00-what-is-vectorless-rag.svg" height="36" align="middle" alt="What is Vectorless RAG?"></a></span>

- **Standard RAG** converts every document chunk into a high-dimensional vector using an embedding model
    - Those vectors are stored in a vector database (Pinecone, Weaviate, pgvector, etc.)
    - At query time, chunks are retrieved by cosine similarity to the embedded query
    - This captures semantic meaning effectively but introduces significant operational overhead
- **The cost of standard RAG** includes an embedding model (often GPU-backed), a running vector database, and extra
  latency and API cost on every ingestion and query request
- **Vectorless RAG** achieves the same goal — grounding LLM answers in your documents — without any of that
  infrastructure
    - No embedding model is required for indexing or retrieval
    - No vector database needs to be deployed or maintained
    - The two approaches implemented here (BM25 and PageIndex) cover both offline/local and cloud use cases

---

<a id="retriever-1--bm25-local-always-on"></a>
## <span style="color:hsl(131,80%,58%)"><a name="h-00-retriever-1-bm25-local-always-on"><img src="images/icons/heading/README/00-retriever-1-bm25-local-always-on.svg" height="36" align="middle" alt="Retriever 1 — BM25 (local, always-on)"></a></span>

- **BM25 (Best Match 25)** is a classic probabilistic information-retrieval ranking function developed from the BM (Best
  Match) family of models
- The index is built entirely in-memory at application startup — no external process or service is required
- Queries run in-process with sub-millisecond latency and no network calls

<img src="images/diagrams/readme-01-retriever-1-bm25-local-always-on.jpg" width="322" alt="Retriever 1 — BM25 (local, always-on)">

**Scoring formula:**

```
score(d, q) = Σ  IDF(t) × tf(t,d)×(k1+1) / (tf(t,d) + k1×(1 − b + b×|d|/avgdl))

IDF(t) = log( (N − df(t) + 0.5) / (df(t) + 0.5) + 1 )
```

- **TF** rewards chunks where the query word appears often, with diminishing returns
- **IDF** rewards rare, informative words over common ones
- **k1=1.2** — TF saturation; **b=0.75** — length normalisation

---

<a id="retriever-2--pageindex-cloud-reasoning-based"></a>
## <span style="color:hsl(269,80%,58%)"><a name="h-00-retriever-2-pageindex-cloud-reasoning-based"><img src="images/icons/heading/README/00-retriever-2-pageindex-cloud-reasoning-based.svg" height="36" align="middle" alt="Retriever 2 — PageIndex (cloud, reasoning-based)"></a></span>

- [PageIndex](https://pageindex.ai) by VectifyAI is a vectorless RAG cloud service with no embedding step on either the
  indexing or query side
- Instead of splitting documents into fixed chunks and comparing embedding vectors, PageIndex builds a **hierarchical
  tree index** — conceptually similar to an intelligent, auto-generated table of contents
- At query time, LLM reasoning is used to navigate the tree (evaluating section titles and summaries) rather than
  running a vector similarity search
- The tree search is entirely driven by language understanding, enabling accurate retrieval on long or complex documents

<img src="images/diagrams/readme-02-retriever-2-pageindex-cloud-reasoning-based.jpg" width="1000" alt="Retriever 2 — PageIndex (cloud, reasoning-based)">

---

<a id="project-architecture"></a>
## <span style="color:hsl(46,80%,50%)"><a name="h-00-project-architecture"><img src="images/icons/heading/README/00-project-architecture.svg" height="36" align="middle" alt="Project Architecture"></a></span>

```
src/main/
├── resources/
│   ├── application.yaml
│   └── documents/               ← .txt files — the knowledge base
│       ├── vectorless-rag.txt
│       ├── spring-ai-guide.txt
│       └── java-21-features.txt
└── java/com/rag/vectorless/
    ├── config/
    │   └── AppConfig.java              ← ChatClient bean with system prompt
    ├── controller/
    │   └── RagController.java          ← REST endpoints
    ├── dto/
    │   ├── Chunk.java                  ← record: id, text, source, chunkIndex
    │   ├── ChatRequest.java            ← record: question
    │   └── ChatResponse.java           ← record: answer, sources
    └── rag/
        ├── DocumentLoader.java         ← loads .txt files, splits into chunks
        ├── BM25Retriever.java          ← builds BM25 index at startup
        ├── PageIndexClient.java        ← HTTP client for api.pageindex.ai (optional)
        └── PageIndexDocumentManager.java ← uploads docs to PageIndex at startup (optional)
```

### <span style="color:hsl(184,80%,58%)">Startup sequence (BM25 always runs; PageIndex is conditional)</span>

1. `DocumentLoader` reads all `*.txt` files, splits into 500-char overlapping chunks.
2. `BM25Retriever` builds the in-memory TF/IDF index from those chunks.
3. *(If `RAG_PAGEINDEX_ENABLED=true`)* `PageIndexDocumentManager` converts each `.txt` to a PDF (via PDFBox), uploads to
   `api.pageindex.ai/doc/`, and waits for PageIndex to finish building the tree index.

### <span style="color:hsl(321,80%,58%)">Request flow — BM25 (`POST /api/rag/chat`)</span>

1. Tokenise the query (lowercase, strip punctuation, remove stop words).
2. Score every chunk with BM25; pick top-k (default 5).
3. Concatenate chunk text into a context block.
4. Call Claude with the augmented prompt.

### <span style="color:hsl(99,80%,58%)">Request flow — PageIndex (`POST /api/rag/chat-pageindex`)</span>

1. For each indexed document, call `POST /retrieval/` with the doc_id + query.
2. Poll `GET /retrieval/{id}/` until status = `completed`.
3. Extract `retrieved_nodes[*].relevant_contents[*].relevant_content`.
4. Merge content from all documents and call Claude with the augmented prompt.

---

<a id="api-endpoints"></a>
## <span style="color:hsl(236,80%,58%)"><a name="h-00-api-endpoints"><img src="images/icons/heading/README/00-api-endpoints.svg" height="36" align="middle" alt="API Endpoints"></a></span>

### <span style="color:hsl(14,80%,58%)">`POST /api/rag/chat`</span>

BM25 retrieval + Claude. No external dependencies.

```json
// request
{ "question": "How does BM25 handle document length?" }

// response
{ "answer": "BM25 normalises by dividing by average document length ...", "sources": ["vectorless-rag.txt"] }
```

### <span style="color:hsl(151,80%,58%)">`POST /api/rag/chat-pageindex`</span>

PageIndex tree-reasoning retrieval + Claude. Requires PageIndex to be enabled.

```json
// request
{ "question": "What are Java 21 virtual threads?" }

// response
{ "answer": "Virtual threads are lightweight threads managed by the JVM ...", "sources": ["java-21-features.txt"] }
```

### <span style="color:hsl(289,80%,58%)">`GET /api/rag/documents`</span>

```json
{ "documents": ["java-21-features.txt", "spring-ai-guide.txt", "vectorless-rag.txt"], "totalChunks": 42 }
```

### <span style="color:hsl(66,80%,50%)">`GET /api/rag/health`</span>

```json
{ "status": "ok", "chunks": 42, "pageindex": "enabled", "pageindexDocs": 3 }
```

---

<a id="configuration"></a>
## <span style="color:hsl(204,80%,58%)"><a name="h-00-configuration"><img src="images/icons/heading/README/00-configuration.svg" height="36" align="middle" alt="Configuration"></a></span>

```yaml
# application.yaml
spring:
  ai:
    anthropic:
      api-key: ${ANTHROPIC_API_KEY}
      chat:
        options:
          model: claude-opus-4-8
          max-tokens: 1024

rag:
  chunk-size: 500      # characters per BM25 chunk
  chunk-overlap: 100   # overlap between adjacent chunks
  top-k: 5             # chunks returned by BM25 per query
  pageindex:
    enabled: ${RAG_PAGEINDEX_ENABLED:false}
    api-key: ${PAGEINDEX_API_KEY:}
```

---

<a id="running-locally"></a>
## <span style="color:hsl(341,80%,58%)"><a name="h-00-running-locally"><img src="images/icons/heading/README/00-running-locally.svg" height="36" align="middle" alt="Running Locally"></a></span>

**Prerequisites:** Java 27, Maven 3.9+, Anthropic API key.

### <span style="color:hsl(119,80%,58%)">BM25 only</span>

```bash
export ANTHROPIC_API_KEY=sk-ant-...
./mvnw -pl llm-rag-vectorless spring-boot:run   # from the llm-rag root
```

### <span style="color:hsl(256,80%,58%)">BM25 + PageIndex</span>

```bash
export ANTHROPIC_API_KEY=sk-ant-...
export PAGEINDEX_API_KEY=<your-pageindex-api-key>   # from app.pageindex.ai
export RAG_PAGEINDEX_ENABLED=true
./mvnw -pl llm-rag-vectorless spring-boot:run   # from the llm-rag root
```

- On startup, all `.txt` files are converted to PDFs (via PDFBox) and uploaded to PageIndex
- PageIndex builds its tree index asynchronously in the cloud; the app waits for all documents to reach `ready` status
  before accepting requests
- Expect approximately 30–60 seconds per document for the initial tree-building phase on the cloud service
- **Adding documents:** drop any `.txt` file into `src/main/resources/documents/`
    - BM25 index rebuilds automatically on the next startup from all files present in that directory
    - PageIndex re-uploads and re-indexes the new file on next startup (existing documents are not re-processed if their
      doc_id is already recorded)

**Example — compare both retrievers on the same question:**

```bash
curl -s -X POST http://localhost:8080/api/rag/chat \
  -H 'Content-Type: application/json' \
  -d '{"question": "What is BM25?"}' | jq .

curl -s -X POST http://localhost:8080/api/rag/chat-pageindex \
  -H 'Content-Type: application/json' \
  -d '{"question": "What is BM25?"}' | jq .
```

---

<a id="bm25-vs-pageindex"></a>
## <span style="color:hsl(34,80%,58%)"><a name="h-00-bm25-vs-pageindex"><img src="images/icons/heading/README/00-bm25-vs-pageindex.svg" height="36" align="middle" alt="BM25 vs PageIndex"></a></span>

<img src="images/tables/README/bm25-vs-pageindex.webp" width="700" alt="Table: BM25 vs PageIndex (Infrastructure, Startup, Query latency, Retrieval method, Semantic understanding, Best for, Accuracy benchmark, Cost)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: BM25 vs PageIndex -->
|                            | BM25                            | PageIndex                             |
|----------------------------|---------------------------------|---------------------------------------|
| **Infrastructure**         | None — pure in-memory           | PageIndex cloud API                   |
| **Startup**                | Milliseconds                    | ~30–60 s per document (tree building) |
| **Query latency**          | ~1 ms in-process                | ~5–30 s (async retrieval API)         |
| **Retrieval method**       | Keyword term frequency          | LLM reasoning over tree index         |
| **Semantic understanding** | No — exact keyword overlap      | Yes — LLM understands meaning         |
| **Best for**               | Keyword-heavy technical queries | Complex questions, long documents     |
| **Accuracy benchmark**     | —                               | 98.7% on FinanceBench                 |
| **Cost**                   | Free                            | PageIndex API credits                 |

</details>

Sources:

- [PageIndex documentation](https://docs.pageindex.ai/)
- [PageIndex GitHub (VectifyAI/PageIndex)](https://github.com/VectifyAI/PageIndex)
- [Vectorless RAG cookbook](https://docs.pageindex.ai/cookbook/vectorless-rag-pageindex)

<a id="-design-patterns"></a>
## <span style="color:hsl(171,80%,58%)">🧩 <a name="h-00-design-patterns"><img src="images/icons/heading/README/00-design-patterns.svg" height="36" align="middle" alt="Design patterns"></a></span>

- The two retrieval paths (local **BM25** and remote **PageIndex**) are exposed as separate endpoints with intentionally
  different response shapes
- A common Strategy interface is deliberately **not** introduced for these two retrievers:
    - The variation point does not exist at runtime — PageIndex is toggled by `@ConditionalOnProperty`, not selected per
      request
    - Forcing both paths behind a shared interface would be speculative abstraction with no current caller
    - The simpler design keeps each path independently testable and deployable
- See the [Design patterns section](../llm-rag-pipeline/README.md#design-patterns) in `llm-rag-pipeline` for the
  full GoF pattern inventory used across the llm-rag modules

<a id="-build--test"></a>
## <span style="color:hsl(309,80%,58%)">🏗️ <a name="h-00-build-test"><img src="images/icons/heading/README/00-build-test.svg" height="36" align="middle" alt="Build &amp; test"></a></span>

```bash
mvn test
```

- Tests run **offline** with no live API keys required — the `test` Spring profile supplies a dummy Anthropic key and
  disables PageIndex
- `BM25RetrieverTest` covers the core ranking behaviour:
    - Chunks containing query keywords are ranked above non-matching chunks
    - Stop-word-only queries and no-match queries both return an empty result set
- `LlmVectorlessRagApplicationTests` verifies that the full Spring application context assembles cleanly with the test
  profile active
