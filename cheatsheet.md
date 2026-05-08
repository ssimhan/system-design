# System Design Cheat Sheet
> Quick-reference for vibe coders. Concepts grouped by category with one-liner definitions.

---

## Foundations

| Concept | What it means |
|---|---|
| **Scalability** | The system can handle more load (users, data, requests) without breaking |
| **Availability** | The system is up and usable when you need it (measured in "nines": 99.9% = ~9hrs downtime/year) |
| **Reliability** | The system does what it's supposed to, consistently, without silent errors |
| **Fault Tolerance** | The system keeps working even when parts of it fail |
| **Latency** | How long a single request takes (speed) |
| **Throughput** | How many requests the system can handle per second (volume) |
| **Single Point of Failure (SPOF)** | One component whose failure takes down the whole system — avoid these |
| **CAP Theorem** | A distributed system can only guarantee 2 of 3: Consistency, Availability, Partition tolerance |
| **Horizontal Scaling** | Add more machines (scale out) |
| **Vertical Scaling** | Make one machine bigger/faster (scale up) |

---

## Data & Storage

| Concept | What it means |
|---|---|
| **SQL (Relational DB)** | Structured data in tables with strict schemas; great for relationships and transactions (e.g. Postgres, MySQL) |
| **NoSQL** | Flexible schema; trades some consistency for speed/scale (e.g. MongoDB, Redis, DynamoDB) |
| **ACID** | Properties of reliable DB transactions: Atomic, Consistent, Isolated, Durable |
| **Indexing** | Pre-built lookup table so the DB finds rows fast without scanning everything |
| **Sharding** | Splitting a database across multiple machines by data range or hash |
| **Replication** | Copying data to multiple nodes for redundancy and read speed |
| **Caching** | Storing results of expensive operations in fast memory (RAM) so you don't recompute them |
| **Cache Hit/Miss** | Hit = data found in cache (fast). Miss = not found, must fetch from DB (slow) |
| **Cache Eviction** | Policy for what gets removed when cache is full (LRU = remove least recently used) |
| **CDN** | Content Delivery Network — copies static files (images, JS) to servers near users globally |

---

## APIs & Communication

| Concept | What it means |
|---|---|
| **API** | A defined interface for software to talk to other software |
| **REST** | Architectural style for APIs: uses HTTP verbs (GET, POST, PUT, DELETE), stateless |
| **HTTP/HTTPS** | The protocol web browsers and APIs use to transfer data; HTTPS = encrypted |
| **Idempotency** | Calling the same operation multiple times produces the same result as calling it once — safe to retry |
| **Rate Limiting** | Capping how many requests a client can make per time window to prevent abuse |
| **Webhook** | Instead of polling ("any updates?"), the server calls you when something happens |
| **WebSocket** | Persistent two-way connection between client and server (vs. HTTP's one-shot request/response) |
| **GraphQL** | Query language for APIs where the client specifies exactly what data it wants |
| **API Gateway** | A single entry point that routes requests, handles auth, rate limiting, and logging |
| **Load Balancer** | Distributes incoming requests across multiple servers so no one server is overwhelmed |

---

## Design Principles

| Concept | What it means |
|---|---|
| **Modularity** | Breaking a system into independent, interchangeable pieces |
| **Separation of Concerns** | Each module/function does one thing and doesn't bleed into others |
| **DRY** | Don't Repeat Yourself — write logic once, reuse it |
| **Single Responsibility** | One class/function should have one job |
| **Loose Coupling** | Components interact through interfaces, not internal details — easy to swap one out |
| **High Cohesion** | Things that belong together are kept together |
| **Abstraction** | Hiding implementation details behind a simpler interface |
| **Microservices** | Architecture where the app is split into small, independently deployable services |
| **Monolith** | All code runs in one deployable unit — simpler to start, harder to scale |
| **Event-Driven** | Components communicate by emitting/consuming events rather than calling each other directly |

---

## Dev Practices

| Concept | What it means |
|---|---|
| **TDD (Test-Driven Development)** | Write the test first, then write the code to make it pass |
| **Unit Test** | Tests a single function or component in isolation |
| **Integration Test** | Tests that multiple components work correctly together |
| **CI/CD** | Continuous Integration/Delivery — automatically test and deploy code on every push |
| **Version Control** | Tracking changes to code over time (Git) — enables rollback and collaboration |
| **Code Review** | A teammate reads your code before it merges — catches bugs and spreads knowledge |
| **Semantic Versioning** | `MAJOR.MINOR.PATCH` — breaking change / new feature / bug fix |
| **Feature Flag** | Toggle a feature on/off without deploying new code |
| **Rollback** | Reverting to a previous version when a deploy breaks something |
| **Observability** | Logging, metrics, and tracing that let you see what's happening inside a running system |

---

## ML Systems Lite *(for AI/vibe coders)*

| Concept | What it means |
|---|---|
| **Model API** | An endpoint that accepts input and returns a prediction — you call it like any other API |
| **Prompt Engineering** | Crafting inputs to an LLM to reliably get the output you want |
| **Context Window** | The max amount of text an LLM can "see" at once — affects what you can pass in |
| **RAG** | Retrieval-Augmented Generation — give the model relevant documents at query time instead of retraining |
| **Embeddings** | Numerical representations of text that capture semantic meaning — used for search and similarity |
| **Data Quality** | Garbage in, garbage out — the model is only as good as the data it was trained on |
| **Latency vs Accuracy tradeoff** | Faster models tend to be less accurate; pick based on your use case |
| **Streaming** | Returning model output token-by-token as it's generated, rather than waiting for the full response |
| **Temperature** | Controls randomness in LLM output — low = predictable, high = creative |

---

## Tradeoffs to Know

| When you want... | You often sacrifice... |
|---|---|
| High availability | Strong consistency |
| Low latency | Higher cost or stale data |
| Strong consistency | Availability (during partitions) |
| High throughput | Low latency per request |
| Horizontal scaling | Simplicity |
| Microservices | Operational simplicity of a monolith |

---

*Sources: [System Design Primer](https://github.com/donnemartin/system-design-primer) · [System Design 101](https://github.com/ByteByteGoHq/system-design-101) · [Awesome System Design Resources](https://github.com/ashishps1/awesome-system-design-resources) · [ML Systems Design](https://github.com/chiphuyen/machine-learning-systems-design)*
