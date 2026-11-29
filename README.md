# Shivam Agarwal

**Staff Software Engineer & Distributed Systems Architect** | Bengaluru, India  
10+ Years Experience | Chief Engineer (Lead Architect) @ Samsung R&D | M.Tech. Data Science, IISc Bengaluru

---

### Featured Open-Source Engineering & Benchmarks

#### 1. [Java 21 + PostgreSQL Batching & Recursive CTE Benchmark](https://github.com/sinkoooo/java21-postgres-batch-benchmark)
Reproducible Spring Boot 3.5 + Java 21 benchmark exposing why naive JPA `GenerationType.IDENTITY` and lazy entity graphs collapse under write/read scale—and how Hi/Lo sequence chunking, `JdbcTemplate` batching, `WITH RECURSIVE` CTEs, and `Semaphore`-bounded **Virtual Threads** solve it.
* **Tree Write (6,000 rows):** `2,986 ms` (`6,000` SQL) $\rightarrow$ **`207 ms` (`21` SQL)** — **14.43x faster / 285.71x fewer SQL statements**
* **4-Tier Tree Read (1,500 nodes):** `1,194 ms` (`3,001` SQL) $\rightarrow$ **`212 ms` (`1` SQL)** — **5.63x faster / 3,001x fewer SQL statements**
* **Bounded Concurrency:** `24` concurrent Virtual Thread tree writes behind a `12`-permit bulkhead protecting a `16`-connection HikariCP pool (`1,959 ms` total, `p95 = 502 ms`)

#### 2. [Air-Gapped Private MCP & Hybrid RAG Service](https://github.com/sinkoooo/private-mcp-rag-service)
Zero-egress enterprise semantic search microservice built for regulated VPC/on-premise environments, fusing **Dense Embeddings + BM25 via Reciprocal Rank Fusion (`RRF`)** and exposing **MCP JSON-RPC 2.0**, **FastAPI REST**, and **Proto3 gRPC** behind a strict **Kubernetes `NetworkPolicy`**.
* **Retrieval Precision (CPU-Only, 200 specs / 600 chunks):** **100.0% Top-1 & Recall@5** (up from 98.0% Dense-only)
* **Latency:** `p50 = 90.35 ms` | **`p95 = 100.98 ms`** | `p99 = 124.44 ms`

---

### Core Stack
`Java 21` • `Spring Boot` • `PostgreSQL` • `Apache Kafka` • `Redis` • `gRPC` • `REST` • `NETCONF / YANG` • `ChromaDB` • `MCP` • `Docker` • `Kubernetes` • `Helm` • `Wireshark / pcap`

---

### Consulting, Advisory & Links
Available selectively on flexible **EU & US East overlap hours** for Spring Boot / PostgreSQL bottleneck rescues, Kafka/Redis concurrency audits, and air-gapped RAG architectures.
* **LinkedIn:** [linkedin.com/in/shivam681992](https://linkedin.com/in/shivam681992)
* **15-Min B2B Discovery (Calendly):** [calendly.com/shivam681992/15-min-architecture-performance-audit-discovery](https://calendly.com/shivam681992/15-min-architecture-performance-audit-discovery)
* **1:1 Mocks, Priority DM & Runbooks (Topmate):** [topmate.io/shivam681992](https://topmate.io/shivam681992/)
* **Email:** `shivam681992@gmail.com`
