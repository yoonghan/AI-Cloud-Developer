# Cosmos DB

!!! tip "Exam objectives (Cosmos DB for NoSQL)"
    1. Connect by using the SDK and run queries
    2. Optimize query performance and RU consumption by using indexing policies and consistency levels
    3. Store and retrieve embeddings and execute vector similarity search
    4. Implement a **change feed processor**

## Resource model & connecting with the SDK
1. Hierarchy: **Account → Database → Container → Item**. Throughput (RU/s) can be set on the database (shared by its containers) or on a container (dedicated).
2. Create **one `CosmosClient` per application** (singleton) and reuse it. Creating a client per request wastes connections and metadata calls, a classic performance trap.
3. Authenticate with **Microsoft Entra ID** (recommended) or the account **keys**. Data-plane access uses Cosmos DB's *own* SQL role system, not normal Azure RBAC:
    - **Cosmos DB Built-in Data Reader** / **Cosmos DB Built-in Data Contributor**
    - Assigned with `az cosmosdb sql role assignment create ...` (not `az role assignment create`).
    - Control-plane roles (e.g. *DocumentDB Account Contributor*, *Cosmos DB Operator*) manage the account but **can't read data** with Entra ID.
    - You can disable keys entirely: `disableLocalAuth: true`.
4. Connection modes: **Gateway** (HTTPS 443, simplest, firewall-friendly, default for Python/JS) and **Direct** (TCP to replicas, lower latency, .NET/Java default).
5. Set **preferred regions** on the client for multi-region accounts, so reads go to the closest region.

```python
from azure.cosmos import CosmosClient, PartitionKey
from azure.identity import DefaultAzureCredential

client = CosmosClient(url="https://myaccount.documents.azure.com:443/", credential=DefaultAzureCredential())
db = client.get_database_client("ragdb")
container = db.get_container_client("documents")

# Point read: cheapest operation (~1 RU for a 1 KB item). Needs id AND partition key.
item = container.read_item(item="doc-1", partition_key="legal")

# Upsert = insert or replace
container.upsert_item({"id": "doc-1", "category": "legal", "title": "NDA"})

# Parameterized query (avoid string concatenation). Single-partition when you filter on the PK.
items = container.query_items(
    query="SELECT c.id, c.title FROM c WHERE c.category = @cat",
    parameters=[{"name": "@cat", "value": "legal"}],
    partition_key="legal",
)
```

## Request Units (RU) & throughput
1. Every operation costs RUs. A **point read** of a 1 KB item costs about **1 RU**, and a 1 KB write costs about **5 RUs**. Queries cost more. Check `x-ms-request-charge` in response headers.
2. Throughput modes:
    - **Provisioned (manual)**: fixed RU/s, billed hourly.
    - **Autoscale**: you set a max RU/s, and it scales between **10% and 100% of max** instantly. Good for spiky workloads.
    - **Serverless**: pay per RU consumed, no provisioning. Single region only, good for dev/test or low, intermittent traffic.
3. Exceeding provisioned RU/s returns **HTTP 429 (Request rate too large)** with an `x-ms-retry-after-ms` header. The SDK retries automatically (by default up to 9 times). Persistent 429s mean you need more RU/s or a better partition key (hot partition).
4. Things that **reduce RU**: point reads instead of queries, smaller items, excluding unused paths from indexing, filtering on the partition key, weaker consistency (Session/Eventual instead of Strong/Bounded), and projecting only needed fields.

## Partitioning
1. Each item belongs to a **logical partition** (same partition key value). A logical partition holds up to **20 GB**. Physical partitions (up to 50 GB, 10,000 RU/s each) are managed by Azure.
2. A good partition key has **high cardinality**, spreads requests evenly (no **hot partition**), and is used in most query filters. Examples: `/userId`, `/tenantId`. Bad: `/country`, `/status`, a date.
3. The partition key **cannot be changed** after the container is created. You have to migrate data to a new container.
4. **Hierarchical partition keys** (up to 3 levels, e.g. `/tenantId`, `/userId`, `/sessionId`) avoid the 20 GB limit for big tenants while keeping queries targeted.
5. **Synthetic key**: concatenate fields (e.g. `"tenant1-2026-12"`) when no single field works.
6. Queries without the partition key fan out across all partitions (**cross-partition query**), which costs more RUs.

## Index types
1. **Composite**: 
    - The maximum number of composite indexes in Azure Cosmos DB is 2,000.
    - Cannot use wildcard of ? or *
2. **Range Index**
    - like hash with >= capabilities
3. **Spatial Index**
    - using functions like ST_DISTANCE, ST_WITHIN, and ST_INTERSECTS
    - Cannot use wildcard of ? or *
4. **Vector Index**
    - see later, vector search must be enabled on the account first (`--capabilities EnableNoSQLVectorSearch`). After that, the vector policy of a container is fixed when the container is created.
    - Cannot use wildcard of ? or *
    - Vector dimensions up to **4,096** for `quantizedFlat` / `diskANN`. The `flat` index is limited to **505** dimensions.
    - The vector embedding policy (path, dimensions, data type, and distance function) is set at container creation time and cannot be changed afterward. 
5. **Hash**
    - only for exact search (legacy: today the Range index covers equality too)
6. **Composite** indexes are needed for `ORDER BY` on **multiple properties** (e.g. `ORDER BY c.category ASC, c.date DESC`). Without one, the query fails. They also speed up filters combined with ORDER BY. The order of paths and the ASC/DESC directions must match the query (or be its exact reverse).

## Indexing Mode
1. Consistent / None
2. Note: Partition keys are not automatically indexed, except with default includedPaths(cause it's /*).
3. Default is /* for includePaths which is RU consuming.
4. Default policy indexes **every property**, which makes queries flexible but **writes more expensive**. For write-heavy workloads, switch to "exclude `/*`, include only the paths you filter or sort on".
5. Always **exclude large vector paths** (`/embedding/*`) from the regular index. They are served by the vector index, and indexing every array element wastes RUs and storage.
6. `none` mode = no indexing, effectively a key-value store (point reads only). Good for bulk import, then switch back.
7. Changing the indexing policy triggers a background **index transformation**. You can check progress via the `x-ms-documentdb-collection-index-transformation-progress` header.

## Consistency 
1. Strong (synchronous) -> Bounded Staleness (need agreement to K versions or T seconds) -> Session (need header) -> Consistent Prefix(Guaranteed) -> Eventual (fastest).
2. Strong and Bounded Staleness take 2 RUs for read. It's used for geo-replication.
3. Remember client can lower consistency. I.e. server is strong, client can choose session.
4. Probabilistically Bounded Staleness (PBS) metrics show how often reads with eventual consistency actually return the latest data. This metric helps validate whether weaker consistency levels meet your application requirements.
5. Multi-write does not support strong. Logically not required.
6. **Session is the default**, and the most used: read-your-own-writes within a session (via the session token).
7. Client can only **relax** (weaken) consistency per request or client, never strengthen it beyond the account default.

| Level | Guarantee | Typical exam scenario |
| --- | --- | --- |
| Strong | Always the latest committed write (linearizable) | Financial balances; no stale reads tolerated; higher latency & 2× read RU |
| Bounded staleness | Reads lag by at most K versions or T time | Multi-region app with a known acceptable lag |
| Session | Read-your-writes for the same client session | User profile, shopping cart, chat history (default) |
| Consistent prefix | Never see writes out of order (may lag) | Social feed, comments order matters |
| Eventual | No ordering guarantee, lowest cost/latency | Like counters, telemetry, non-critical counts |

## Vector data types

```json
    "vectorEmbeddingPolicy": {
        "vectorEmbeddings": [
            {
                "path": "/embedding",
                "dataType": "float32",
                "distanceFunction": "cosine",
                "dimensions": 1536
            }
        ]
    }
```

1. Distance function
    - **Cosine** similarity measures the angle between two vectors, making it ideal for comparing text embeddings where magnitude shouldn't affect similarity. Azure OpenAI embeddings are normalized, meaning cosine similarity works well for them. The VectorDistance function returns cosine similarity scores ranging from -1 (least similar) to +1 (most similar), with most practical results falling between 0 and 1. _Higher scores indicate greater similarity between the query and document vectors._
    - **Dot** product measures both angle and magnitude. For normalized vectors like those from Azure OpenAI, dot product results are mathematically identical to cosine similarity but can be slightly faster to compute. _Use dot product when your embeddings are guaranteed to be normalized and you want maximum query performance._
    - **Euclidean** distance measures the straight-line distance between two points in the vector space. Scores range from 0 (identical) to positive infinity (most different). _This function suits specialized use cases where both direction and magnitude matter, but it's less common for text embeddings._
2. Datatypes
    - The **float32** type provides full precision but consumes the most storage. Using **float16** reduces storage by 50 percent with minimal impact on search quality—for most AI applications, this precision reduction is imperceptible in search results.
    - **Float32**: provides the best balance of accuracy and simplicity.
3. Multi vector for different fields. E.g. "path": "/titleEmbedding" another for "path": "/contentEmbedding".

## Index policy

```javascript
indexing_policy = {
    "indexingMode": "consistent",
    "automatic": True,
    "includedPaths": [
        {"path": "/*"}
    ],
    "excludedPaths": [
        {"path": "/\"_etag\"/?"},
        {"path": "/embedding/*"}
    ],
    "vectorIndexes": [
        {"path": "/embedding", "type": "diskANN"}
    ]
}
```

1. Policy types:
    - **flat**: Stores vectors in the main index and performs exact brute-force search. Provides 100 percent recall but limits vectors to 505 dimensions. Best for small datasets or when exact results are required.
    - **quantizedFlat**: Compresses vectors before indexing for improved efficiency. Still performs brute-force search but with reduced latency and RU cost. Supports up to 4,096 dimensions and is recommended for datasets up to approximately 50,000 vectors per physical partition.
    - **diskANN**: Uses Microsoft Research's DiskANN algorithm for fast approximate search. Supports up to 4,096 dimensions and provides the best performance for large datasets with millions of vectors while maintaining high accuracy.
2. NOTE: The quantizedFlat and diskANN index types require at least 1,000 vectors before the index becomes effective. With fewer vectors, queries fall back to full scans, which might result in higher RU charges.
3. Useful for embedding [link](https://learn.microsoft.com/en-us/azure/search/cognitive-search-skill-azure-openai-embedding)

## Full text index
1. Just for fuzzy search text.
```
    "indexingPolicy": {
        "fullTextIndexes": [
            {"path": "/content"}
        ]
    },
    "fullTextPolicy": {
            "defaultLanguage": "en-US",
            "fullTextPaths": [
                {
                    "path": "/content",
                    "language": "en-US"
                }
            ]
    },
```

## The code

1. The VectorDistance function is the core mechanism for vector search in Azure Cosmos DB. It calculates the similarity between a document's embedding and a query vector based on the distance function configured in the container's vector policy. For cosine similarity, the function returns values where higher numbers indicate greater similarity. A document with a score of 0.9 is more similar to the query than one with a score of 0.5.
2. The function accepts the following parameters:
    - vector_expr_1: The document's embedding path (such as c.embedding)
    - vector_expr_2: The query vector (an array of numbers)
    - bool_expr: Optional boolean that forces brute-force search when set to true (default: false)
    - obj_expr: Optional JSON object with other options like distanceFunction and dataType
3. When you need 100 percent accurate results, you can force brute-force search by passing true.
4. If the vectors are not normalized, the dot product will not be mathematically equivalent to cosine similarity.
5. `ORDER BY VectorDistance(...)` with **no** ASC/DESC already returns the **most similar first** (for cosine and dot product the highest score, for Euclidean the lowest distance). Always combine it with `TOP N`.
6. The query vector must come from the **same embedding model** (and dimensions) as the stored vectors. Mixing models gives meaningless scores.

```python
# Create container with vector support
container = database.create_container(
    id="knowledge-base",
    partition_key=PartitionKey(path="/category"),
    indexing_policy=indexing_policy,
    vector_embedding_policy=vector_embedding_policy
)
```

```python
from openai import AzureOpenAI

# User's search query
query_text = "How do I fix WiFi connection problems?"

# Generate query embedding using the same model as documents
openai_client = AzureOpenAI(
    api_key=api_key,
    api_version="2024-02-01",
    azure_endpoint=endpoint
)

response = openai_client.embeddings.create(
    input=query_text,
    model="text-embedding-ada-002"
)
query_embedding = response.data[0].embedding

# Execute vector search
query = """
    SELECT TOP 10
        c.id,
        c.title,
        c.category,
        VectorDistance(c.embedding, @queryVector) AS SimilarityScore
    FROM c
    // WHERE VectorDistance(c.embedding, @queryVector) > 0.7
    ORDER BY VectorDistance(c.embedding, @queryVector)
"""

results = container.query_items(
    query=query,
    parameters=[{"name": "@queryVector", "value": query_embedding}],
    enable_cross_partition_query=True
)

for item in results:
    print(f"{item['title']} - Score: {item['SimilarityScore']:.4f}")
```

## Hybrid search (Lexical search and Semantic ranking)
1. [link](https://learn.microsoft.com/en-us/training/modules/implement-vector-search-azure-cosmos-db/4-combine-vector-metadata-filtering?pivots=text
)
2. Hybrid search combines the strengths of both keyword and vector search to provide the best possible search results. It uses a technique called **reranking** to combine the scores from both types of search.
3. Use RRF, Hybrid search combines vector similarity with full-text search scoring using the Reciprocal Rank Fusion (RRF) function.
    - RRF merges rankings from multiple scoring functions into a unified result set. Documents that rank highly in both vector and keyword searches appear at the top, while documents that excel in only one dimension still appear in results.
4. You can adjust how much influence each scoring component has on final rankings by providing weights to the RRF function. Weights are specified as an array of numbers in the order the scoring functions appear.
    - With weights of [2, 1], a document's vector similarity score contributes twice as much to its final rank as its keyword match score. Adjust weights based on your application's needs:
    - Higher vector weight: Prioritizes semantic understanding. Use when users describe problems in natural language.
    - Higher full-text weight: Prioritizes exact keyword matches. Use when users search for specific terms, codes, or names.
    - Equal weights: Balances both approaches. A good starting point for general-purpose search.
```javascript
SELECT TOP 10 *
FROM c
ORDER BY RANK RRF(
    VectorDistance(c.embedding, @queryVector), //Semantic
    FullTextScore(c.content, @searchTerm1, @searchTerm2),  //Lexical
    [2, 1] // 2 is more relevant in vector distance than fulltextscroe
)
```

## Change feed
!!! tip "Explicit exam objective: implement a change feed processor"

1. The change feed is a persistent, ordered log of **inserts and updates** per logical partition (ordered within a partition key, not globally).
2. Modes:
    - **Latest version** (default): you get the latest version of each changed item. **Deletes are NOT included.** Workaround: a soft-delete flag (`isDeleted: true`) plus a **TTL** so the item expires later.
    - **All versions and deletes**: includes intermediate versions and deletes. Requires **continuous backup**.
3. Ways to consume it:
    - **Push model, the Change Feed Processor (CFP)**: the SDK library manages leases, checkpoints, and load balancing across instances.
    - **Azure Functions Cosmos DB trigger**: CFP under the hood, the simplest option.
    - **Pull model**: you iterate the feed yourself with a `FeedIterator` and manage continuation tokens. Use it for full control (e.g. batch jobs). You can scope it to a partition key or feed range.
4. Change Feed Processor **four components**:
    - **Monitored container**: the data whose changes you read.
    - **Lease container**: stores state (leases and checkpoints) and coordinates multiple workers. Partition key must be **`/id`**.
    - **Compute instance (host)**: each instance has a unique **instance name**. Add instances to scale out; leases are spread among them automatically.
    - **Delegate**: your code that handles each batch of changes.
5. **Processor name** (`processorName` / `leaseCollectionPrefix` in Functions) identifies the deployment. Two *different* processors (e.g. "embedding-generator" and "search-sync") can share one lease container but must use different names. Each gets every change.
6. Start position: by default it starts from **now**. Configure `StartTime` or "from beginning" to process existing items. This only applies when no lease exists yet.
7. Delivery is **at least once**: if the delegate throws, the batch is retried, so make handlers **idempotent**.
8. A common AI pattern: an item is inserted or updated, the change feed fires, the handler calls the embedding model, and it **writes the embedding back** to the item. Watch out for an infinite loop: writing back triggers another change. Skip items whose content hash didn't change.

```csharp
// .NET example (exam samples are often .NET)
Container leaseContainer = client.GetContainer("ragdb", "leases");
ChangeFeedProcessor processor = client.GetContainer("ragdb", "documents")
    .GetChangeFeedProcessorBuilder<Document>(processorName: "embeddingGenerator", onChangesDelegate: HandleChangesAsync)
    .WithInstanceName("worker-1")
    .WithLeaseContainer(leaseContainer)
    .WithStartTime(DateTime.MinValue.ToUniversalTime()) // process from the beginning
    .Build();
await processor.StartAsync();
```

```python
# Azure Functions (Python v2) Cosmos DB trigger
@app.cosmos_db_trigger(arg_name="docs", database_name="ragdb", container_name="documents",
                       connection="CosmosDBConnection", lease_container_name="leases",
                       create_lease_container_if_not_exists=True)
def on_change(docs: func.DocumentList):
    for d in docs:
        ...
```

## Other item features
1. **TTL**: set `defaultTtl` on the container (`-1` means enabled but items never expire unless they set their own `ttl`; a missing property means TTL is off). Item-level `ttl` in seconds overrides it. Expiry deletes are free (they use leftover RUs).
2. **Optimistic concurrency**: every item has an `_etag`. Send `If-Match: <etag>` (in the SDK, `etag` + `match_condition`) on replace. If someone changed the item meanwhile you get **412 Precondition Failed**.
3. **Unique keys**: defined at container creation only, scoped **within a logical partition**.
4. **Transactional batch**: multiple operations, all succeed or all fail, but only within the **same partition key**.
5. **Stored procedures / triggers / UDFs** (JavaScript): stored procedures are scoped to **one partition key**. **Pre/post-triggers don't fire automatically**; you must specify them in each request.
6. **Patch** (partial update): `add`, `set`, `replace`, `remove`, `incr`. Saves sending the full document.
7. **Integrated cache** (dedicated gateway): an item and query cache in front of the account. Cache hits cost 0 RU. Requires **Session or Eventual** consistency and gateway mode.

## Notes
1. Change feed - pull vs push. Push has a lease container, pull is to check the change feed yourself, and partition key has to be included.
2. Conflict Resolution, remember cannot toggle between LWW and Custom
    - Last Writer Wins (must be timestamp)
        - default _ts field
        - Custom epoch field
    - Custom
        - Custom with Stored Procedure
        - Custom with No Stored Procedure / Manual (aka.Conflict Feed), need a code to read from FeedIterator
3. Need to cover Azure AI Search and need to revisit https://learn.microsoft.com/en-us/training/modules/search-azure-cosmos-db-sql-api-data-azure-cognitive-search/. Basically it's the same on how we create OpenAI, just that this is by creating an indexer it auto pulls from CosmosDB (without vector creation) and from there we can determine which fields are sortable, filterable, etc.
4. Embedding refresh
    - "Embedding vectors are immutable: because they are generated by a trained AI model. If your original data changes, you must regenerate the vector embedding and save it as a new document or overwrite the old document. To update existing embeddings, use the following pattern: Upload the new document. If you use upsert, the document will overwrite the old one."
    - Else refresh with change feed.
5. OpenAI uses distanceFunction of "cosine" and float 32. An embedding model always outputs a vector array of a very specific length.
    - 1536 is the famous, hardcoded dimension size for text-embedding-ada-002 (and the newer text-embedding-3-small). If you see ada-002 on an exam, immediately look for the number 1536.
    - Choice C lists 3072 dimensions. This is the exact dimension size for OpenAI's newer, larger model: text-embedding-3-large. The exam writers put this here to trick people who confuse the different OpenAI models.
6. Continous backup allows restore point in time, periodic backup requires support team.
    - Continuous tiers: **7 days** or **30 days** of self-service point-in-time restore. Restoring always creates a **new account**.
    - Periodic (default): backups every 4 hours by default, keeps 2. Restore requires a support ticket.

## Azure AI Search (formerly Azure Cognitive Search)
1. Important topic. A search engine that can generate embeddings for you with **integrated vectorization** (an embedding skill in the indexer plus a vectorizer on the index). Without that configured, you still have to embed with OpenAI yourself.
2. The index on search can be updated
    - use schedule based on an updated field, normally it's _ts
    - manual update