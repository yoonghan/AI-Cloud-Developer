# Practice Questions: Storage (Cosmos DB, PostgreSQL, Redis)

This domain carries the **highest exam weight (25–30%)**. Expect scenario questions about RU and indexing, vector search, the change feed, pgvector indexes, connection pooling, and Redis caching and vector indexes.

---

## Cosmos DB for NoSQL

### Q1. Consistency for chat history
A RAG chatbot stores each user's conversation in Cosmos DB (single write region, two read regions). A user must **always see their own latest message**. Other users may see slightly stale data. You want the **lowest RU cost and latency** that meets this. Which consistency level?

- A. Strong  B. Bounded staleness  C. **Session**  D. Eventual

??? success "Answer"
    **C.** Session gives read-your-own-writes per client session at a normal RU cost. Strong and Bounded staleness cost about **2×** for reads. Eventual doesn't guarantee read-your-writes.

### Q2. ORDER BY fails
`SELECT * FROM c WHERE c.tenantId = @t ORDER BY c.category ASC, c.createdAt DESC` returns an error saying the order-by query doesn't have a corresponding composite index. What should you add?

- A. A spatial index
- B. A **composite index** on `(/category ASC, /createdAt DESC)`
- C. A range index on `/createdAt`
- D. Set the indexing mode to `none`

??? success "Answer"
    **B.** ORDER BY on **multiple properties** requires a composite index with matching paths and directions (or the exact reverse).

### Q3. Expensive writes
A container ingests 5,000 documents per second. Queries only ever filter on `/tenantId` and `/status`. Writes consume too many RUs. What's the best change?

- A. Switch to Strong consistency
- B. Indexing policy: exclude `/*`, include only `/tenantId/?` and `/status/?`
- C. Add a composite index on all properties
- D. Disable the change feed

??? success "Answer"
    **B.** By default, every property is indexed, so every write pays for it. Index only what you query.

### Q4. Vector index choice
You'll store **3 million** product embeddings (1,536 dimensions) and need fast approximate search with high recall at the lowest RU cost. Which vector index type?

- A. `flat`  B. `quantizedFlat`  C. **`diskANN`**  D. Range index on `/embedding/*`

??? success "Answer"
    **C.** DiskANN suits large datasets (millions of vectors). `flat` is limited to **505 dimensions**, and `quantizedFlat` is recommended up to about 50,000 vectors per physical partition.

### Q5. Vector policy mistakes (choose TWO)
Which statements are **true** about a container's vector configuration?

- A. The vector embedding policy (path, dimensions, distance function) can be changed at any time
- B. You should **exclude** the vector path (`/embedding/*`) from the regular included paths
- C. The account must have the NoSQL vector search capability enabled
- D. The `flat` index supports 4,096 dimensions

??? success "Answer"
    **B, C.** The embedding policy is fixed when the container is created (A is false). `flat` supports up to 505 dimensions (D is false).

### Q6. Correct vector query
You need the **5 most similar** documents to `@q` (cosine). Which query is correct?

- A. `SELECT c.id FROM c WHERE VectorDistance(c.embedding, @q) > 0.8`
- B. `SELECT TOP 5 c.id, VectorDistance(c.embedding, @q) AS score FROM c ORDER BY VectorDistance(c.embedding, @q)`
- C. `SELECT TOP 5 c.id FROM c ORDER BY c.score DESC`
- D. `SELECT TOP 5 c.id, VectorDistance(c.embedding, @q) AS score FROM c ORDER BY score`

??? success "Answer"
    **B.** `ORDER BY VectorDistance(...)` (no ASC/DESC needed) returns the most similar first. Combine it with `TOP`. A returns an unbounded set without the index ordering. D: you can't ORDER BY a SELECT alias in Cosmos SQL.

### Q7. Hybrid search
Users search with natural language **and** exact product codes. You want one ranked list combining vector similarity (weighted 2×) and keyword relevance. Which clause?

- A. `ORDER BY VectorDistance(...) , FullTextScore(...)`
- B. `ORDER BY RANK RRF(VectorDistance(c.embedding, @v), FullTextScore(c.content, @term), [2, 1])`
- C. `WHERE CONTAINS(c.content, @term) ORDER BY VectorDistance(...)`
- D. Two queries merged in application code only

??? success "Answer"
    **B.** Reciprocal Rank Fusion merges the rankings, and the weights array follows the order of the scoring functions. It requires a full-text index and policy on `/content`.

### Q8. Change feed processor (choose THREE)
You'll run a change feed processor on **three** container instances to generate embeddings for new or updated documents. Which are required?

- A. A **lease container**
- B. A **unique instance name** for each compute instance
- C. The **same processor name** on all three instances
- D. A different lease container per instance
- E. Strong consistency on the monitored container

??? success "Answer"
    **A, B, C.** The instances share one lease container and one processor name, so leases (feed ranges) are spread across them. A different processor name would make each instance process **every** change independently.

### Q9. Deletes missing
Your change feed handler removes deleted documents from a search index, but deletions never arrive. Using the default change feed mode, what should you do?

- A. Enable the all-versions-and-deletes mode on a periodic-backup account
- B. Use a **soft delete** flag (`isDeleted=true`) and a **TTL**, and handle the flag in the processor
- C. Use the pull model instead
- D. Raise the lease container's RU

??? success "Answer"
    **B.** Latest-version mode doesn't emit deletes. All-versions-and-deletes would work, but it requires **continuous** backup (A says periodic, so it's wrong).

### Q10. Partition key for multi-tenant RAG
A SaaS app stores document chunks for 2,000 tenants. Most queries filter by tenant and then by document. A few tenants hold more than 50 GB of data. Best partition key?

- A. `/category`
- B. `/id`
- C. **Hierarchical partition key** `/tenantId` → `/documentId`
- D. `/createdDate`

??? success "Answer"
    **C.** `/tenantId` alone would hit the **20 GB logical partition limit** for big tenants. Hierarchical keys keep tenant-scoped queries targeted and spread the large tenants out.

### Q11. 403 with Contributor
An app's managed identity has **Contributor** on the Cosmos DB account, but reading items with Entra ID returns 403. What should you assign?

- A. Owner
- B. **Cosmos DB Built-in Data Contributor** (or Data Reader) through `az cosmosdb sql role assignment create`
- C. DocumentDB Account Contributor
- D. Reader

??? success "Answer"
    **B.** Data-plane access uses Cosmos DB's own SQL RBAC. Control-plane roles can't read data with Entra tokens.

### Q12. Slow SDK
Latency is high and connection errors appear under load. The code creates `new CosmosClient(...)` inside every HTTP request handler. Fix?

- A. Switch to Eventual consistency
- B. Use a **single (singleton) CosmosClient** for the app's lifetime
- C. Increase RU/s
- D. Disable indexing

??? success "Answer"
    **B.** The client is thread-safe and caches connections and metadata. Create it once.

---

## Azure Database for PostgreSQL

### Q13. Extension not allowed
`CREATE EXTENSION vector;` fails with *"extension vector is not allow-listed"*. What do you do first?

- A. Restart the server
- B. Add `vector` to the **`azure.extensions`** server parameter
- C. Upgrade to Memory Optimized
- D. `CREATE EXTENSION pgvector;`

??? success "Answer"
    **B.** Allow-list the extension in `azure.extensions`, then run `CREATE EXTENSION` per database. The SQL name is `vector`.

### Q14. 3,072-dimension embeddings
`CREATE INDEX ... USING hnsw (embedding vector_cosine_ops)` fails on a `vector(3072)` column (`text-embedding-3-large`). Which change lets you index it with the least loss of quality?

- A. Use IVFFlat instead
- B. Store or index as **`halfvec(3072)`** with `halfvec_cosine_ops`
- C. Use `sparsevec`
- D. Increase `maintenance_work_mem`

??? success "Answer"
    **B.** HNSW and IVFFlat on `vector` support up to **2,000** dimensions; on `halfvec` up to **4,000**. IVFFlat has the same 2,000 limit. `halfvec` also halves memory use.

### Q15. Index ignored
The index is `USING hnsw (embedding vector_cosine_ops)`. The query is `ORDER BY embedding <-> $1 LIMIT 10`, and EXPLAIN shows **Seq Scan**. Why?

- A. The table has too many rows
- B. The operator `<->` (L2) doesn't match the operator class (cosine needs `<=>`)
- C. HNSW needs `ivfflat.probes`
- D. LIMIT disables indexes

??? success "Answer"
    **B.** The operator must match the index's operator class: `<=>` for cosine, `<->` for L2, `<#>` for inner product.

### Q16. Too many connections
A Functions app scales to 80 instances and PostgreSQL returns *"remaining connection slots are reserved"*. The server is **General Purpose**. What's the best fix with minimal code change?

- A. Increase `max_connections` to 10,000
- B. Enable built-in **PgBouncer** and connect on port **6432**
- C. Move to the Burstable tier
- D. Use `sslmode=disable`

??? success "Answer"
    **B.** PgBouncer multiplexes many client connections onto a few server connections; the app only changes the port. Note: PgBouncer is **not available on Burstable**.

### Q17. Filtered search returns too few rows
`WHERE category = 'legal' ORDER BY embedding <=> $1 LIMIT 10` sometimes returns only 3 rows, though plenty of legal documents exist. What helps? (choose TWO)

- A. Increase `hnsw.ef_search`
- B. Enable iterative index scans (`SET hnsw.iterative_scan = relaxed_order`)
- C. Remove LIMIT
- D. Change the index to `vector_l2_ops`

??? success "Answer"
    **A, B.** An approximate index returns `ef_search` candidates first, and the filter is applied after that. A partial index per category is another option.

### Q18. IVFFlat or HNSW?
The table starts **empty**, gets documents continuously, and needs the best recall/latency. Memory is not a concern. Which index?

- A. IVFFlat with lists=100
- B. **HNSW**
- C. No index
- D. B-tree on the embedding

??? success "Answer"
    **B.** IVFFlat needs data at build time (centroids) and degrades as data changes. HNSW works on empty tables and handles inserts.

### Q19. Entra token failures
The app gets a token once at startup and uses it as the password. After about an hour, *new* connections from the pool fail, while existing ones keep working. Fix?

- A. Increase the token lifetime in Entra ID
- B. Fetch a **fresh token for each new physical connection** (password callback / connection factory)
- C. Switch to `sslmode=verify-full`
- D. Disable connection pooling

??? success "Answer"
    **B.** Tokens expire (about 1 hour). PostgreSQL only checks the password when a connection opens.

### Q20. Sizing for vectors
10 million 1,536-dimension vectors with an HNSW index must answer in under 50 ms. Queries are slow, and `EXPLAIN (ANALYZE, BUFFERS)` shows mostly `shared read`. What should you change?

- A. Scale to **Memory Optimized** (more RAM, so the index fits in memory)
- B. Switch to Burstable
- C. Add read replicas only
- D. Lower `max_connections`

??? success "Answer"
    **A.** HNSW must sit in memory, and `shared read` means it's coming from disk. `halfvec` or DiskANN can also reduce the memory footprint.

---

## Azure Managed Redis

### Q21. Which Redis for vector search?
You need a semantic cache with **vector similarity search** in Redis. Which offering?

- A. Azure Cache for Redis Basic
- B. Azure Cache for Redis Standard
- C. **Azure Managed Redis** with the RediSearch module
- D. Azure Cache for Redis Premium with clustering

??? success "Answer"
    **C.** Vector search needs **RediSearch**, which is available in Azure Managed Redis (selected at creation). Basic, Standard and Premium don't include it.

### Q22. Documents not indexed
You created `FT.CREATE idx ON HASH PREFIX 1 doc: SCHEMA embedding VECTOR HNSW 6 TYPE FLOAT32 DIM 1536 DISTANCE_METRIC COSINE`. You store embeddings from `text-embedding-3-large` (3,072 dims). KNN queries return nothing. Why?

- A. HNSW needs DIALECT 1
- B. The vector size doesn't match `DIM`, so the documents fail indexing (check `FT.INFO` → `hash_indexing_failures`)
- C. Hashes can't store vectors
- D. The prefix must be `doc:*`

??? success "Answer"
    **B.** `DIM` must equal the model's output dimensions. Mismatched documents are silently skipped.

### Q23. Atomic set with expiry
You cache LLM answers for 5 minutes. Which command sets the value **and** TTL atomically?

- A. `SET k v` then `EXPIRE k 300`
- B. `SET k v EX 300`
- C. `PERSIST k`
- D. `EXPIREAT k 300`

??? success "Answer"
    **B.** It's one atomic command. With A, a crash between the two calls leaves a key with no TTL. Also remember that a plain `SET` later **removes** the TTL.

### Q24. Invalidate on source change
Product data lives in Cosmos DB and is cached in Redis under `product:{id}`. Prices must update in the cache within seconds of a change in Cosmos DB. What's the best design?

- A. A TTL of 24 hours
- B. A Cosmos DB **change feed**–triggered function that `DEL`s (or updates) `product:{id}`
- C. `FLUSHALL` every minute
- D. Redis pub/sub from the client

??? success "Answer"
    **B.** Event-driven invalidation. A short TTL is a fallback, but it doesn't meet "within seconds" cheaply. `FLUSHALL` destroys the whole cache.

### Q25. OOM errors
`maxmemory-policy` is `volatile-lru`, and your app writes keys **without TTLs**. When memory fills, writes fail with OOM. Fix?

- A. Change to `allkeys-lru` (or give keys TTLs)
- B. Change to `noeviction`
- C. Enable AOF
- D. Increase `lfu-log-factor`

??? success "Answer"
    **A.** `volatile-*` policies only evict keys that have a TTL. With none, it behaves like `noeviction`.

### Q26. Cache stampede
A hot key expires and 2,000 concurrent requests hit PostgreSQL at the same moment. Which techniques help? (choose TWO)

- A. A lock with `SET lock:k 1 NX EX 10` so only one request rebuilds
- B. Random **TTL jitter**
- C. Use `KEYS *` to find expiring keys
- D. Turn off persistence

??? success "Answer"
    **A, B.** Also consider early (background) refresh. `KEYS` blocks the server, so use `SCAN`.

### Q27. Entra connection to Azure Managed Redis
Your container app connects to Azure Managed Redis with its managed identity. Which settings are correct? (choose TWO)

- A. Port **10000** with TLS
- B. Username = the managed identity's **object (principal) ID**, password = an Entra token for `https://redis.azure.com/.default`
- C. Port 6379 without TLS
- D. Password = the primary access key, username = `default`

??? success "Answer"
    **A, B.** Use the Entra helper libraries so the token is refreshed automatically. D is key-based auth, not identity.
