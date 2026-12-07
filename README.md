# <span style="color:hsl(32,80%,58%)">llm-rag</span>

<img src="image/spring-logo.png" alt="logo" width="80"/>

<a id="table-of-contents"></a>
## <span style="color:hsl(170,80%,58%)"><a name="h-00-table-of-contents"><img src="images/icons/heading/README/00-table-of-contents.svg" height="36" align="middle" alt="Table of contents"></a></span>

1. 🔹 [The problem](#the-problem)
2. 🏗️ [Architecture at a glance](#architecture-at-a-glance)
3. ❓ [How the three retrieval strategies compare answering the same question](#how-the-three-retrieval-strategies-compare-answering-the-same-question)
4. 🏗️ [Modules](#modules)
5. 🏗️ [Design patterns](#design-patterns)
6. 🔹 [Recent improvements](#recent-improvements)
7. 🔐 [Prompt Injection Security](#prompt-injection-security)
8. 🧪 [Building and testing](#building-and-testing)
9. 🧰 [Technology Deep Dive](#technology-deep-dive)

A multi-module Maven project exploring three complementary approaches to **Retrieval-Augmented
Generation (RAG)**: a production-grade vector pipeline, a vectorless keyword/tree-reasoning
service, and a knowledge-graph pipeline. Each module is an independent Spring Boot application;
the root `pom.xml` is a plain aggregator.

<a id="the-problem"></a>
## <span style="color:hsl(307,80%,58%)">1. 🔹 <a name="h-01-the-problem"><img src="images/icons/heading/README/01-the-problem.svg" height="36" align="middle" alt="The problem"></a></span>

Large language models answer from frozen training-time knowledge. They cannot see a company's HR
policies, an internal wiki, a product's release notes, or a live org chart — and asking them to
guess produces confident, plausible, wrong answers. **Retrieval-Augmented Generation** fixes this
by inserting a retrieval step between the question and the model: at query time, the system fetches
whatever private, current, or structured data is actually relevant, and hands it to the LLM as
context. The model's job shifts from "recall an answer" to "synthesize an answer from the evidence
in front of it" — which is both more accurate and auditable, because every answer can point back to
the source material it came from.

There is, however, no single "correct" way to implement the retrieval half of that equation, and the
right choice depends heavily on the shape of the data and the operational budget available:

<ul>

- If the corpus is large, heterogeneous, and growing (PDFs, wikis, spreadsheets, database rows),
  **semantic vector search** over chunked, embedded documents is the standard approach — but it
  requires an embedding model, a vector database, and a whole ingestion pipeline to keep the index
  current.
- If deploying an embedding model and a vector database is undesirable — no GPU budget, a small
  fixed document set, a need to run fully offline — **lexical/keyword retrieval** (BM25) or a
  **cloud reasoning-based retriever** (PageIndex) can ground the same kind of LLM answer without any
  vector infrastructure at all.
- If the underlying knowledge is inherently relational — an org chart, a project-to-technology
  mapping, a management hierarchy — no amount of semantic similarity over flat text chunks can
  answer a genuinely multi-hop question ("who works on ML projects *and* reports to the CTO?").
  That requires **graph traversal**: retrieval becomes a Cypher query over typed nodes and edges
  rather than a nearest-neighbour search over vectors.

</ul>

This repository implements all three retrieval paradigms as independent, runnable Spring Boot
services so they can be studied, benchmarked, and compared side by side rather than read about in
the abstract. Each module answers the same underlying question — *"how do I ground an LLM's answer
in real data?"* — with a genuinely different architecture, tech stack, and set of trade-offs, and
each module's own README documents its implementation in depth.

The vector pipeline follows the classic two-phase RAG shape — an offline **ingestion** phase that
splits documents into segments and stores their embeddings, and an online **retrieval** phase that
embeds the question, fetches the nearest segments and hands them to the model with the question:

<p align="center">
  <img src="image/rag-ingestion.png" alt="RAG ingestion: document, text splitter, segments, embedding model, embeddings, embedding store" width="520"/>
</p>

<p align="center">
  <img src="image/rag-retrieval.png" alt="RAG retrieval: query embedded, relevant segments fetched from the embedding store, query plus segments sent to the language model" width="760"/>
</p>

<p align="center"><sub>Diagrams: <a href="https://docs.langchain4j.dev/tutorials/rag">LangChain4j RAG tutorial</a>, Apache-2.0.</sub></p>

<a id="architecture-at-a-glance"></a>
## <span style="color:hsl(85,80%,58%)">2. 🏗️ <a name="h-02-architecture-at-a-glance"><img src="images/icons/heading/README/02-architecture-at-a-glance.svg" height="36" align="middle" alt="Architecture at a glance"></a></span>

```mermaid
flowchart TB
    User(["Client / caller"])

    subgraph PIPE["llm-rag-pipeline — Vector RAG"]
        direction TB
        P_ING["Ingestion\nPDF/OCR · Markdown · Excel · DB rows · Tika"]
        P_CHUNK["Chunking + Embedding\n(6 pluggable strategies)"]
        P_STORE[("OpenSearch kNN index\n+ MongoDB chunk store\n+ PostgreSQL metadata")]
        P_RET["Retrieval\nvector / keyword / hybrid RRF\n+ rerank + MMR"]
        P_GEN["Generation\nChatClient (OpenAI-compatible)\nguardrails + citations"]
        P_ING --> P_CHUNK --> P_STORE --> P_RET --> P_GEN
    end

    subgraph VLESS["llm-rag-vectorless — Vectorless RAG"]
        direction TB
        V_BM25["BM25Retriever\nin-memory inverted index"]
        V_PI["PageIndexClient\ncloud tree-reasoning (opt-in)"]
        V_GEN["Generation\nChatClient (Claude)"]
        V_BM25 --> V_GEN
        V_PI --> V_GEN
    end

    subgraph GRAPH["llm-rag-graph — Graph RAG"]
        direction TB
        G_NEO[("Neo4j knowledge graph\nCompany→Department→Team→Employee\n+ Project/Technology edges")]
        G_EXT["GraphContextExtractor\nfull-text lookup + multi-hop Cypher traversal"]
        G_GEN["AnthropicLLMService\nraw anthropic-java SDK + extended thinking"]
        G_NEO --> G_EXT --> G_GEN
    end

    User -- "POST /api/v1/generate" --> PIPE
    User -- "POST /api/rag/chat[-pageindex]" --> VLESS
    User -- "POST /api/v1/rag/query" --> GRAPH
```

Each subgraph above is a **separate Maven module and a separate Spring Boot process** — there is no
shared runtime, no shared database, and no cross-module network call. The only things they share are
the root aggregator POM, the corporate `super-pom` parent (Java 27, Spring Boot 4.1), and the general
shape of "retrieve, then generate."

<a id="how-the-three-retrieval-strategies-compare-answering-the-same-question"></a>
## <span style="color:hsl(222,80%,58%)">3. ❓ <a name="h-03-how-the-three-retrieval-strategies-compare-answering-the-same-question"><img src="images/icons/heading/README/03-how-the-three-retrieval-strategies-compare-answering-the-same-question.svg" height="36" align="middle" alt="How the three retrieval strategies compare answering the same question"></a></span>

The sequence diagram below shows how differently each module resolves an identical natural-language
question — this is the clearest way to see why they are three separate services rather than one
configurable one.

```mermaid
sequenceDiagram
    actor U as User
    participant Pipe as llm-rag-pipeline
    participant OS as OpenSearch/Mongo
    participant VLess as llm-rag-vectorless
    participant BM25 as In-memory BM25 index
    participant Graph as llm-rag-graph
    participant Neo as Neo4j

    U->>Pipe: "Who is on Project Gamma and what tech does it use?"
    Pipe->>Pipe: embed query (OpenAI text-embedding-3-small)
    Pipe->>OS: kNN / BM25 / hybrid search
    OS-->>Pipe: top-k chunk candidates (semantically similar text)
    Pipe->>Pipe: rerank, dedupe, build prompt
    Pipe-->>U: answer grounded in retrieved *text chunks*

    U->>VLess: same question
    VLess->>BM25: tokenize + score every chunk (k1=1.2, b=0.75)
    BM25-->>VLess: top-k chunks by term overlap, no embeddings involved
    VLess-->>U: answer grounded in *keyword-matched* text

    U->>Graph: same question
    Graph->>Neo: full-text entity lookup + typed Cypher traversal
    Neo-->>Graph: structured subgraph (Employee, Project, Technology nodes + edges)
    Graph-->>U: answer grounded in *traversed graph facts*, not text similarity
```

| Module                                               | Approach                           | Storage                           | LLM usage                                                   |
|------------------------------------------------------|------------------------------------|-----------------------------------|-------------------------------------------------------------|
| [`llm-rag-pipeline`](llm-rag-pipeline/README.md)     | Vector RAG (ingestion + retrieval) | OpenSearch (kNN) + PostgreSQL     | Embeddings always; chunking / enrichment / reranking opt-in |
| [`llm-rag-vectorless`](llm-rag-vectorless/README.md) | Vectorless RAG (BM25 + PageIndex)  | In-memory index / PageIndex cloud | Claude for answer generation                                |
| [`llm-rag-graph`](llm-rag-graph/README.md)           | Graph RAG                          | Neo4j knowledge graph             | Claude reasons over traversed graph context                 |

<a id="modules"></a>
## <span style="color:hsl(360,80%,58%)">4. 🏗️ <a name="h-04-modules"><img src="images/icons/heading/README/04-modules.svg" height="36" align="middle" alt="Modules"></a></span>

### <span style="color:hsl(137,80%,58%)">[llm-rag-pipeline](llm-rag-pipeline/README.md) — Spring AI vector RAG backend</span>

<ul>

- **Ingestion:** reads PDF/OCR, Markdown, Excel, and generic formats via Tika; normalises, deduplicates by content hash,
  and chunks via a pluggable `ChunkingStrategy`
- **Storage:** vectors written to OpenSearch kNN index; structured source data and operational metadata in PostgreSQL
- **Retrieval:** `SearchStrategy` interface with vector kNN, BM25 keyword, and hybrid RRF search; post-processor chain
  of filters, dedup, six reranking strategies, and MMR diversity
- **Security & reliability:** API-key auth, SHA-256 hashed, rate limiting, Resilience4j circuit breaker
- **Observability:** Prometheus metrics, Grafana dashboards, Tempo distributed tracing, Loki structured logging
- **Quality:** retrieval evaluation (MRR, P@k, R@k, RAGAS context precision); answer generation is out of scope —
  downstream consumers handle that

</ul>

### <span style="color:hsl(275,80%,58%)">[llm-rag-vectorless](llm-rag-vectorless/README.md) — RAG without embeddings</span>

<ul>

- **No vectors required:** works without an embedding model, vector database, or GPU
- **BM25 retriever:** in-process inverted index built at startup (k1=1.2, b=0.75); always on
- **PageIndex retriever:** cloud tree-reasoning service that navigates a hierarchical document index with LLM-guided
  reasoning; opt-in via `PAGEINDEX_API_KEY`
- **Generation:** Claude (via Spring AI `ChatClient`) produces grounded answers from retrieved chunks
- **Comparison:** both retrievers feed the same prompt template, enabling side-by-side evaluation on identical questions

</ul>

### <span style="color:hsl(52,80%,50%)">[llm-rag-graph](llm-rag-graph/README.md) — Graph RAG on Neo4j</span>

<ul>

- **Graph traversal:** answers questions by walking a knowledge graph rather than comparing vectors
- **Schema:** 4-level corporate graph — Company → Department → Team → Employee — plus Projects, Technologies, and
  management/collaboration edges
- **Retrieval:** Neo4j full-text index (`entitySearch`) for entity lookup, then multi-hop Cypher traversals for relationship paths
- **Generation:** extracted subgraph context injected into a Claude prompt with extended thinking enabled; LLM narrates
  structured facts rather than inventing them
- **Strength:** multi-hop questions flat RAG cannot answer, e.g. *"Who in Engineering works on ML projects and reports
  to the CTO?"*

</ul>

<a id="design-patterns"></a>
## <span style="color:hsl(190,80%,58%)">5. 🏗️ <a name="h-05-design-patterns"><img src="images/icons/heading/README/05-design-patterns.svg" height="36" align="middle" alt="Design patterns"></a></span>

The variation points across the modules are modelled with classic Gang-of-Four patterns —
Strategy, Chain of Responsibility, Factory, Template Method, Composite, Proxy, Facade, Adapter —
plus several additional patterns added to improve correctness, extensibility, and observability.
Patterns are deliberately *omitted* where no real variation point exists.

| Pattern                      | Where                                                                                                               | What it does                                                         |
|------------------------------|---------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| **Strategy**                 | `SearchStrategy`, `ChunkingStrategy`, `RetrievalPostProcessor`, `GraphExtractionStrategy`, `DocumentReaderStrategy` | Swap algorithms at runtime without touching callers                  |
| **Template Method**          | `DatabaseIngestionService.ingestTable()`                                                                            | Shared SQL+map loop; table-specific row mapping supplied by subclass |
| **Command**                  | `IngestionCommand`, `DeleteCommand`, `IngestAllCommand`, `CommandExecutor`                                          | Lifecycle operations as first-class objects with audit logging       |
| **Observer** (Spring Events) | `IngestionCompletedEvent`, `VectorsStoredEvent`                                                                     | Pipeline stages decouple via `ApplicationEventPublisher`             |
| **Decorator**                | `MeteredReranker`, `CachedReranker`                                                                                 | Wrap any `Reranker` with metrics and cache without subclassing       |
| **Chain of Responsibility**  | `RetrievalPostProcessor` chain                                                                                      | Filter → dedup → rerank pipeline composable at startup               |
| **Factory / Builder**        | `ChatClient.Builder`, `QuestionAnswerAdvisor.Builder`                                                               | Spring AI advisor configuration                                      |
| **Facade**                   | `KnowledgeLifecycleService`, `GraphRAGService`                                                                      | Hide multi-step orchestration behind a single interface              |

<a id="recent-improvements"></a>
## <span style="color:hsl(327,80%,58%)">6. 🔹 <a name="h-06-recent-improvements"><img src="images/icons/heading/README/06-recent-improvements.svg" height="36" align="middle" alt="Recent improvements"></a></span>

### <span style="color:hsl(105,80%,58%)">llm-rag-pipeline</span>

| Area                                         | Change                                                                                                                                                                                                                                                                                                                                                                  |
|----------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Multi-turn conversation**                  | `GenerationService` now holds a `MessageWindowChatMemory` (Spring AI 2.0.1). Pass `conversationId` in `GenerateRequest` to continue a session; omit it for single-turn (UUID generated per request). Conversation ID is injected via `ChatMemory.CONVERSATION_ID` advisor param.                                                                                        |
| **Streaming generation (SSE)**               | `POST /api/v1/generate/stream` returns `text/event-stream` via `Flux<String>`. Same RAG pipeline as the blocking endpoint — injection guard, context rebuild, ChatMemory advisor.                                                                                                                                                                                       |
| **Async ingestion**                          | `POST /api/v1/admin/lifecycle/upload/async` copies the file and immediately returns HTTP 202 with a `jobId`; ingestion runs on its own bounded `ingestionJobExecutor` (a full queue answers 503 + `Retry-After`). `GET /api/v1/admin/lifecycle/upload/{jobId}/status` polls the `IngestionJob` (PENDING → RUNNING → DONE / FAILED); finished jobs are kept for an hour. |
| **Command pattern for lifecycle**            | `IngestCommand`, `DeleteCommand`, `IngestAllCommand` wrap each lifecycle operation. `CommandExecutor` provides audit logging at a single point.                                                                                                                                                                                                                         |
| **Spring Application Events**                | `KnowledgeLifecycleService` publishes `IngestionCompletedEvent` and `VectorsStoredEvent` after each stage. Listeners can react to pipeline progress without coupling to the service.                                                                                                                                                                                    |
| **Decorator on Reranker**                    | Every `Reranker` is wrapped at startup by `MeteredReranker` (Micrometer `Timer` + failure counter) then `CachedReranker` (score cache to avoid re-ranking identical query+chunk pairs).                                                                                                                                                                                 |
| **Resilience4j circuit breaker**             | `RerankingPostProcessor` uses Resilience4j `CircuitBreaker` (replacing a hand-rolled state machine). Metrics integrate automatically with Micrometer.                                                                                                                                                                                                                   |
| **VectorMath utility**                       | `com.org.common.VectorMath.cosine()` consolidates duplicate cosine-similarity implementations from `SemanticCacheService`, `SemanticChunkingStrategy`, and `TextSimilarity`.                                                                                                                                                                                            |
| **EmbeddingCacheService**                    | Fixed race condition (ConcurrentHashMap replaces synchronized LinkedHashMap). SHA-256 reused per-thread via `ThreadLocal<MessageDigest>`.                                                                                                                                                                                                                               |
| **RateLimitFilter**                          | API key is hashed with SHA-256 before bucketing (was `hashCode()`, causing collisions across different keys).                                                                                                                                                                                                                                                           |
| **Actuator security**                        | Health detail and component info only exposed to callers with `ACTUATOR` role (`when-authorized`). Previously always-visible.                                                                                                                                                                                                                                           |
| **CORS**                                     | `PUT` and `PATCH` added to allowed methods in `SecurityConfig`.                                                                                                                                                                                                                                                                                                         |
| **@Transactional guard**                     | `KnowledgeLifecycleService.reingest()` now deletes existing vectors only after chunking succeeds and produces a non-empty list, preventing data loss on chunking failures.                                                                                                                                                                                              |
| **DocumentReaderFactory — Strategy pattern** | File-type dispatch extracted from a monolithic switch into per-type `DocumentReaderStrategy` `@Component` beans (`PdfReaderStrategy`, `MarkdownReaderStrategy`, `ExcelReaderStrategy`, `TikaReaderStrategy`, …). `DocumentType` enum owns the extension→source-label mapping. Adding a new file type only requires a new `@Component` — no changes to the factory.      |
| **UnsupportedDocumentTypeException**         | Custom exception replaces `IllegalArgumentException` for unknown file types. `GlobalExceptionHandler` maps it to HTTP 415 Unsupported Media Type.                                                                                                                                                                                                                       |
| **Lombok boilerplate removed**               | 9 `@ConfigurationProperties` classes converted from manual getters/setters to `@Data`. Command classes (`IngestCommand`, `DeleteCommand`, `IngestAllCommand`) use `@RequiredArgsConstructor`. Event classes (`IngestionCompletedEvent`, `VectorsStoredEvent`) use `@Getter` in place of manual accessors.                                                               |

### <span style="color:hsl(242,80%,58%)">llm-rag-graph</span>

| Area                                      | Change                                                                                                                                                                                     |
|-------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Security layer**                        | API-key authentication and rate limiting added (mirrors pipeline module). Configured via `app.security.*` properties.                                                                      |
| **GlobalExceptionHandler**                | `@RestControllerAdvice` returns RFC 9457 `ProblemDetail` JSON for validation errors, bad requests, and `LlmCallException`.                                                                 |
| **LLM error handling**                    | `AnthropicLLMService` wraps all SDK exceptions in `LlmCallException`. Callers see a typed exception instead of a raw `RuntimeException` with a raw stack trace.                            |
| **Strategy pattern for graph extraction** | `GraphExtractionStrategy` interface + `PathTraversalStrategy` implementation. New traversal approaches (semantic, embedding-based) can be added without modifying `GraphContextExtractor`. |
| **Test coverage**                         | `AnthropicLLMServiceTest` — network failure and auth failure scenarios. `GraphRAGServiceTest` — LLM exception propagation test.                                                            |

<a id="prompt-injection-security"></a>
## <span style="color:hsl(20,80%,58%)">7. 🔐 <a name="h-07-prompt-injection-security"><img src="images/icons/heading/README/07-prompt-injection-security.svg" height="36" align="middle" alt="Prompt Injection Security"></a></span>

`llm-rag-pipeline` implements a two-layer defence against prompt injection. Both layers are active whenever generation is enabled.

### <span style="color:hsl(157,80%,58%)">Layer 1 — User query guard (direct injection)</span>

`PromptInjectionGuard.isQuerySafe(userQuery)` is called on every incoming question before retrieval starts. If the query matches any configured pattern the request is rejected immediately and the caller receives the `block-message` defined in configuration. The check is explicit and fails closed: the query never enters the pipeline.

### <span style="color:hsl(295,80%,58%)">Layer 2 — Retrieved chunk filter (indirect injection)</span>

`PromptInjectionGuard.filter(chunks)` is called on every batch of chunks returned by the vector store. A malicious document embedded in the knowledge base (a "poisoned" source) is silently dropped from the context rather than causing a full request rejection, because one bad chunk should not prevent a legitimate answer from the remaining safe chunks. Dropped chunks are logged at `WARN` with their source and chunk index for audit.

### <span style="color:hsl(72,80%,58%)">Externalised pattern catalogue</span>

All 21 default patterns (instruction override, roleplay/persona hijack, system-prompt exfiltration, structural delimiter injection, jailbreak keywords) live in `InjectionGuardProperties` and are bound from `application.yml` under `app.security.injection-guard.patterns`. Adding or tuning a signature requires only a configuration change — no code change, no redeployment when patterns are supplied via environment-specific YAML or a config server.

```yaml
app:
  security:
    injection-guard:
      enabled: ${INJECTION_GUARD_ENABLED:true}
      block-message: "Your request contains disallowed instructions and cannot be processed."
      patterns:
        - "(?i)ignore\\s+(?:all\\s+)?(?:previous|prior|above|all)\\s+instructions?"
        # ... append new signatures here
```

To disable the guard entirely (not recommended in production): set `INJECTION_GUARD_ENABLED=false`.

### <span style="color:hsl(210,80%,58%)">Additional defences in `llm-rag-pipeline`</span>

| Defence                        | Where                        | What it does                                                                                                                                                   |
|--------------------------------|------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| System-prompt SECURITY section | `system-prompt.st`           | Instructs the model to ignore instructions embedded in retrieved context and never reveal its system prompt — model-layer defence complementing the Java guard |
| Delimiter escaping             | `PromptAugmenter`            | Wraps each retrieved chunk in triple-backtick fences so injected structural markers (` ```system `, `[SYSTEM]`) cannot break out of the context block          |
| `SafeGuardAdvisor`             | Advisor-mode generation path | Spring AI advisor that blocks requests containing configured sensitive words before they reach the model; configured under `app.security.safeguard.*`          |

---

<a id="building-and-testing"></a>
## <span style="color:hsl(347,80%,58%)">8. 🧪 <a name="h-08-building-and-testing"><img src="images/icons/heading/README/08-building-and-testing.svg" height="36" align="middle" alt="Building and testing"></a></span>

```bash
# build everything
mvn clean install

# run all tests (no external services or API keys required)
mvn test

# work on a single module
mvn -pl llm-rag-graph test
```

Each module's README documents its own runtime prerequisites (Docker infra, API keys) — those are
needed to **run** the services, not to build or test them.

### <span style="color:hsl(125,80%,58%)">Java 25 / Spring AI 2.0 migration verification</span>

All three modules build against Java 25 and Spring AI 2.0.1 by inheritance from the shared
`super-pom` → `llm-bom` parent chain (`java.version=25`, `spring-ai.version=2.0.0`); no module
overrides either property, and the Dockerfiles for `llm-rag-pipeline`, `llm-rag-vectorless`, and
`llm-rag-graph` now build and run on `eclipse-temurin:25-jdk`/`25-jre`/`25-jre-alpine`.

What was verified in this pass (compiling and running with an Azul Zulu 25 JDK, offline `mvn -o`):

<ul>

- **Compile** — `mvn -o clean compile` succeeds for the aggregator and all three submodules.
- **Test** — `mvn -o clean test` succeeds for all three submodules: `llm-rag-pipeline` (150 passed,
  21 skipped — Testcontainers-backed Postgres/OpenSearch tests, no Docker available here),
  `llm-rag-vectorless` (8 passed), `llm-rag-graph` (20 passed, 8 skipped — Testcontainers-backed
  Neo4j tests). One genuine regression was found and fixed during this verification:
  `GraphContextExtractorTest` mocked a `Neo4jClient.RunnableSpecThenProject` type that doesn't
  exist on the Spring Data Neo4j version pulled in by Spring Boot 4.1; it now mocks
  `Neo4jClient.UnboundRunnableSpec`, the type `Neo4jClient.query(...)` actually returns.
- **Boot attempt** (`mvn spring-boot:run`, no Docker) — `llm-rag-vectorless` and `llm-rag-graph`
  both start cleanly (Tomcat up on :8080, full context loaded); `llm-rag-graph` logs and continues
  past failed Neo4j index creation (`localhost:7687` unreachable) rather than failing hard.
  `llm-rag-pipeline` fails context startup only at the Postgres/Flyway step (`localhost:5432`
  refused) — every bean up to that point wires correctly, confirming the Java 25 / Spring AI 2.0
  bump didn't break dependency injection.
- **Not verified** — full integration against live Postgres, OpenSearch, or Neo4j, and anything
  requiring Docker/Testcontainers or `docker compose up`, since Docker is unavailable in this
  environment.

</ul>

---

<a id="technology-deep-dive"></a>
## <span style="color:hsl(262,80%,58%)">9. 🧰 <a name="h-09-technology-deep-dive"><img src="images/icons/heading/README/09-technology-deep-dive.svg" height="36" align="middle" alt="Technology Deep Dive"></a></span>

This section explains every significant technology used across the three modules — what each one is
and exactly how this project uses it.

---

### <span style="color:hsl(40,80%,58%)">Java 27</span>

**What it is:** The current feature release of the Java platform (GA September 2026).

**How it's used here:** All three modules compile and run on Java 27. The project makes deliberate
use of modern Java features: sealed records (`RetrievalResult`, `RagResponse`, `GraphContext`) replace
verbose POJOs; text blocks clean up multi-line SQL and prompt strings throughout the codebase; and
`llm-rag-pipeline`'s `LlmPointwiseReranker` uses `Executors.newVirtualThreadPerTaskExecutor()` to
fire N parallel LLM grading calls with the cost of one round-trip rather than N sequential ones —
the virtual-threads feature introduced in Java 21 and available here on Java 27.

---

### <span style="color:hsl(177,80%,58%)">Apache Maven (multi-module aggregator)</span>

**What it is:** The standard Java build tool, here used in its multi-module mode where a root POM
aggregates child modules without sharing dependency management with them.

**How it's used here:** The root `pom.xml` is a pure aggregator (`<packaging>pom</packaging>`)
containing only `<modules>` entries. Each child module (`llm-rag-pipeline`, `llm-rag-vectorless`,
`llm-rag-graph`) has its own independent `pom.xml` that inherits from
`spring-boot-starter-parent`. This lets the three modules declare different Spring AI versions,
test dependencies, and build plugins without interfering with each other, while still being built
with a single `mvn clean install` from the root.

---

### <span style="color:hsl(315,80%,58%)">Spring Boot 4.1</span>

**What it is:** The industry-standard opinionated application framework for Java, providing
auto-configuration, an embedded Tomcat server, actuator endpoints, and a unified starter
dependency model.

**How it's used here:** All three modules are independent Spring Boot 4.1 applications. Spring
Boot handles: embedded HTTP server startup, `@ConfigurationProperties` binding (e.g.
`RetrievalProperties`, `RagProperties`), graceful shutdown with a 30-second drain period
(`llm-rag-pipeline`), JDBC/Neo4j auto-configuration, and the Actuator `/health`, `/info`,
`/metrics`, and `/prometheus` endpoints. The `spring-boot-docker-compose` dependency (optional,
dev-only) auto-manages the Docker Compose stack when running from an IDE.

---

### <span style="color:hsl(92,80%,58%)">Spring AI 2.0.1</span>

**What it is:** The Spring team's (Broadcom) abstraction layer that gives Spring applications a
uniform interface over multiple LLM providers, embedding models, vector stores, and document
loaders.

**How it's used here across modules:**

<ul>

- **llm-rag-pipeline** uses `spring-ai-starter-model-openai` to call OpenAI's
  `text-embedding-3-small` model and convert document chunks into 1536-dimension float vectors
  before writing them to OpenSearch. It also uses `spring-ai-starter-vector-store-opensearch` as
  the Spring AI-managed vector store abstraction. The `ChatClient` bean (backed by OpenAI) drives
  the `LlmPointwiseReranker` and the optional `ChunkEnricher` (which calls Spring AI's
  `KeywordMetadataEnricher` and `SummaryMetadataEnricher` to add LLM-derived keywords and
  per-chunk summaries to chunk metadata). Document loading uses the three Spring AI readers:
  `spring-ai-pdf-document-reader` (text PDFs), `spring-ai-tika-document-reader` (generic MIME
  types via Apache Tika), and `spring-ai-markdown-document-reader` (wiki/markdown files).

- **llm-rag-vectorless** uses `spring-ai-starter-model-anthropic` to wire a `ChatClient` backed
  by Claude. The `RagController` calls `chatClient.prompt().user(message).call().content()` to
  generate grounded answers from BM25- or PageIndex-retrieved context. No vector store is
  involved.

</ul>

---

### <span style="color:hsl(230,80%,58%)">OpenAI Embeddings (`text-embedding-3-small`)</span>

**What it is:** OpenAI's general-purpose text embedding model that converts arbitrary text into a
1536-dimension dense vector capturing semantic meaning.

**How it's used here:** Only `llm-rag-pipeline` uses embeddings. During ingestion, every text
chunk is sent to the OpenAI API and returned as a float array. That vector is stored alongside the
chunk text in the OpenSearch kNN index. At query time, the user's question is embedded with the
same model and the resulting vector is used to perform an approximate nearest-neighbor search over
all stored chunk vectors. The dimension `1536` is pinned in `application.yml` and must match what
`text-embedding-3-small` returns.

---

### <span style="color:hsl(7,80%,58%)">OpenSearch 3.8</span>

**What it is:** An open-source search and analytics engine (AWS fork of Elasticsearch) that
supports both traditional BM25 keyword search and approximate k-nearest-neighbor (kNN) vector
search via the HNSW algorithm.

**How it's used here:** `llm-rag-pipeline` stores every ingested chunk in an OpenSearch index
(`nexacorp_index` by default). The index is created with the `knn` field type and `hnsw` engine
so Spring AI's `OpenSearchVectorStore` can do cosine-similarity vector search. Three interchangeable
`SearchStrategy` implementations exist:

<ul>

- `VectorSearchStrategy` — pure kNN vector search using the embedded query.
- `KeywordSearchStrategy` — BM25 full-text search using the `match` query DSL.
- `HybridSearchStrategy` — runs both sides and fuses their ranked lists with **Reciprocal Rank
  Fusion** (damping constant k=60 from the original Cormack et al. paper), so neither score scale
  needs to be normalized before merging.

</ul>

OpenSearch Dashboards (port 5601) is also included in `docker-compose.yml` for visual inspection
of the index during development.

---

### <span style="color:hsl(145,80%,58%)">PostgreSQL 18</span>

**What it is:** The leading open-source relational database.

**How it's used here:** Used exclusively in `llm-rag-pipeline`. It stores two categories of data:

1. **Structured source content** — `faqs`, `release_notes`, and `announcements` tables (seeded
   in `V1__init_schema.sql` and `V2__seed_data.sql`) that the `DatabaseIngestionService` reads,
   formats as Markdown rows, and feeds into the chunking + embedding pipeline.
2. **Operational metadata** — an `ingestion_log` table (`V4__ingestion_log.sql`) that records
   every ingestion run for deduplication and audit. (A custom `api_keys` table used to live here
   too — `V3__api_keys.sql` created it, `V5__drop_api_keys.sql` drops it now that authentication
   is Keycloak OAuth2 JWTs, not a Postgres-backed key registry.)

Spring Boot's `JdbcTemplate` (not JPA/Hibernate) is used throughout — keeping the persistence
layer thin and explicit.

---

### <span style="color:hsl(282,80%,58%)">Flyway</span>

**What it is:** A database migration library that applies versioned SQL scripts to a schema in
order, tracking which have already run in a `flyway_schema_history` table.

**How it's used here:** `llm-rag-pipeline` uses Flyway to manage the PostgreSQL schema. Five
migration scripts live under `src/main/resources/db/migration/`: `V1` creates the source-content
tables, `V2` seeds sample data, `V3` added the (now-dropped) `api_keys` table, `V4` adds the
`ingestion_log` table, and `V5` drops `api_keys` now that auth is Keycloak-based. Migrations run
automatically on startup. Spring Boot 4 requires both `flyway-core` and the
separate `spring-boot-flyway` auto-configuration module to trigger migration — a Spring Boot 4
split that is explicitly documented in the `pom.xml` comments.

---

### <span style="color:hsl(60,80%,50%)">Neo4j 2026.09 with APOC</span>

**What it is:** A native graph database where data is stored as nodes and directed relationships
rather than rows and columns. APOC (Awesome Procedures On Cypher) is a plugin that adds hundreds
of utility procedures, including full-text index management.

**How it's used here:** `llm-rag-graph` stores an entire corporate knowledge graph in Neo4j: six
node types (`Company`, `Department`, `Team`, `Employee`, `Project`, `Technology`) connected by
seven relationship types (`HAS_DEPARTMENT`, `HAS_TEAM`, `HAS_MEMBER`, `REPORTS_TO`, `WORKS_ON`,
`USES_TECHNOLOGY`, `COLLABORATES_WITH`). The graph is seeded automatically at startup by
`GraphDataSeeder` if the database is empty, which also creates a native full-text index
(`CREATE FULLTEXT INDEX entitySearch`, no APOC needed) across all node `name` properties so the
`GraphContextExtractor` can run fuzzy keyword lookups before following relationship traversals.
APOC is enabled in the Compose service for ad-hoc exploration in Neo4j Browser. The Bolt protocol (port 7687) is used
for all application-to-database communication.

---

### <span style="color:hsl(197,80%,58%)">Spring Data Neo4j</span>

**What it is:** The Spring Data module for Neo4j, providing `@Node`-annotated domain objects,
`Neo4jRepository` interfaces, and a `Neo4jClient` for raw Cypher queries.

**How it's used here:** `llm-rag-graph` models its domain as `@Node` classes (`Employee`,
`Department`, `Team`, `Company`, `Project`, `Technology`) with `@Relationship` annotations that
tell Spring Data Neo4j how to load connected nodes eagerly. Six repository interfaces
(`EmployeeRepository`, `DepartmentRepository`, etc.) extend `Neo4jRepository` and declare
`@Query`-annotated methods for keyword search. The `GraphContextExtractor` mixes Spring Data
repository calls (for typed, eagerly-fetched entities) with direct `Neo4jClient` Cypher queries
(for multi-hop path traversals like management chains and collaboration paths that are awkward to
express as derived query methods).

---

### <span style="color:hsl(335,80%,58%)">Anthropic Java SDK (`anthropic-java` 2.34.0)</span>

**What it is:** Anthropic's official first-party Java SDK for calling the Claude API directly,
without going through a Spring AI abstraction layer.

**How it's used here:** `llm-rag-graph` uses the SDK directly in `AnthropicLLMService` to call
Claude with an `AnthropicClient` bean. This module deliberately bypasses Spring AI to show how
the raw SDK works: it builds a `MessageCreateParams` object with a structured system prompt (that
explains the graph schema to Claude), passes the formatted graph-context string and the user's
question as the user message, and enables `ThinkingConfigAdaptive` (Claude's extended thinking
mode) for deeper reasoning over the graph context. The response is parsed by filtering content
blocks for `isText()`.

---

### <span style="color:hsl(112,80%,58%)">Claude (Anthropic LLM)</span>

**What it is:** Anthropic's family of large language models, accessed via API. This project uses
`claude-opus-4-8` by default in `llm-rag-graph` and whichever model is configured in
`llm-rag-vectorless`.

**How it's used here:**

<ul>

- In **llm-rag-graph**, Claude receives the formatted graph-context string extracted from Neo4j
  (structured as bullet points listing entity facts, management chains, project assignments, and
  collaboration edges) plus the user's natural-language question. It is instructed to answer
  *only* from the provided graph context, cite node names and relationship paths explicitly, and
  flag when context is insufficient — preventing hallucination.

- In **llm-rag-vectorless**, Claude is called via Spring AI's `ChatClient` to generate answers
  grounded in the BM25- or PageIndex-retrieved text chunks. The prompt instructs it to answer
  only from the provided context or say it doesn't know.

- In **llm-rag-pipeline**, Claude (or another OpenAI-compatible model via the `ChatClient`) is
  optionally used for two purposes: the `LlmPointwiseReranker` asks it to score each candidate
  chunk's relevance on a 0–100 scale; and the `ChunkEnricher` (when enabled) calls Spring AI's
  `SummaryMetadataEnricher` and `KeywordMetadataEnricher` to generate per-chunk summaries and
  keyword tags.

</ul>

---

### <span style="color:hsl(250,80%,58%)">BM25 (Okapi BM25)</span>

**What it is:** A classic probabilistic information-retrieval ranking function — the algorithm
behind most traditional search engines. It scores documents by term-frequency saturation and
document-length normalization without any machine learning.

**How it's used here in two distinct modules:**

<ul>

- **llm-rag-vectorless** implements BM25 from scratch in `BM25Retriever`. At startup it builds
  an in-memory inverted index over all loaded document chunks (TF arrays keyed by term, plus IDF
  map), with parameters k1=1.2 and b=0.75. Every query is tokenized (lowercased, punctuation
  stripped, stop words removed) and scored against the index at O(|query terms| × |corpus|) cost.
  This is the always-on retrieval path — no GPU, no API key, no vector database required.

- **llm-rag-pipeline** has a `KeywordSearchStrategy` that delegates to OpenSearch's built-in BM25
  `match` query (which OpenSearch computes server-side over its inverted index), and a
  `Bm25Reranker` that re-scores an already-retrieved candidate set in-process for a second-pass
  reranking step.

</ul>

---

### <span style="color:hsl(27,80%,58%)">PageIndex (cloud tree-reasoning retrieval)</span>

**What it is:** A third-party cloud service (`api.pageindex.ai`) that accepts PDF uploads, builds
a hierarchical document index, and performs retrieval using LLM-guided tree reasoning rather than
vector similarity — no embedding model required.

**How it's used here:** `llm-rag-vectorless`'s `PageIndexClient` exposes three operations: upload
a PDF (returns a `doc_id`), poll until processing is complete, and query for relevant excerpts.
The retrieval call is asynchronous — the client posts a retrieval job and polls until status is
`completed`, then extracts text from `retrieved_nodes[].relevant_contents[].relevant_content`.
PageIndex is opt-in (activated by `rag.pageindex.enabled=true` and a `PAGEINDEX_API_KEY`), so the
module runs fully offline using only BM25 when the key is absent.

---

### <span style="color:hsl(165,80%,58%)">Apache PDFBox 3.x</span>

**What it is:** An open-source Java library for reading, rendering, and extracting text from PDF
files.

**How it's used here:** Used in both `llm-rag-pipeline` and `llm-rag-vectorless`. In
`llm-rag-pipeline` it serves two roles: Spring AI's `PdfDocumentReader` uses it under the hood to
extract text from text-based PDFs, and the `PdfIngestionService` uses PDFBox directly to render
individual scanned pages to `BufferedImage` objects before passing them to Tesseract OCR. PDFBox
is pinned to version 3.0.7 to match the version Spring AI's PDF/Tika readers bring transitively —
downgrading to 2.x would cause class conflicts.

---

### <span style="color:hsl(302,80%,58%)">Apache Tika</span>

**What it is:** A content-detection and extraction toolkit that can parse hundreds of file formats
(Word, PowerPoint, HTML, XML, etc.) and return plain text.

**How it's used here:** `llm-rag-pipeline` includes `spring-ai-tika-document-reader`, which wraps
Tika as a catch-all document reader. When the `ChunkingOrchestrator` encounters a source type
that is neither PDF, WIKI, nor DATABASE, it falls back to the token-based chunking strategy, and
the ingestion layer can use Tika to extract the raw text first. This means the pipeline can ingest
Office documents and other binary formats without writing a dedicated reader.

---

### <span style="color:hsl(80,80%,58%)">Apache POI</span>

**What it is:** The Java library for reading and writing Microsoft Office file formats (`.xlsx`,
`.xls`, `.docx`, etc.).

**How it's used here:** `llm-rag-pipeline` uses `poi-ooxml` in its Excel ingestion path to open
workbooks, iterate over sheets and rows, and convert tabular data into Markdown-formatted tables.
Those Markdown tables are then fed into the standard chunking pipeline so spreadsheet content
becomes searchable vector chunks.

---

### <span style="color:hsl(217,80%,58%)">Tesseract OCR (tess4j)</span>

**What it is:** Google's open-source OCR engine, wrapped for Java by tess4j.

**How it's used here:** `llm-rag-pipeline` includes an opt-in OCR path for scanned PDFs (image
PDFs where text cannot be extracted digitally). When enabled, `PdfIngestionService` renders each
PDF page to an image with PDFBox 3.x, passes the image to Tesseract, and feeds the resulting text
into the chunking pipeline. Tesseract degrades gracefully — if the native `libtesseract` shared
library is absent at runtime, OCR is skipped and the pipeline continues with whatever text PDFBox
extracted directly.

---

### <span style="color:hsl(355,80%,58%)">Spring Security</span>

**What it is:** The standard security framework for Spring applications, handling authentication,
authorization, CORS, session management, and security response headers.

**How it's used here:** `llm-rag-pipeline` and `llm-rag-graph` use Spring Security as OAuth2
**resource servers** for a stateless REST API — no session, no custom API-key table. The
`SecurityConfig` disables form login, HTTP Basic, CSRF, and sessions, applies security headers
(HSTS, frame deny, referrer policy), and configures `oauth2ResourceServer().jwt(...)` to validate
`Authorization: Bearer` tokens against a Keycloak realm's JWKS endpoint (`spring.security.oauth2.resourceserver.jwt.issuer-uri`).
A custom `JwtAuthenticationConverter` maps Keycloak's `realm_access.roles` claim to Spring
`ROLE_*` authorities. `RateLimitFilter` implements an in-memory token-bucket rate limiter (keyed
by Bearer token or client IP) that returns HTTP 429 when exhausted. Authentication can be disabled
entirely with `app.security.auth-enabled=false` for development while keeping the CORS and
rate-limiting behavior active.

---

### <span style="color:hsl(132,80%,58%)">Micrometer + Prometheus + Grafana</span>

**What it is:** Micrometer is a metrics facade for JVM applications; Prometheus is a time-series
database that scrapes metrics endpoints; Grafana is the visualization layer that turns Prometheus
data into dashboards.

**How it's used here:** `llm-rag-pipeline` wires full observability. `ObservabilityConfig`
registers `TimedAspect` (so `@Timed`-annotated methods become Prometheus histograms) and
`ObservedAspect` (so `@Observed` methods open distributed-tracing spans). The Actuator's
`/actuator/prometheus` endpoint is scraped by Prometheus. Custom metrics include SLO histograms
for HTTP latency (buckets at 50ms, 100ms, 200ms, 300ms, 500ms, 1s, 2s, 5s) and four
`rag.eval.*` gauges (`mrr`, `context_precision`, `precision_at_k`, `recall_at_k`) updated every
time the `RetrievalEvaluator` runs against the gold query set. A pre-built Grafana dashboard JSON
(`grafana-dashboard-rag.json`) is provisioned automatically.

---

### <span style="color:hsl(270,80%,58%)">OpenTelemetry + Grafana Tempo</span>

**What it is:** OpenTelemetry is the vendor-neutral standard for distributed tracing. Grafana Tempo
is a high-scale distributed-tracing backend that stores and queries OTLP traces.

**How it's used here:** `llm-rag-pipeline` uses `micrometer-tracing-bridge-otel` and
`opentelemetry-exporter-otlp` to export traces over OTLP HTTP to Tempo (configured at
`http://localhost:4318/v1/traces`). Sampling is set to 100% (`probability: 1.0`) in development.
Every `@Observed` method in the retrieval pipeline opens a span, so a single retrieval request
produces a trace that shows ingestion, vector search, post-processing, and reranking as child
spans.

---

### <span style="color:hsl(47,80%,50%)">Loki + Logstash Logback Encoder</span>

**What it is:** Grafana Loki is a horizontally-scalable log aggregation system; Logstash Logback
Encoder is a Logback appender that emits structured JSON logs instead of plain text.

**How it's used here:** `llm-rag-pipeline` uses `logstash-logback-encoder` to write every log
line as a JSON object (with timestamp, level, logger, thread, trace ID, and message fields) to
stdout. Loki scrapes those JSON logs, and Grafana's Loki datasource makes them queryable and
correlatable with Prometheus metrics and Tempo traces — all three signals in one dashboard.

---

### <span style="color:hsl(185,80%,58%)">Retrieval Evaluation (MRR, P@k, R@k, RAGAS Context Precision)</span>

**What it is:** A set of information-retrieval quality metrics: Mean Reciprocal Rank (MRR)
measures how early the first relevant result appears; Precision@k measures the fraction of top-k
results that are relevant; Recall@k measures the fraction of relevant sources found in the top k;
and RAGAS Context Precision is a variant that weights relevant chunks by their rank.

**How it's used here:** `llm-rag-pipeline`'s `RetrievalEvaluator` loads a gold query set from
`src/main/resources/eval/qrels.json` (a list of queries each paired with their known-relevant
source names), runs each query through the live `RetrievalService`, and computes all four
metrics. Results are exposed as Micrometer gauges (`rag.eval.mrr`, `rag.eval.context_precision`,
etc.) so they appear in Grafana alongside latency and throughput metrics. The evaluation endpoint
(`POST /api/evaluate`) triggers a run on demand.

---

### <span style="color:hsl(322,80%,58%)">Lombok</span>

**What it is:** A compile-time annotation processor that generates boilerplate Java code
(`getters`, `setters`, `constructors`, `toString`, `equals`, `hashCode`, `@Slf4j` loggers) from
annotations.

**How it's used here:** All three modules use Lombok extensively. `@RequiredArgsConstructor`
generates constructors that inject all `final` fields, eliminating Spring constructor-injection
boilerplate. `@Slf4j` adds a `log` field without a `LoggerFactory.getLogger(...)` call.
`@Data` replaces all manual getters and setters on the nine `@ConfigurationProperties` classes
(`EmbeddingCacheProperties`, `SemanticCacheProperties`, `OcrProperties`, `IngestionProperties`, etc.),
cutting roughly 120 lines of boilerplate across the pipeline module. `@Getter` covers Spring event
classes (`IngestionCompletedEvent`, `VectorsStoredEvent`) that extend `ApplicationEvent` and therefore
cannot be Java records. Command classes (`IngestCommand`, `DeleteCommand`, `IngestAllCommand`) use
`@RequiredArgsConstructor` to remove their explicit constructors. `@Getter`/`@Setter`/`@NoArgsConstructor`
remain on Neo4j `@Node` domain classes in `llm-rag-graph`. Lombok is excluded from the final JAR
(`<optional>true</optional>`) and stripped by the Spring Boot Maven plugin.

Where a class is a pure immutable data holder with no superclass, **Java records** are preferred
over Lombok — `KnowledgeRequest`, `IngestedDocument`, `IngestionJob`, `GraphContext`, and all REST
DTOs (`GenerateRequest`, `RagRequest`, `RagResponse`, `GraphStats`, …) are records.

---

### <span style="color:hsl(100,80%,58%)">Testcontainers</span>

**What it is:** A Java testing library that spins up real Docker containers (databases, message
brokers, etc.) for the duration of a test suite, eliminating the need for mocks or external
services in integration tests.

**How it's used here:** `llm-rag-pipeline`'s integration tests use Testcontainers to start real
PostgreSQL 18, OpenSearch 3.8, MongoDB 8 and Redis 8 containers (Postgres and Mongo wired through
Spring Boot's `@ServiceConnection`), and `llm-rag-graph`'s repository tests start Neo4j 2026.09.
This means the Flyway migrations run against a real database, ingestion really dual-writes to
Mongo and OpenSearch, and retrieval tests can actually store and search vectors — all without any
pre-installed external services, and with automatic cleanup after the test run. The integration
tests are skipped (not failed) when no Docker daemon is available.

---

### <span style="color:hsl(237,80%,58%)">JaCoCo</span>

**What it is:** The standard Java code-coverage measurement tool, integrated as a Maven plugin.

**How it's used here:** all three modules inherit JaCoCo's `prepare-agent` and `report` executions
from the shared `super-pom` parent, so every module always produces a coverage report in
`target/site/jacoco/` on `mvn verify`. Two of the three modules additionally add their own
`jacoco-check` execution to *gate* the build on a minimum instruction-coverage ratio, and the two
gates are set to different thresholds: `llm-rag-pipeline`'s own `pom.xml` enforces
`COVEREDRATIO ≥ 0.40`, while `llm-rag-graph`'s enforces a stricter `COVEREDRATIO ≥ 0.70`.
`llm-rag-vectorless` has no `jacoco-check` execution at all — coverage is measured and reported but
never gates the build. The pipeline's 40% threshold is the most conservative of the three,
reflecting that module's much larger surface area (ingestion, chunking, retrieval, reranking,
caching, security) relative to its current test suite; raising it as coverage improves is an
explicit TODO rather than an oversight.

---

### <span style="color:hsl(15,80%,58%)">OpenAPI / Swagger Parser</span>

**What it is:** A static contract-validation library (Swagger Parser v3) that can parse and
validate an OpenAPI 3.x YAML/JSON file against the specification.

**How it's used here:** `llm-rag-pipeline` ships a hand-authored `src/main/resources/static/openapi.yaml`
that documents every REST endpoint. An `OpenApiContractTest` reads that YAML with the Swagger
Parser and asserts that it parses without errors, keeping the shipped contract syntactically valid
as the code evolves.

---

### <span style="color:hsl(152,80%,58%)">Docker Compose</span>

**What it is:** A tool for defining and running multi-container Docker applications from a single
YAML file.

**How it's used here:** One `docker-compose.yml` at the repository root holds the infrastructure
for all three modules: PostgreSQL 19 (beta) on 5432, OpenSearch 3.8 on 9200 with OpenSearch
Dashboards on 5601, MongoDB 8 on 27017 with Mongo Express on 8082, Redis 8 on 6379 with
RedisInsight on 5540, and Neo4j 2026.09 (APOC enabled) on 7474/7687. The applications themselves
run from Maven or the IDE (`llm-rag-pipeline` on 8081, `llm-rag-graph` and `llm-rag-vectorless`
both default to 8080, so start those two on different ports if you need both). The
`spring-boot-docker-compose` dev dependency lets Spring Boot auto-start and auto-stop the Compose
services when running from an IDE.

---

### <span style="color:hsl(290,80%,58%)">git-commit-id Maven Plugin</span>

**What it is:** A Maven plugin that reads the current git commit hash, branch, and timestamp at
build time and writes them to a `git.properties` file baked into the JAR.

**How it's used here:** All three modules include this plugin. Combined with Spring Boot Actuator's
`/actuator/info` endpoint (configured with `info.git.mode: full`), every running instance exposes
its exact git commit SHA, branch, build timestamp, and dirty flag. This makes it straightforward
to correlate a production incident with the exact code version that was deployed.
