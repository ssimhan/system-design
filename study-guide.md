# System Design Study Guide
> For non-coders and vibe coders. Read linearly top-to-bottom, then use as a reference.
> Level: engineering intern. Depth: concepts + intuition, not implementation.

---

## How to use this guide

- **First pass**: Read each section in order. Don't try to memorize — just build intuition.
- **Working reference**: Cmd+F the concept you need when it comes up in a project or conversation.
- **Go deeper**: Each section has links to source material when you want more.

---

## Section 1: Foundations

These are the vocabulary words that come up in almost every system design conversation. If you understand these, you can follow most engineering discussions.

### Scalability
A scalable system can handle growth — more users, more data, more requests — without being rewritten from scratch.

- **Vertical scaling**: Upgrade the machine (bigger CPU, more RAM). Simple but has a ceiling.
- **Horizontal scaling**: Add more machines. Harder to set up, but no ceiling.
- Vibe coding relevance: When you deploy an app that suddenly gets traffic, you'll hear "we need to scale this." This is what that means.

### Availability vs Reliability
- **Availability**: Is the system up right now? Measured as a percentage (99.9% = ~9 hours of downtime per year).
- **Reliability**: Does the system do the right thing consistently? A system can be up but return wrong data — that's available but unreliable.
- **Fault tolerance**: The system keeps working even when components fail. Achieved through redundancy — having backups ready.

### Latency vs Throughput
- **Latency**: How long one request takes. You feel this as "page load time."
- **Throughput**: How many requests the system handles per second. You feel this as "the app stopped working when everyone tried to use it."
- These often trade off: optimizing for one can hurt the other.

### CAP Theorem (simplified)
In a distributed system (multiple computers), when the network has a problem, you must choose:
- Stay **available** (respond even if data might be stale), or
- Stay **consistent** (refuse to respond until you can guarantee fresh data)

You can't always have both. Knowing this helps you understand why different databases make different promises.

> **Deep dive**: [CAP Theorem — System Design Primer](https://github.com/donnemartin/system-design-primer#cap-theorem)

---

## Section 2: Data & Storage

Understanding how data is stored and retrieved is core to understanding why systems are built the way they are.

### SQL vs NoSQL

**SQL (Relational databases)**
- Data lives in tables with rows and columns, like a spreadsheet
- Strict schema — you define the shape of data upfront
- Great for: structured data, relationships between entities, transactions that need to be 100% reliable
- Examples: PostgreSQL, MySQL, SQLite

**NoSQL**
- Flexible structure — documents, key-value pairs, graphs, etc.
- Trade strict consistency for speed and flexibility
- Great for: high-volume reads/writes, unstructured or evolving data, caching
- Examples: MongoDB (documents), Redis (key-value), DynamoDB (key-value)

**When to use which**: Start with SQL. Only reach for NoSQL when you have a specific reason (e.g., you need extreme speed for a cache, or your data has no fixed structure).

> **Deep dive**: [SQL vs NoSQL — Awesome System Design Resources](https://github.com/ashishps1/awesome-system-design-resources#%EF%B8%8F-database-fundamentals)

### ACID Transactions
When a database operation touches multiple things (e.g., transfer money from A to B), ACID guarantees all-or-nothing:
- **Atomic**: Either all steps succeed or none do
- **Consistent**: Data is always in a valid state
- **Isolated**: Concurrent transactions don't interfere with each other
- **Durable**: Once committed, data survives crashes

### Indexing
Without an index, a database scans every row to find what you want. With an index, it goes straight to it — like a book's index vs. reading every page. Indexes speed up reads but slow down writes (they need updating). Add indexes on columns you frequently search or sort by.

### Caching
Store the result of expensive operations in fast memory (RAM) so you don't recompute them every time.

- **What gets cached**: API responses, database query results, rendered HTML, user sessions
- **Cache hit**: Data found in cache — fast
- **Cache miss**: Not in cache, must go to the database — slow
- **TTL (Time to Live)**: How long cached data is considered fresh before it expires
- **Eviction policies**: When the cache is full, what gets removed? LRU (Least Recently Used) is most common.

**Caching layers**:
1. Browser cache (your computer)
2. CDN (global edge servers)
3. Application cache (Redis, in front of your DB)
4. Database query cache

> **Deep dive**: [Caching — Awesome System Design Resources](https://github.com/ashishps1/awesome-system-design-resources#%EF%B8%8F-caching-fundamentals)

### CDN (Content Delivery Network)
Static assets (images, CSS, JavaScript files) are served from servers geographically close to the user. Instead of everyone downloading your logo from a server in Virginia, someone in Tokyo gets it from a Tokyo server. Faster load times, less load on your origin server.

---

## Section 3: APIs & Communication

APIs are the connective tissue of modern software. As a vibe coder, you're mostly a consumer of APIs — but understanding how they work makes you a better one.

### What is an API?
An Application Programming Interface defines how two pieces of software talk to each other. It's a contract: "send me this, and I'll send you back that."

### REST APIs
The most common style. Key ideas:
- **Stateless**: Each request contains all the info needed; the server doesn't remember previous requests
- **HTTP verbs**: GET (read), POST (create), PUT/PATCH (update), DELETE (remove)
- **Resources**: URLs represent things (`/users/123`), not actions (`/getUser`)
- **JSON**: Almost always the data format

### Idempotency
If you call the same operation multiple times, the result is the same as calling it once.

- `GET /users/123` is idempotent — you can call it 100 times, same result
- `POST /orders` is NOT idempotent — each call creates a new order
- `DELETE /users/123` is idempotent — deleting an already-deleted thing leaves it deleted

**Why it matters for vibe coding**: When retrying failed API calls (network errors, timeouts), only retry idempotent operations. Otherwise you create duplicates. Many payment APIs require an `idempotency_key` exactly for this reason.

> **Deep dive**: [Idempotency — Awesome System Design Resources](https://github.com/ashishps1/awesome-system-design-resources#%EF%B8%8F-api-fundamentals)

### Rate Limiting
APIs cap how many requests you can make per time window (e.g., 100 requests/minute). Exceeding this returns a `429 Too Many Requests` error. This prevents abuse and keeps the system stable for all users. Respect rate limits in code — add delays or back-off logic when you hit them.

### Load Balancing
When traffic arrives, a load balancer distributes it across multiple servers so no single one is overwhelmed. You don't interact with it directly, but it's why apps stay up under load.

### Webhooks vs Polling
- **Polling**: You ask "any updates?" on a loop. Wasteful but simple.
- **Webhooks**: You register a URL, and the service calls you when something happens. Efficient but requires your server to be reachable.

### WebSockets
HTTP is one-shot (request → response). WebSockets keep a connection open for real-time two-way communication — used in chat apps, live dashboards, multiplayer games.

> **Deep dive**: [Networking & API Concepts — System Design 101](https://github.com/ByteByteGoHq/system-design-101)

---

## Section 4: Design Principles

These are the principles that separate well-built software from messy software. As a vibe coder, understanding these helps you evaluate AI-generated code and ask better questions.

### Modularity
Break the system into small, independent pieces (modules) that each do one thing. Benefits:
- Easier to understand (read one module at a time)
- Easier to change (swap one module without touching others)
- Easier to test (test each module in isolation)

### Separation of Concerns
Each part of the code handles one concern and doesn't bleed into others. A function that fetches data shouldn't also format it for display. Classic example: frontend (presentation) and backend (logic/data) are separate concerns.

### DRY — Don't Repeat Yourself
If you write the same logic in two places, they'll eventually diverge and cause bugs. Abstract it into one function/module. The opposite — copy-pasting code everywhere — is called WET (Write Everything Twice).

### Single Responsibility Principle
One function/class/module should have one job. If you have to use "and" to describe what something does, it probably has too many responsibilities.

### Loose Coupling
Components should interact through interfaces, not internal details. This means you can replace or update one component without breaking others. Tight coupling = fragile; loose coupling = flexible.

### Monolith vs Microservices

**Monolith**: All code in one deployable unit.
- Pros: Simple to develop and deploy early on
- Cons: Hard to scale specific parts; one bug can take down everything; large teams trip over each other

**Microservices**: App split into small, independently deployable services that communicate over APIs.
- Pros: Scale each service independently; teams work independently; isolated failures
- Cons: Complex to operate; more network calls; debugging across services is harder

**For vibe coding**: Start monolith. Consider microservices when you have distinct components with very different scaling needs, or distinct teams owning different parts.

> **Deep dive**: [Architectural Patterns — Awesome System Design Resources](https://github.com/ashishps1/awesome-system-design-resources#-architectural-patterns)

---

## Section 5: Dev Practices

The workflow around writing code — not just the code itself. These practices exist because software is written, changed, and maintained by teams over time.

### Version Control (Git)
Track every change to every file over time. Benefits:
- Roll back to any previous state
- See who changed what and why (via commit messages)
- Multiple people work in parallel without overwriting each other (via branches)

Key concepts:
- **Commit**: A snapshot of changes with a message explaining why
- **Branch**: A parallel line of work that can be merged back later
- **Pull Request (PR)**: Proposing changes from your branch to the main branch, with a review step

### TDD — Test-Driven Development
Write the test *before* writing the code.

1. Write a test that describes the behavior you want (it fails — red)
2. Write the minimum code to make the test pass (green)
3. Refactor the code without breaking the test

**Why it matters**: Forces you to think about what the code should do before how. Results in better-designed, more testable code. Tests document behavior.

**Types of tests**:
- **Unit test**: Tests one function in isolation
- **Integration test**: Tests that multiple components work together correctly
- **End-to-end (E2E) test**: Tests the full user flow through the actual app

> **Deep dive**: [Test-Driven Development overview — System Design 101 DevOps section](https://github.com/ByteByteGoHq/system-design-101)

### CI/CD — Continuous Integration / Continuous Delivery
- **CI**: Every time someone pushes code, automated tests run. Catches broken code before it merges.
- **CD**: After tests pass, code is automatically deployed. No manual "release day" — small changes ship constantly.

Benefits: Catch bugs early when they're small, deploy confidently, reduce the risk of any single release.

### Code Review
Before code merges to the main branch, at least one other person reads it. Catches bugs, spreads knowledge, enforces standards. When using AI-generated code: treat it as unreviewed code and review it yourself.

### Observability (Logging, Metrics, Tracing)
You can't fix what you can't see. Observability gives you visibility into a running system:
- **Logging**: Record of what happened ("user 123 logged in at 3pm")
- **Metrics**: Aggregated numbers over time (requests/sec, error rate, CPU usage)
- **Tracing**: Follow a single request as it moves through multiple services

> **Deep dive**: [Engineering blogs on observability — System Design Primer](https://github.com/donnemartin/system-design-primer#company-engineering-and-long-form-posts)

### Semantic Versioning
Version numbers follow `MAJOR.MINOR.PATCH`:
- `PATCH` (1.0.1): Bug fix, backwards compatible
- `MINOR` (1.1.0): New feature, backwards compatible
- `MAJOR` (2.0.0): Breaking change — existing code may not work

When a library you depend on releases a `MAJOR` version bump, expect to need changes.

---

## Section 6: ML Systems Lite

What a vibe coder needs to know when building with AI/ML APIs.

### The Mental Model
You're almost never training models — you're consuming them via API. Think of a model like a very smart function:

```
input (text, image, data) → [Model API] → output (text, classification, embedding)
```

Your job is to shape the input well and handle the output correctly.

### Prompt Engineering
The practice of crafting inputs to get reliable outputs from LLMs.

Key principles:
- **Be specific**: Vague prompts produce vague outputs
- **Provide examples**: Show the format you want (few-shot prompting)
- **Set context/role**: "You are a helpful assistant that..." shapes behavior
- **Constrain output format**: "Respond in JSON with keys: title, summary, tags"
- **Iterate**: Treat prompts like code — version them, test them, improve them

### Context Window
The max amount of text an LLM can process at once (input + output combined). If your input + conversation history exceeds this, early messages get dropped. Design around this: summarize long conversations, chunk large documents.

### RAG — Retrieval-Augmented Generation
Instead of asking an LLM to "know" everything, you:
1. Store your knowledge base as searchable embeddings
2. At query time, retrieve the most relevant chunks
3. Include those chunks in the prompt as context

This lets LLMs answer questions about your specific data without retraining. Used in: customer support bots, document Q&A, code assistants.

### Embeddings
A way to represent text (or images) as a list of numbers that captures meaning. Similar concepts end up with similar numbers, making search and grouping possible. You don't need to understand the math — just know that they enable semantic search ("find things that mean the same thing, not just the same words").

### Latency vs Accuracy Tradeoff
- Larger models = more accurate, slower, more expensive
- Smaller models = faster, cheaper, less accurate

Match model to use case: don't use GPT-4 to classify whether something is spam; don't use a tiny fast model for nuanced legal document review.

### Streaming
LLMs generate one token at a time. Streaming returns tokens as they're generated rather than waiting for the full response. Use streaming for chat interfaces — it feels much faster and more responsive to the user even though total generation time is the same.

### Data Quality
"Garbage in, garbage out." For any ML system:
- Bad training data → bad model
- Bad input at inference time → bad output
- Validate and clean data before it touches any model

> **Deep dive**: [ML Systems Design — Chip Huyen](https://github.com/chiphuyen/machine-learning-systems-design) · [AI section — System Design 101](https://github.com/ByteByteGoHq/system-design-101)

---

## What to Read Next

Once you're comfortable with these concepts, these are good next-depth resources:

| Resource | Best for |
|---|---|
| [System Design Primer](https://github.com/donnemartin/system-design-primer) | Comprehensive deep dive with diagrams |
| [System Design 101](https://github.com/ByteByteGoHq/system-design-101) | Visual explanations, real-world examples |
| [Awesome System Design Resources](https://github.com/ashishps1/awesome-system-design-resources) | Curated links by topic — go deeper on any section |
| [Awesome Scalability](https://github.com/binhnguyennus/awesome-scalability) | Real-world scaling patterns from major companies |
| [ML Systems Design](https://github.com/chiphuyen/machine-learning-systems-design) | If you want to go deeper on ML systems |

---

*Consolidated from: [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) · [ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101) · [karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design) · [ashishps1/awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources) · [checkcheckzz/system-design-interview](https://github.com/checkcheckzz/system-design-interview) · [systemdesign42/system-design-academy](https://github.com/systemdesign42/system-design-academy) · [InterviewReady/system-design-resources](https://github.com/InterviewReady/system-design-resources) · [chiphuyen/machine-learning-systems-design](https://github.com/chiphuyen/machine-learning-systems-design) · [binhnguyennus/awesome-scalability](https://github.com/binhnguyennus/awesome-scalability)*
