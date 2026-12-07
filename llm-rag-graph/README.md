# <span style="color:hsl(198,80%,58%)">LLM RAG Graph</span>

A **Graph RAG** (Retrieval-Augmented Generation) pipeline built on **Neo4j** and **Anthropic Claude**.

- Models a 4-level corporate knowledge graph (Company → Department → Team → Employee) for TechCorp
- Answers natural-language questions by traversing typed graph relationships before calling the LLM
- Goes far beyond flat vector search by exploiting the structure encoded in graph edges
- Returns precise, factually-grounded answers — the LLM narrates graph facts rather than inventing them

---

<a id="what-is-rag"></a>
## <span style="color:hsl(336,80%,58%)"><a name="h-00-what-is-rag"><img src="images/icons/heading/README/00-what-is-rag.svg" height="36" align="middle" alt="What is RAG?"></a></span>

- **Retrieval-Augmented Generation (RAG)** combines a structured retrieval step with a large language model
- Instead of relying solely on the model's training-time knowledge, relevant context is fetched at query time
- That context is injected into the prompt, letting the LLM reason over fresh, private, or structured data
- This approach keeps the model grounded and dramatically reduces hallucination on domain-specific questions

---

<a id="traditional-rag-vs-graph-rag"></a>
## <span style="color:hsl(113,80%,58%)"><a name="h-00-traditional-rag-vs-graph-rag"><img src="images/icons/heading/README/00-traditional-rag-vs-graph-rag.svg" height="36" align="middle" alt="Traditional RAG vs Graph RAG"></a></span>

| Dimension                  | Traditional RAG                               | Graph RAG                                                          |
|----------------------------|-----------------------------------------------|--------------------------------------------------------------------|
| **Storage**                | Vector database (embeddings)                  | Graph database (nodes + relationships)                             |
| **Retrieval unit**         | Chunk of text (flat)                          | Paths and subgraphs (structured)                                   |
| **Relationship awareness** | None — chunks are independent                 | First-class — traverses edges at query time                        |
| **Multi-hop reasoning**    | Weak — requires the answer to be in one chunk | Strong — follows chains: Employee → Manager → Department → Project |
| **Context quality**        | Semantically similar text                     | Factually connected entities with typed relationships              |
| **Data freshness**         | Requires re-embedding on updates              | Graph writes are immediately queryable                             |
| **Query type**             | "What does doc X say about topic Y?"          | "Who in Engineering works on ML projects and reports to the CTO?"  |
| **Hallucination risk**     | Higher — context gaps are silent              | Lower — missing relationships return no path, not a wrong answer   |

### <span style="color:hsl(251,80%,58%)">Why relationships matter</span>

- Traditional RAG retrieves the most similar text chunks, which requires the full answer to be co-located in a single
  chunk
- Multi-hop questions (e.g., *"Which engineers on the fraud detection project report to Eve?"*) cannot be answered
  reliably this way
- In a knowledge graph the same question becomes a 3-hop Cypher traversal:

```
Employee -[:WORKS_ON]-> Project <-[:WORKS_ON]- Employee -[:REPORTS_TO*]-> Eve
```

- The graph returns precise, structured facts as a result set — not a ranked similarity score
- The LLM's only job is then to narrate those facts in natural language, not to invent or guess them
- Missing relationships return an empty result, making knowledge gaps explicit rather than silent

---

<a id="architecture"></a>
## <span style="color:hsl(28,80%,58%)"><a name="h-00-architecture"><img src="images/icons/heading/README/00-architecture.svg" height="36" align="middle" alt="Architecture"></a></span>

```mermaid
flowchart TB
    Req(["HTTP Request"]) --> RC["RagController\nPOST /api/v1/rag/query"]
    RC --> Svc["GraphRAGService\n(Facade — orchestrates the flow)"]
    Svc --> Ext["GraphContextExtractor"]
    Svc --> LLMSvc["AnthropicLLMService\nclaude-opus-4-8"]

    subgraph EXT["GraphContextExtractor steps"]
        direction TB
        E1["1. Keyword extraction"]
        E2["2. Full-text index search (entitySearch)"]
        E3["3. Entity traversal\n Employees+managers · Departments+teams · Projects+technologies"]
        E4["4. Multi-level Cypher paths\n Org hierarchy (4 hops) · Management chains\n Project↔technology paths · Cross-dept collaboration"]
        E5["5. Deduplicate & format"]
        E1 --> E2 --> E3 --> E4 --> E5
    end
    Ext -.-> EXT

    EXT --> Ctx["GraphContext\n(structured text + entity list)"]
    Ctx --> LLMSvc
    LLMSvc --> Gen["Injects graph context into the prompt\nLLM generates grounded answer"]
    Gen --> Resp["RagResponse { question, answer, graphContext, entities, latencyMs }"]
```

### <span style="color:hsl(166,80%,58%)">Query sequence (`POST /api/v1/rag/query`)</span>

```mermaid
sequenceDiagram
    actor Client
    participant RC as RagController
    participant Svc as GraphRAGService
    participant Ext as GraphContextExtractor
    participant Neo as Neo4j (full-text index + Cypher)
    participant LLM as AnthropicLLMService

    Client->>RC: POST /api/v1/rag/query {"question": "..."}
    RC->>Svc: query(question)
    Svc->>Ext: extractContext(question)
    Ext->>Ext: keyword extraction (strip stop words, up to 8 terms)
    Ext->>Neo: entitySearch full-text lookup
    Neo-->>Ext: matching node names across all labels
    Ext->>Neo: typed Cypher traversals (org hierarchy, management chains,\nproject↔technology, cross-dept collaboration)
    Neo-->>Ext: subgraph paths
    Ext->>Ext: deduplicate & cap at maxContextNodes×3 lines
    Ext-->>Svc: GraphContext (structured text + entity list)
    Svc->>LLM: generate(systemPrompt + graphContext, question)
    Note over LLM: ThinkingConfigAdaptive (extended thinking)<br/>enabled for deeper multi-hop reasoning
    LLM-->>Svc: grounded answer
    Svc-->>RC: RagResponse
    RC-->>Client: {question, answer, graphContext, entities, latencyMs}
```

---

<a id="knowledge-graph--techcorp"></a>
## <span style="color:hsl(303,80%,58%)"><a name="h-00-knowledge-graph-techcorp"><img src="images/icons/heading/README/00-knowledge-graph-techcorp.svg" height="36" align="middle" alt="Knowledge Graph — TechCorp"></a></span>

The seeder (`GraphDataSeeder`) builds a realistic 4-level corporate hierarchy on startup.

```mermaid
flowchart TB
    TC["TechCorp (Company)"]
    Eng["Engineering (Department)"]
    Prod["Product (Department)"]
    DS["Data Science (Department)"]

    TC --> Eng
    TC --> Prod
    TC --> DS

    Eng -. COLLABORATES_WITH .-> DS
    Eng -. COLLABORATES_WITH .-> Prod
    Prod -. COLLABORATES_WITH .-> Eng
    Prod -. COLLABORATES_WITH .-> DS
    DS -. COLLABORATES_WITH .-> Eng

    Eng --> BT["Backend Team"]
    Eng --> PT["Platform Team"]
    BT --> Alice["Alice Chen (Principal Engineer)"]
    BT --> Bob["Bob Martinez (Senior Engineer)"]
    PT --> Frank["Frank Kim (Platform Engineer)"]
    PT --> James["James Wright (Staff Engineer)"]
    Bob -. REPORTS_TO .-> Alice
    Alice -. REPORTS_TO .-> James
    Frank -. REPORTS_TO .-> James

    Prod --> FT["Frontend Team"]
    Prod --> PM["Product Management"]
    FT --> Charlie["Charlie Wang (Tech Lead)"]
    FT --> Diana["Diana Patel (Senior Frontend)"]
    PM --> Eve["Eve Johnson (VP of Product)"]
    PM --> Isabel["Isabel Torres (Senior PM)"]
    Diana -. REPORTS_TO .-> Charlie
    Charlie -. REPORTS_TO .-> Alice
    Isabel -. REPORTS_TO .-> Eve

    DS --> MLE["ML Engineering"]
    DS --> DP["Data Platform"]
    MLE --> Grace["Grace Liu (ML Engineer)"]
    DP --> Henry["Henry Brown (Data Scientist)"]
    Grace -. REPORTS_TO .-> Eve
    Henry -. REPORTS_TO .-> Grace
```

### <span style="color:hsl(81,80%,58%)">Projects (cross-cutting)</span>

| Project         | Status | Technologies                                | Owner dept   |
|-----------------|--------|---------------------------------------------|--------------|
| Project Alpha   | active | Java, Spring Boot, Kubernetes, PostgreSQL   | Engineering  |
| Project Beta    | active | React, TypeScript, GraphQL                  | Product      |
| Project Gamma   | active | Python, TensorFlow, Apache Spark, Kafka     | Data Science |
| Project Delta   | active | Apache Kafka, Java, Spring Boot, Kubernetes | Engineering  |
| Project Epsilon | active | Neo4j, Python, Java, Spring Boot            | Data Science |

### <span style="color:hsl(218,80%,58%)">Relationship types</span>

| Relationship        | From → To               | Properties                           |
|---------------------|-------------------------|--------------------------------------|
| `HAS_DEPARTMENT`    | Company → Department    | —                                    |
| `HAS_TEAM`          | Department → Team       | —                                    |
| `HAS_MEMBER`        | Team → Employee         | —                                    |
| `REPORTS_TO`        | Employee → Employee     | —                                    |
| `WORKS_ON`          | Employee → Project      | `role`, `allocationPct`, `startDate` |
| `USES_TECHNOLOGY`   | Project → Technology    | —                                    |
| `COLLABORATES_WITH` | Department → Department | —                                    |
| `OWNS_PROJECT`      | Department → Project    | —                                    |

---

<a id="tech-stack"></a>
## <span style="color:hsl(356,80%,58%)"><a name="h-00-tech-stack"><img src="images/icons/heading/README/00-tech-stack.svg" height="36" align="middle" alt="Tech Stack"></a></span>

| Layer       | Technology                                                       |
|-------------|------------------------------------------------------------------|
| Runtime     | Java 27                                                          |
| Framework   | Spring Boot 4.1                                                  |
| Graph DB    | Neo4j 2026.x (Spring Data Neo4j)                                 |
| LLM         | Anthropic Claude (claude-opus-4-8) via `anthropic-java` SDK 2.34 |
| Build       | Maven                                                            |
| Boilerplate | Lombok                                                           |

---

<a id="prerequisites"></a>
## <span style="color:hsl(133,80%,58%)"><a name="h-00-prerequisites"><img src="images/icons/heading/README/00-prerequisites.svg" height="36" align="middle" alt="Prerequisites"></a></span>

- Java 27
- Maven 3.9+
- Neo4j 2026.x running locally (default: `bolt://localhost:7687`)
- An [Anthropic API key](https://console.anthropic.com/)

---

<a id="setup"></a>
## <span style="color:hsl(271,80%,58%)"><a name="h-00-setup"><img src="images/icons/heading/README/00-setup.svg" height="36" align="middle" alt="Setup"></a></span>

### <span style="color:hsl(48,80%,50%)">1. Start Neo4j</span>

Using Docker:

```bash
docker run -d \
  --name neo4j \
  -p 7474:7474 -p 7687:7687 \
  -e NEO4J_AUTH=neo4j/password \
  neo4j:2026.09
```

Or `docker compose up -d neo4j` from the repository root, which also enables APOC.

Or use [Neo4j Desktop](https://neo4j.com/download/).

### <span style="color:hsl(186,80%,58%)">2. Set environment variables</span>

```bash
export ANTHROPIC_API_KEY=sk-ant-...
export NEO4J_PASSWORD=password       # default: password
```

### <span style="color:hsl(323,80%,58%)">3. Build and run</span>

```bash
./mvnw -pl llm-rag-graph spring-boot:run   # from the llm-rag root
```

- On first startup the application seeds the full TechCorp knowledge graph automatically (`app.graph.seed-data: true`)
- Subsequent restarts detect existing data and skip the seeding step entirely
- No manual Cypher scripts or migrations are required — the seeder is idempotent

---

<a id="api-reference"></a>
## <span style="color:hsl(101,80%,58%)"><a name="h-00-api-reference"><img src="images/icons/heading/README/00-api-reference.svg" height="36" align="middle" alt="API Reference"></a></span>

### <span style="color:hsl(238,80%,58%)">Query the RAG pipeline</span>

```
POST /api/v1/rag/query
Content-Type: application/json

{
  "question": "Who are the engineers working on the ML projects and who do they report to?"
}
```

**Response**

```json
{
  "question": "...",
  "answer": "Grace Liu (ML Engineer) leads Project Gamma...",
  "graphContext": "=== Graph Knowledge Context ===\n• Employee Grace Liu...",
  "relevantEntities": ["Grace Liu", "Project Gamma", "Data Science"],
  "citations": [
    { "nodeType": "Employee", "nodeId": "42", "nodeName": "Grace Liu", "relationship": "WORKS_ON" }
  ],
  "groundedness": null,
  "processingTimeMs": 1240,
  "timestamp": "2026-09-26T12:00:00Z"
}
```

`groundedness` stays `null` unless `app.rag.evaluate-groundedness=true` (one extra Claude call).

### <span style="color:hsl(16,80%,58%)">Graph inspection endpoints</span>

| Method | Path                                       | Description                                        |
|--------|--------------------------------------------|----------------------------------------------------|
| `GET`  | `/api/v1/graph/stats`                      | Node and relationship counts                       |
| `GET`  | `/api/v1/graph/companies/{name}/hierarchy` | Full company hierarchy                             |
| `GET`  | `/api/v1/graph/companies/{name}/employees` | Employees in a company (`limit` 1-100, `offset`)   |
| `GET`  | `/api/v1/graph/employees/{name}/context`   | Employee with projects and manager                 |
| `GET`  | `/api/v1/graph/employees/{name}/reports`   | Direct reports (`limit` 1-100, `offset`)           |
| `GET`  | `/api/v1/graph/projects/{name}/team`       | Everyone on a project (`limit` 1-100, `offset`)    |
| `GET`  | `/api/v1/graph/export`                     | Whole graph as D3 `nodes` + `links` (capped)       |

### <span style="color:hsl(153,80%,58%)">Health check</span>

```
GET /actuator/health
```

---

<a id="example-questions-to-try"></a>
## <span style="color:hsl(291,80%,58%)"><a name="h-00-example-questions-to-try"><img src="images/icons/heading/README/00-example-questions-to-try.svg" height="36" align="middle" alt="Example questions to try"></a></span>

```
Who does Alice Chen report to?
Which engineers have Kubernetes skills?
What technologies does Project Gamma use?
Who is working on Project Epsilon and in what role?
Which departments collaborate with Engineering?
List all employees in the Data Science department.
Who are Grace Liu's direct reports?
What projects is James Wright involved in?
```

---

<a id="configuration"></a>
## <span style="color:hsl(68,80%,50%)"><a name="h-00-configuration"><img src="images/icons/heading/README/00-configuration.svg" height="36" align="middle" alt="Configuration"></a></span>

Key settings in `application.yaml`:

```yaml
app:
  anthropic:
    model: claude-opus-4-8   # LLM model
    max-tokens: 4096
  graph:
    seed-data: true           # auto-seed on first boot
    context-depth: 4          # max relationship hops
    max-context-nodes: 20     # cap on retrieved entities
```

---

<a id="how-the-context-extraction-works"></a>
## <span style="color:hsl(206,80%,58%)"><a name="h-00-how-the-context-extraction-works"><img src="images/icons/heading/README/00-how-the-context-extraction-works.svg" height="36" align="middle" alt="How the context extraction works"></a></span>

1. **Keyword extraction** — stop words are stripped; up to 8 meaningful terms are pulled from the question.
2. **Full-text index search** — Neo4j's `entitySearch` index is queried for matching node names across all labels.
3. **Typed traversals** — for each keyword, four specialised Cypher queries run in parallel:
    - Org hierarchy paths: `Company → Department → Team → Employee`
    - Project paths: `Employee → Project → Technology`
    - Management chains: `Employee -[:REPORTS_TO*1..3]-> Manager`
    - Cross-department collaboration: `Department -[:COLLABORATES_WITH]-> Department`
4. **Deduplication and capping** — results are deduplicated and capped at `maxContextNodes × 3` lines.
5. **Prompt injection** — the formatted context block is prepended to the LLM prompt so Claude reasons over graph facts,
   not its training weights.

<a id="-design-patterns"></a>
## <span style="color:hsl(343,80%,58%)">🧩 <a name="h-00-design-patterns"><img src="images/icons/heading/README/00-design-patterns.svg" height="36" align="middle" alt="Design patterns"></a></span>

- `GraphRAGService` acts as a **Facade** over the full multi-step flow: keyword extraction → graph traversal → prompt
  assembly → LLM call
    - Callers interact with a single `query(String question)` method; none of the internal steps are exposed
- Spring Data Neo4j repositories follow the **Repository** pattern, keeping Cypher queries isolated from service logic
- There is a single LLM provider (`AnthropicLLMService`), so a Strategy interface for LLM providers is deliberately not
  introduced — adding one would be speculative abstraction
- See the [Design patterns section](../llm-rag-pipeline/README.md#design-patterns) in `llm-rag-pipeline` for the
  full GoF pattern inventory used across the llm-rag modules and the reasoning about where patterns are deliberately not
  applied

<a id="llm-integration--anthropic-java-sdk-not-spring-ai"></a>
## <span style="color:hsl(121,80%,58%)"><a name="h-00-llm-integration-anthropic-java-sdk-not-spring-ai"><img src="images/icons/heading/README/00-llm-integration-anthropic-java-sdk-not-spring-ai.svg" height="36" align="middle" alt="LLM Integration — Anthropic Java SDK (not Spring AI)"></a></span>

`AnthropicLLMService` calls Claude via the **`anthropic-java` SDK** (version 2.34) directly, bypassing Spring AI's
`ChatClient` abstraction entirely. This is intentional: Anthropic-specific features — extended thinking mode and
fine-grained token budget control — were not surfaced through the Spring AI model options at the time of development.

```java
// Extended thinking — lets Claude reason silently before composing the final answer
ThinkingConfigAdaptive.builder().build()
```

The service builds a `MessageCreateParams` with:

- System prompt (graph-context block injected before the user question)
- User question
- `ThinkingConfigAdaptive` — enables Claude's hidden chain-of-thought; the model produces a reasoning trace that is not
  visible in the response but improves answer accuracy on multi-hop graph questions
- Model: `claude-opus-4-8` (configured in `app.anthropic.model`)
- `AnthropicOkHttpClient.fromEnv()` — picks up `ANTHROPIC_API_KEY` automatically; no manual client wiring required

### <span style="color:hsl(258,80%,58%)">Why not Spring AI's ChatClient?</span>

| Spring AI `ChatClient`                   | Anthropic Java SDK                                        |
|------------------------------------------|-----------------------------------------------------------|
| Provider-neutral abstraction             | Direct access to all Anthropic-specific parameters        |
| Does not expose `ThinkingConfigAdaptive` | `ThinkingConfigAdaptive` built into `MessageCreateParams` |
| Adds transitive Spring AI dependencies   | Lightweight; only `anthropic-java` jar required           |
| Good fit for multi-provider or advisors  | Good fit when you need precise model control              |

### <span style="color:hsl(36,80%,58%)">Resilience</span>

All Anthropic calls are guarded by Resilience4j via Spring AOP annotations:

| Decorator                                                                    | Configuration key                                       | Behaviour                                                                                                                                         |
|------------------------------------------------------------------------------|---------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| `@CircuitBreaker(name = "llm-rag-graph", fallbackMethod = "fallbackAnswer")` | `resilience4j.circuitbreaker.instances.llm-rag-graph.*` | Opens after consecutive failures; returns a graceful degradation message from `fallbackAnswer` — the endpoint never throws 500 during LLM outages |
| `@Retry(name = "llm-rag-graph")`                                             | `resilience4j.retry.instances.llm-rag-graph.*`          | Retries transient network errors before the circuit-breaker counts a failure; uses exponential back-off                                           |

The `fallbackAnswer` method returns a structured `RagResponse` with a "service temporarily unavailable" message so
clients always receive a valid JSON response.

---

<a id="-build--test"></a>
## <span style="color:hsl(173,80%,58%)">🏗️ <a name="h-00-build-test"><img src="images/icons/heading/README/00-build-test.svg" height="36" align="middle" alt="Build &amp; test"></a></span>

```bash
mvn test
```

- Tests run **offline** — the `test` profile disables graph seeding and supplies a dummy Anthropic key
- No running Neo4j instance or real API key is required to execute the test suite
- `GraphRAGServiceTest` unit-tests the full RAG orchestration path:
    - Context extraction → LLM answer → response assembly
    - Graph-stats aggregation logic
    - All collaborators (Neo4j repositories, `AnthropicLLMService`) are mocked with Mockito
- `LlmRagGraphApplicationTests` verifies that the Spring application context assembles cleanly without errors
