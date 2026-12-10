# PostgreSQL

!!! tip "Exam objectives (Azure Database for PostgreSQL flexible server)"
    Connect and query by using SDKs · model schemas and choose data types · indexing strategies to cut latency and **pgvector compute overhead** · configure compute/memory/storage for vector workloads · vector search + **RAG with metadata filters** · **connection optimization** (pooling, PgBouncer).

1. Has predefined url <server-name>.postgres.database.azure.com
2. Port 5432 for direct connection, need to configure on firewall
3. Port 6432 for PGBounce
4. Don't look for postgres, look for PostgreSQL in msdocs.

## Networking
1. Chosen **at server creation** and can't be switched later:
    - **Public access**: firewall rules by IP range. The rule `0.0.0.0` - `0.0.0.0` means "Allow public access from any Azure service", which is broad, so be careful. You can add **private endpoints** to a public-access server.
    - **Private access (VNet integration)**: the server is deployed into a **delegated subnet** (`Microsoft.DBforPostgreSQL/flexibleServers`) and needs a private DNS zone. There's no public endpoint.
2. TLS is enforced by default (`require_secure_transport = ON`).

## Extensions
1. *pgvector*: Enables vector data types and similarity search operations. You can store embeddings alongside relational data and perform approximate nearest neighbor searches. The "Implement vector search with Azure PostgreSQL" module covers pgvector in detail.
2. *pg_trgm*: Provides trigram-based text similarity functions. Useful for fuzzy text matching, autocomplete features, and finding similar strings without exact matches.
3. *hstore*: Adds a key-value data type for storing sets of key-value pairs within a single PostgreSQL value. Useful for semi-structured data that doesn't require the full flexibility of JSONB.
4. Extensions need to be planned before creation. Determine whether your application needs vector similarity search (pgvector), full-text search, or geospatial capabilities (PostGIS).
5. **Two-step enablement**, a very common exam question:
    1. **Allow-list** the extension in the server parameter **`azure.extensions`** (portal → Server parameters, or `az postgres flexible-server parameter set --name azure.extensions --value vector,pg_trgm`).
    2. Run `CREATE EXTENSION vector;` **in each database** that uses it.
    - If you skip step 1, `CREATE EXTENSION` fails with "extension is not allow-listed".
    - Some extensions (e.g. `pg_cron`, `pg_stat_statements`) also need **`shared_preload_libraries`** plus a **server restart**.
6. Note the pgvector extension is called **`vector`** in SQL (`CREATE EXTENSION vector`), not `pgvector`.

## Compute Tier
1. *Burstable*: Compute tier suitable for workloads with low to moderate CPU usage and intermittent traffic, offering cost-effective scaling for development and testing environments. The CPU is capped at a low baseline (e.g., 10%). When idle, it saves up "CPU credits." When you run a heavy query, it bursts to 100% until the credits run out, and then it heavily throttles you.
2. *General Purpose*: Ideal for business applications requiring balanced CPU and memory resources, providing stable performance for steady workloads. It provides a balanced ratio of vCPUs to Memory (e.g., 4 vCPUs and 16 GB RAM).
4. *Memory Optimized*: Your application benefits from large in-memory caches or performs complex analytical queries. Anything relates to AI is Memory Optimized as calculation of distance needs to be loaded into memory.
5. Tiers can be optimized later.
6. Postgres is created with `az postgres flexible-server create`, single create is already deprecated. Just take it is the only way to create postgres.

## Authentication
1. Uses username/password even for managed identity. Code:
```python
from azure.identity import DefaultAzureCredential

credential = DefaultAzureCredential()
token = credential.get_token("https://ossrdbms-aad.database.windows.net/.default")
# Use token.token as the password in your connection string
```
    - **Microsoft Entra setup**:
        - Enable Entra authentication on the server (Entra only, or PostgreSQL **and** Entra) and set an **Entra admin**.
        - The Entra admin creates roles for other principals: `SELECT * FROM pgaadauth_create_principal('my-app-identity', false, false);`
        - Connect with **username = the Entra principal's name** (user UPN, group name, or managed identity name) and **password = access token** for scope `https://ossrdbms-aad.database.windows.net/.default`.
2. With PostgreSQL, the token you retrieve expires (usually in 1 hour). 
    - 2.1 **The Good**: If a connection is already open, PostgreSQL does not drop the active connection when the token expires.
    - 2.2 **The Bad**: If your application uses a Connection Pool (like PgBouncer or SQLAlchemy's connection pool), and the pool tries to open a new physical connection to the database 2 hours later using that original connection string, it will fail with an authentication error.
    - 2.3 To prevent this, must ensure your code fetches a fresh token via credential.get_token()
3. 3 roles - Owner, Contributor and Reader.
4. Data access layer permission is controlled in DB. 
```sql
CREATE ROLE reader_user WITH LOGIN PASSWORD 'secure_password';
-- Grant read-only access to a specific table
GRANT SELECT ON documents TO reader_user;
-- Grant full read/write access to a table
GRANT SELECT, INSERT, UPDATE, DELETE ON documents TO app_writer_role;
-- Enable RLS on the table
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;
-- Create a policy where users can only see their own rows
CREATE POLICY user_isolation_policy ON documents 
    FOR SELECT 
    USING (user_id = current_setting('app.current_user_id'));
```   

## SSL modes
1. disable: No encryption. Azure rejects connections using this mode.
2. allow: Encrypts if the server requires it, but doesn't validate certificates.
3. prefer: Encrypts if the server supports it, but doesn't validate certificates.
4. require: Enforces encryption but doesn't validate certificates.
5. verify-ca: Enforces encryption and validates the server certificate against trusted certificate authorities.
6. verify-full: Enforces encryption, validates the CA, and confirms the certificate hostname matches the server.
7. verify-full is recommended for production. Anyway just good to know. Just remember ca/full is a trust-store meaning you verify the server certificate.
8. Connect with `postgresql://user@myserver.postgres.database.azure.com:6432/mydb?sslmode=require` or `postgresql://myuser:mypassword@myserver.postgres.database.azure.com/mydb?sslmode=verify-full&sslrootcert=/etc/ssl/certs/ca-certificates.crt`
9. You still don't need a client certificate. You just need to download Microsoft's public Root CA certificate (a .crt or .pem file provided in the Azure documentation) and bundle it with your application.

## Customer managed keys
1. CMK is for data at rest.
2. Not all compute sizes support CMK. Check the docs?!

## PGBouncer - the connection pool
1. To use connection pool, use pgbouncer.
```bash
az postgres flexible-server parameter set \
    --resource-group myResourceGroup \
    --server-name myserver \
    --name pgbouncer.enabled \
    --value true
```
2. Built-in PgBouncer runs on the same server on **port 6432**. Apps only change the port, from 5432 to 6432.
3. **Not available on the Burstable tier.** Use General Purpose or Memory Optimized.
4. Default pool mode is **transaction** pooling: a server connection is handed back after every transaction. Session-level features (prepared statements across transactions, `SET` without `LOCAL`, advisory locks, `LISTEN`) may not behave as expected.
5. Why: every PostgreSQL connection is a separate **process (~MBs of RAM)**, and `max_connections` depends on the SKU's memory. Serverless and container apps that open many short connections exhaust it. Error: `FATAL: remaining connection slots are reserved` / `too many clients`.

## Connection optimization (exam objective)
1. **Reuse connections**: create an application-side **pool** once (psycopg `ConnectionPool`, SQLAlchemy engine, node-postgres `Pool`, Npgsql pooling) instead of `connect()` per request.
2. Put **PgBouncer** in front when many app instances or replicas connect (Functions, Container Apps, AKS pods): it multiplexes thousands of client connections onto a few server connections.
3. Keep the app in the **same region** (and VNet) as the server, and use **private access** to lower latency.
4. **Batch** writes: `executemany`, multi-row `INSERT`, or `COPY` (fastest) for bulk embedding loads.
5. With Entra tokens, the pool must request a **fresh token for each new physical connection** (tokens expire after ~1 hour), e.g. a password callback or connection factory.
6. Use **read replicas** (or the read virtual endpoint) to offload read-heavy retrieval queries.

```python
# psycopg 3 pool, created once at startup
from psycopg_pool import ConnectionPool
pool = ConnectionPool(conninfo="host=myserver.postgres.database.azure.com port=6432 dbname=rag user=app sslmode=require", min_size=2, max_size=10)

with pool.connection() as conn:
    rows = conn.execute("SELECT id, title FROM documents ORDER BY embedding <=> %s LIMIT 5", (query_vec,)).fetchall()
```

## Data types for AI applications
1. JSONB: Stores JSON data in a binary format that supports indexing and efficient querying. Use JSONB when data structure varies between records, you need to store nested objects or arrays, or schema flexibility is more important than strict typing. You can query JSONB fields using PostgreSQL's JSON operators.
2. TEXT and VARCHAR: Both store variable-length character strings. TEXT has no length limit, while VARCHAR(n) enforces a maximum. In PostgreSQL, there's no performance difference between TEXT and unconstrained VARCHAR. Use VARCHAR(n) when you want the database to enforce a maximum length.
3. TIMESTAMP WITH TIME ZONE: Always use TIMESTAMPTZ for temporal data in applications that might operate across time zones. PostgreSQL stores timestamps in UTC and converts them based on the session's time zone setting when displaying.
4. BYTEA: Stores binary data as a byte array. Use it for small binary objects that need to be stored alongside relational data. For large binary files, consider Azure Blob Storage with a reference in the database.
5. SERIAL and BIGSERIAL: Pseudo-types that create auto-incrementing integer columns. PostgreSQL automatically creates a sequence and sets the default. Use BIGSERIAL for tables that might exceed two billion rows.

## New queries
1. ILIKE - ignore case like
2. NULLS FIRST / NULLS LAST - used ORDER BY
3. COALESCE - defaults null values (title, 'Untitled')) 
4. Recursive - read https://learn.microsoft.com/en-us/training/modules/build-query-azure-database-postgresql/5-query-data?pivots=text
5. CONFLICT - `ON CONFLICT (user_id, preference_key) DO UPDATE SET preference_value = EXCLUDED.preference_value, updated_at = CURRENT_TIMESTAMP;`
6. JSONB - is json

    | Operator | Returns | Example |
    | --- | --- | --- |
    | `->` | JSON element (jsonb) | `metadata->'author'` |
    | `->>` | **text** (use for comparisons/display) | `metadata->>'status' = 'done'` |
    | `#>` | jsonb at a path | `data#>'{results,0}'` |
    | `#>>` | text at a path | `data#>>'{results,0,score}'` |
    | `?` | key exists? | `metadata ? 'priority'` |
    | `@>` | contains? (uses a **GIN** index) | `metadata @> '{"status":"completed"}'` |

    - Index JSONB with **GIN**: `CREATE INDEX ON documents USING gin (metadata);` speeds up `@>`, `?`. For one hot key, use an expression B-tree index: `CREATE INDEX ON documents ((metadata->>'category'));`
    - `WHERE checkpoint_data @> '{"status": "completed"}'`, or `WHERE metadata ? 'priority'`
    - jsonb_array_elements is for array to extract
7. RETURNING returns value
8. CHECK  - CREATE TABLE tasks ( VARCHAR(2) CHECK (status IN ('pending')))
9. All the magic of hybrid_search - https://learn.microsoft.com/en-us/training/modules/implement-vector-search-azure-database-postgresql/5-run-vector-similarity-search-semantic-retrieval?pivots=text

```sql 
SELECT
    id,
    title,
    (1 - (embedding <=> $1)) * 0.7 +
        ts_rank(to_tsvector('english', content), plainto_tsquery('english', $2)) * 0.3 AS hybrid_score
FROM documents
WHERE to_tsvector('english', content) @@ plainto_tsquery('english', $2)
   OR embedding <=> $1 < 0.5
ORDER BY hybrid_score DESC
LIMIT 10;
```

```sql
    SELECT DISTINCT c.*
FROM conversations c,
     jsonb_array_elements_text(c.metadata->'tags') AS tag
WHERE tag = 'support';
```

```sql
...
WHERE metadata ->> 'author' = 'John' // equivalent to CosmosDB WHERE c.metadata.author = 'John'

SELECT id, (embedding <=> @query) AS distance 
FROM items 
ORDER BY embedding <=> @query 
LIMIT 5;  

/* CosmosDB
SELECT TOP 5 c.id, VectorDistance(c.embedding, @query) AS score
FROM c
ORDER BY VectorDistance(c.embedding, @query)
*/

```

```sql
SELECT id, title, embedding <=> $1 AS distance
FROM documents
WHERE embedding <=> $1 < 0.4 -- You cannot use alias in WHERE, because select has not been exec.
ORDER BY embedding <=> $1 -- You can use distance, but caveat is it will scan all and not use IVF or HNSW because it uses select.
LIMIT 10;


-- Dry method, use with
WITH VectorDistances AS (
    SELECT id, title, embedding <=> $1 AS distance
    FROM documents
)
SELECT id, title, distance
FROM VectorDistances
WHERE distance < 0.4
ORDER BY distance
LIMIT 10;
```

## Vector
1. Must enable extension. See [link](https://learn.microsoft.com/en-us/training/modules/implement-vector-search-azure-database-postgresql/2-store-query-embeddings-pgvector?pivots=text)
2. Must indicate field as `vector(1536)`, `CREATE TABLE vector table(embedding vector(1536))`
3. Manipulation of vector fields has to include ::vector.
```sql
INSERT INTO documents (title, content, category, embedding)
VALUES
    ('Document 1', 'Content...', 'legal', '[0.123, 0.33,]'::vector),
```
4. Policy types:
    - <=> = Cosine Distance (Use this for OpenAI text-embedding-3-small/large).
    - <-> = Euclidean Distance (L2) (Use this if you are doing spatial math or older models).
    - <#> = Inner Product. It returns the **negative** inner product, so `ORDER BY ... ASC` still puts the best match first.
    - All three return a **distance (smaller = more similar)**, so always `ORDER BY ... ASC`. Cosine **similarity** = `1 - (a <=> b)`.
    - The operator must match the index's operator class (`vector_cosine_ops` ↔ `<=>`, `vector_l2_ops` ↔ `<->`, `vector_ip_ops` ↔ `<#>`). Otherwise the index is **ignored** (Seq Scan).
```sql
SELECT id, title, embedding <-> '[0.0123, -0.0456, ...]'::vector AS distance
FROM documents
ORDER BY distance
LIMIT 10;
```
5. Vector types:
    - vector = 32bit
    - halfvec = 16bit
    - sparsevec = smart, it stores only vector with non 0. * HNSW indexes on sparsevec columns support up to 1,000 non-zero elements.
    - **Index dimension limits**: HNSW/IVFFlat indexes on `vector` support up to **2,000** dimensions, and on `halfvec` up to **4,000**. So `text-embedding-3-large` (**3,072** dims) can't be indexed as `vector`: store it as `halfvec(3072)` (or index a `::halfvec` expression), or request fewer dimensions from the model. `halfvec` also **halves** the storage and memory of the index with very little loss of recall.
6. Vector index have to match with data type, eg
```sql
    -- halfvec type, halfvec index
    CREATE TABLE products (
        id INT PRIMARY KEY,
        name TEXT,
        embedding halfvec(8)
    );

    CREATE INDEX idx_products_halfvec_hnsw ON products USING hnsw (embedding halfvec_cosine_ops);

    -- Select also needs halfvec
    SELECT * FROM products ORDER BY embedding <-> $1::halfvec LIMIT 3

    -- sparsevec type, sparsevec index
    CREATE TABLE products (
        id INT PRIMARY KEY,
        name TEXT,
        embedding sparsevec(1536)
    );
    
    -- IP mean inner product,cosine = cosine distance,L2 = euclidean distance
    CREATE INDEX idx_products_sparsevec_hnsw ON products USING hnsw (embedding sparsevec_ip_ops);


    -- vector type, vector index
    CREATE TABLE products (
        id INT PRIMARY KEY,
        name TEXT,
        embedding vector(1536)
    );

    CREATE INDEX idx_products_vector_hnsw ON products USING hnsw (embedding vector_cosine_ops);

```

## Performance
1. use executeMany for multi line execution
2. COPY is the fastest:
```sql
with cur.copy("COPY messages (conversation_id, role, content) FROM STDIN") as copy:
    for record in records:
        copy.write_row(record)
```
3. Check indexing performance with:
    - pg_stat_user_indexes, if zero scan means user doesn't query it.
    - pg_stat_progress_create_index is used to monitor if index is being created, rebuilt.
    - Use explain index `EXPLAIN ANALYZE`, to check query performance.
    - Create index with `CREATE INDEX CONCURRENTLY`
    - Read here https://learn.microsoft.com/en-us/training/modules/implement-vector-search-azure-database-postgresql/4-manage-index-lifecycle-embedding-updates?pivots=text
4. How explain shows. See there is "idx_products_ivfflat" is being used.
```json
[
  {
    'QUERY PLAN': 'Limit  (cost=1.00..78.46 rows=3 width=540) (actual time=0.038..0.039 rows=1 loops=1)'
  },
  {
    'QUERY PLAN': '  ->  Index Scan using idx_products_ivfflat on products  (cost=1.00..259.20 rows=10 width=540) (actual time=0.037..0.038 rows=1 loops=1)'
  },
  {
    'QUERY PLAN': "        Order By: (embedding <#> '[0.099975586,0.19995117,0.15002441,0.7998047,0.30004883,0.60009766,0.39990234,0.5]'::halfvec)"
  },
  { 'QUERY PLAN': 'Planning Time: 0.017 ms' },
  { 'QUERY PLAN': 'Execution Time: 0.046 ms' }
]
```
5. Cleaning diskspace
```sql
-- Standard vacuum (runs concurrently)
VACUUM documents;

-- Full vacuum (reclaims more space but locks the table)
VACUUM FULL documents;
```
6. What Happens if you create 2 indexes, IVFFlat and HNSW in same table?
    - If you seeded this table with 100,000 vectors and ran a similarity search, PostgreSQL still would not crash. Instead, the Query Planner takes over.
    - Before executing your query, PostgreSQL evaluates the mathematical "cost" of using the HNSW index versus the IVFFlat index.
    - It picks the winner (usually HNSW for pure speed) and completely ignores the loser for that specific query.
    - The Penalty: You still pay the heavy RAM and storage costs to keep both indexes updated every time you insert a new row, even if only one is being used.

### Indexing Vector
1. In vector
    - if not index it's an exact match of KNN (nearest neighbor)
    - if indexed there are options of:
        - IVFFlat - uses cluster concept, cannot be created on empty table
        - Hierarchical Navigable Small World (HNSW) - build when run
2. Plugin index to enable diskANN (uses memory)
    - only supports *Premium SSD*
    - only for General Purpose / Memory Optimized
    - You need to write
    ```sql
    az postgres flexible-server parameter set \
    --resource-group $rg \
    --server-name $server_name \
    --name azure.extensions \
    --value vector,pg_diskann

    -- First, must enable before DiskANN
    CREATE EXTENSION IF NOT EXISTS vector;

    -- Second, enable Microsoft's DiskANN extension
    CREATE EXTENSION IF NOT EXISTS pg_diskann;

    CREATE INDEX my_documents_diskann_idx 
    ON documents 
    USING diskann (embedding vector_cosine_ops);
    ```
2. If you see "Seq Scan" instead of "Index Scan," check that:
    - The operator class matches the distance operator
    - The index exists and is valid
    - The table has enough rows (PostgreSQL might choose a sequential scan for small tables)
    - The LIMIT clause is present (indexes are most effective with ORDER BY and LIMIT)
3. Vector should be changed frequently if there are insert/update.
4. **IVFFlat centroids are computed at build time.** After large data changes, recall degrades, so `REINDEX INDEX CONCURRENTLY ...`. Build IVFFlat **after** loading data (it can't be built usefully on an empty table). HNSW adapts to inserts.
5. Speed up index builds: raise `maintenance_work_mem` (the graph should fit in memory) and `max_parallel_maintenance_workers`. Use `CREATE INDEX CONCURRENTLY` to avoid blocking writes.
6. **Filtered vector search (RAG with metadata)**: `WHERE category = 'legal' ORDER BY embedding <=> $1 LIMIT 5`. With an approximate index the filter is applied **after** the index returns `ef_search` candidates, so you can get **fewer than LIMIT rows**. Fixes:
    - raise `hnsw.ef_search` (or `ivfflat.probes`)
    - enable **iterative index scans** (pgvector 0.8+: `SET hnsw.iterative_scan = relaxed_order;`)
    - a **partial index** per hot filter value (`CREATE INDEX ... WHERE category = 'legal'`)
    - B-tree index on the filter column + partitioning by tenant or category

```sql
CREATE INDEX documents_embedding_idx ON documents
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);

CREATE INDEX documents_embedding_idx ON documents
USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 64);
```

| Factor | IVFFlat | HNSW |
| ---  |  ---  | --- |
| Query performance | Good | Better |
| Build time | Faster | Slower |
| Memory usage | Lower | Higher |
| Empty table support | No | Yes |
| Insert performance | Fast | Moderate |
| Recall at same latency | Lower | Higher |

Choose HNSW when:
    - Query performance is your primary concern
    - You need high recall (99%+) with low latency
    - Your dataset doesn't change frequently
    - Memory constraints aren't severe

Choose IVFFlat when:

    - Memory usage is a concern
    - You need faster index builds for frequently changing data
    - You're willing to trade some query performance for lower resource usage
    - You can tolerate slightly lower recall
    
## Complete this
1. Important, Read about performance [link](https://learn.microsoft.com/en-us/training/modules/optimize-vector-search-azure-database-postgresql/)
2. Integration with azure_ai

```bash
CREATE EXTENSION IF NOT EXISTS azure_ai;

-- 2. Configure azure_ai to talk to your Azure OpenAI endpoint
-- (You get these from the Azure Portal -> OpenAI Resource)
SELECT azure_ai.set_setting('azure_openai.endpoint', 'https://<your-resource-name>.openai.azure.com');
SELECT azure_ai.set_setting('azure_openai.subscription_key', '<your-api-key>');

##
const insertQuery = `
        INSERT INTO study_notes (topic, content, embedding)
        VALUES (
            $1, 
            $2, 
            azure_openai.create_embeddings('text-embedding-ada-002', $2)::vector
        )
    `;
##
```

3. Other `azure_ai` capabilities:
    - `azure_openai.create_embeddings(deployment, text)`: embeddings inside SQL (great for `UPDATE ... SET embedding = ...` back-fills or triggers)
    - `azure_cognitive.*`: language services (sentiment, key phrases, summarization, PII detection)
    - `azure_ml.*`: call Azure Machine Learning online endpoints
    - Prefer **managed identity** over storing `subscription_key` in the database.

## Compute & storage sizing for vector workloads (exam objective)
1. **HNSW indexes should fit in RAM** (`shared_buffers` + OS cache). If they don't, queries go to disk and latency jumps. Choose **Memory Optimized** (E-series) for large vector sets.
2. Estimate index size: vectors × dimensions × 4 bytes (`vector`) or 2 bytes (`halfvec`), plus graph overhead (HNSW roughly 1.5–2× that).
3. Ways to cut memory and compute: `halfvec`, fewer dimensions (e.g. `text-embedding-3-small` at 1,536 or a reduced `dimensions` value), **DiskANN** (keeps most of the graph on SSD, with quantization), and partitioning large tables.
4. Storage: **Premium SSD v2** gives independently tunable IOPS and throughput. Enable **storage autogrow** to avoid the server going read-only when the disk fills up.
5. Scaling compute (vCores) needs a **restart** (short downtime). Storage can only grow, never shrink.
6. Check with `EXPLAIN (ANALYZE, BUFFERS)`: lots of `shared read` (instead of `shared hit`) means the index isn't cached, so get more memory.

## Basic DB stuffs
1. DELETE CASCADE
2. Foreign keys
3. Indexing
4. LIMIT with conditional offset

## Geolocation and Disaster Recovery (DR)
1. It's a primary, standby database architecture. One needs to be dormant. You can also add **up to 5 read replicas** (read-only). Each replica has its own hostname, but **virtual endpoints** give you a stable **writer endpoint** and **reader endpoint**, so after a replica is promoted the app doesn't need a new connection string.
2. High Availability (Same Region)
    - If you enable High Availability, Azure provisions a second standby PostgreSQL server in a different Availability Zone within the same region (e.g., Zone 1 and Zone 2). It uses Synchronous Replication. If the primary VM crashes, Azure automatically repoints your connection string to the standby server with zero data loss.
3. Disaster Recovery (Cross-Region Backups)
    - By default, backups are kept locally. For DR, you configure Geo-redundant backups. Azure continuously ships your database backups to a paired region (e.g., East US to West US). If East US is destroyed by a hurricane, you can restore a new Flexible Server in West US using those backups. (This has a higher Recovery Time Objective).
4. Geolocation (Cross-Region Read Replicas)
    - If you have users in Europe, but your database is in the US, you can spin up a Read Replica in Europe. Azure uses native PostgreSQL Asynchronous Replication to stream data changes to Europe.
    - The Catch: The Europe server is Read-Only. All inserts/updates must still travel across the ocean to the primary US server. If the US goes down, you can manually "Promote" the European Read Replica to become the new primary writable database.

## Partitioning

### IVFFlat: lists (Cluster Partitioning)

IVFFlat (Inverted File Flat) divides vector space into $K$ cluster regions (Voronoi cells) using k-means clustering.

```
       IVFFlat Index (lists = 4)
    ┌────────────┬────────────┐
    │ Cluster 1  │ Cluster 2  │
    │  •  •  x   │   x  •     │
    ├────────────┼────────────┤
    │ Cluster 3  │ Cluster 4  │
    │   •  x     │   •  •  x  │
    └────────────┴────────────┘
 (x = cluster centroid, • = vectors)
```

- lists (Build-time parameter): Specifies the total number of cluster buckets created when the index is built.
- For 100,000 records, lists = 100 means PostgreSQL clusters the data into 100 distinct buckets (~1,000 vectors per bucket).
- Recommended Formula for lists:
    - Tables up to 1 million rows: lists = rows / 1000 (e.g., 100,000 rows → lists = 100)
    - Tables over 1 million rows: lists = sqrt(rows) (e.g., 1,000,000 rows → lists = 1000)
- Query-Time Companion: ivfflat.probes
    - lists controls how many buckets are created.
    - At query time, ivfflat.probes (default = 1) controls how many of those buckets PostgreSQL searches inside.
    - Increasing SET ivfflat.probes = 10; searches more buckets, increasing recall (accuracy) at the cost of slight search latency.

### HNSW: m and ef_construction (Graph Construction)
HNSW (Hierarchical Navigable Small World) builds a multi-layered graph where top layers act as "highway express tracks" for fast long-range hops, and bottom layers contain fine-grained local links.

```
Layer 2 (Highway)    [Node A] ---------------------------> [Node Z]
                        │                                     │
Layer 1 (Local)      [Node A] ------> [Node F] ------------> [Node Z]
                        │                │                    │
Layer 0 (Base Data)  [Node A] -> [B] -> [F] -> [G] -> [K] -> [Node Z]
```

- m (Max Connections Per Node)
    - What it means: The maximum number of outgoing bi-directional links (edges) connected to each node in the graph layers.
    - Default: m = 16.
    - Impact:
        - Higher m (e.g., 32 or 64): Stronger graph connectivity, higher search recall/accuracy for complex high-dimensional vectors, but uses more RAM and takes longer to build/update.
        - Lower m (e.g., 8 or 16): Smaller index size on disk/RAM, faster inserts/updates.
- ef_construction (Search Depth During Index Building)
    - What it means: The size of the dynamic candidate list evaluated when inserting a new vector into the graph during index creation.
    - Default: ef_construction = 64.
    - Impact:
        - Higher ef_construction (e.g., 128 or 256): Produces a higher quality graph topology with optimal connections, leading to higher search accuracy at query time, but index creation time increases.
        - Lower ef_construction (e.g., 32): Faster index creation, but graph quality and query recall may be lower.
- Query-Time Companion: hnsw.ef_search
    - ef_construction controls graph quality during index creation.
    - At query time, hnsw.ef_search (default = 40) controls how many candidate nodes are evaluated during a vector search. You can tune this dynamically per session (SET hnsw.ef_search = 100;).

### Quick Comparison Summary

| Parameter | Index Type | When it is used | What it controls | Standard / Rule of Thumb |
|---|---|---|---|---|
| lists | IVFFlat | Index Creation | Number of cluster buckets created | rows / 1000 (up to 1M rows) |
| ivfflat.probes | IVFFlat | Query Execution | Number of buckets searched per query | 1 default (increase for higher recall) |
| m | HNSW | Index Creation | Max graph connections per node | 16 (8–64 depending on accuracy/RAM) |
| ef_construction | HNSW | Index Creation | Search depth used during graph building | 64 (128–256 for higher graph quality) |
| hnsw.ef_search | HNSW	| Query Execution | Dynamic candidate pool during search | 40 default (must be ≥ LIMIT; raise for recall) |

    