# AI-200 15-Day Study Plan

**Exam:** AI-200 *Developing AI Cloud Solutions on Azure*. About 120 minutes, pass mark **700/1000**.
**Official outline:** [Study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-200) · **Free practice assessment:** <http://aka.ms/AI200-PA>

## What the exam weighs

| Domain | Weight | Covered in these notes |
| --- | --- | --- |
| **Develop AI solutions by using Azure data management services** | **25–30%** | Storage: Cosmos DB, PostgreSQL, Redis |
| Develop containerized solutions | 20–25% | Topics: ACR, App Service, Container Apps, AKS |
| Connect to and consume Azure services | 20–25% | MessagingSystem: Service Bus, Event Grid · Topics: Functions |
| Secure, monitor, and troubleshoot | 20–25% | Configuration: Key Vault, App Config · Monitoring: OpenTelemetry, **KQL** |

!!! warning "Not in AI-200 scope, so don't over-study"
    **Foundry / agents / prompt engineering** (that's AI-103), **ACI** (only a distractor), **Event Hubs** (not named; know only how it differs from Service Bus and Event Grid), AKS network topology deep dives, Istio.

## Focus priorities (highest return first)

1. **Vector search in all three stores**: how to create the index, which distance operator, which index type, and dimension limits.
    - Cosmos: `vectorEmbeddingPolicy`, `flat` (≤505 dims) / `quantizedFlat` / `diskANN`, exclude `/embedding/*`, `VectorDistance`, RRF hybrid search
    - PostgreSQL: `azure.extensions` allow-list, `vector`/`halfvec` (2,000 / 4,000 index dims), `<=>`/`<->`/`<#>` ↔ operator classes, HNSW vs IVFFlat parameters, filtered search
    - Redis: `FT.CREATE ... VECTOR HNSW ... DIM`, KNN vs VECTOR_RANGE, Azure Managed Redis only
2. **Cosmos DB RU and indexing + change feed processor**: consistency levels, composite indexes, partition keys, the lease container, processor and instance names.
3. **Container Apps**: revisions (what creates one), ingress internal/external, KEDA rules (scale to zero, identity), jobs, troubleshooting with system logs.
4. **Identity everywhere**: managed identity + the correct **data-plane** role (Key Vault Secrets User, AcrPull, Cosmos Built-in Data Contributor, Service Bus Data Receiver, App Configuration Data Reader). This shows up in almost every domain.
5. **Service Bus & Event Grid** (one full sub-domain): DLQ, sessions, peek-lock, topics/filters; Event Grid filters, retries, dead-lettering, CloudEvents.
6. **KQL + OpenTelemetry**: `where`, `summarize ... by bin()`, `project`, `extend`, `join`, `render`; Application Insights tables (`requests`, `dependencies`, `exceptions`, `traces`); `configure_azure_monitor()`, spans, sampling, cloud role name.

## Daily routine (about 3–4 hours)

1. **45 min**: read the notes page for the day.
2. **90 min**: do the matching Microsoft Learn module **and** a hands-on lab (portal or CLI) for the hardest item.
3. **30 min**: practice questions from this site; write every wrong answer into a "mistakes" list.
4. **15 min**: re-read yesterday's mistakes list (spaced repetition).

## The 15 days

| Day | Theme | Do | Questions |
| --- | --- | --- | --- |
| 1 | Baseline | Take the **official practice assessment** cold. Note your weakest domain. Read [Basic](../Basic.md) (DefaultAzureCredential, scopes, managed identity types) | – |
| 2 | Cosmos DB I | SDK, RU, partitioning, consistency, indexing policy. **Lab:** create a container, compare the RU charge of a point read vs a query | [Storage Q1–3, 10–12](Questions-Storage.md) |
| 3 | Cosmos DB II | Vector policy and index, `VectorDistance`, hybrid RRF, **change feed processor**. **Lab:** a Functions Cosmos trigger with a lease container | [Storage Q4–9](Questions-Storage.md) |
| 4 | PostgreSQL | Extensions, pgvector types/operators/indexes, HNSW vs IVFFlat, PgBouncer, Entra auth, sizing. **Lab:** `projects/postgres` | [Storage Q13–20](Questions-Storage.md) |
| 5 | Redis | Azure Managed Redis, caching patterns, TTL, eviction, invalidation, `FT.CREATE` + KNN. **Lab:** `projects/redis` (`npm run ai`) | [Storage Q21–27](Questions-Storage.md) |
| 6 | ACR + App Service | ACR Tasks (quick, triggered, multi-step), tags vs digests, `az acr import`; App Service container settings, Key Vault references, slots | [Topics Q1–10](Questions-Topics.md) |
| 7 | Container Apps | Environment, revisions, ingress, secrets, KEDA, jobs, probes, troubleshooting. **Lab:** deploy two apps with internal ingress and split traffic 80/20 | [Topics Q11–18](Questions-Topics.md) |
| 8 | AKS | Manifests, `kubectl` troubleshooting, workload identity, attach ACR, Container insights KQL | [Topics Q19–23](Questions-Topics.md) |
| 9 | Functions | Plans, triggers & bindings, NCRONTAB, identity-based connections, Durable patterns, deployment. **Lab:** `projects/azurefunctions` | [Topics Q24–28](Questions-Topics.md) |
| 10 | Service Bus + Event Grid | Queues vs topics, DLQ, sessions, duplicate detection; Event Grid schema, filters, retries, dead-letter, custom topics | Write 10 of your own questions |
| 11 | Key Vault + App Config | RBAC, soft delete/purge, rotation with Event Grid, labels/selectors, sentinel, feature flags, snapshots | [Configuration all](Questions-Configuration.md) |
| 12 | Monitoring | OpenTelemetry (spans, sampling, `configure_azure_monitor`), App Insights tables, **KQL drills** (write 15 queries) | – |
| 13 | Mock exam #1 | Retake the **practice assessment** under timed conditions. Re-study the two weakest areas | Redo wrong ones |
| 14 | Weak spots | Only your mistakes list + "Exam traps" below. **Lab** anything you've only read about | All banks, wrong ones only |
| 15 | Light review | Skim each page's tip box and tables. No new topics. Sleep early | – |

!!! tip "If you fall behind"
    Merge Days 8 + 9 (AKS is mostly troubleshooting commands) and shorten Day 12. **Never** skip Days 2–5 (the 25–30% data domain) or Day 13 (the mock).

## Exam traps cheat sheet

| Trap | Truth |
| --- | --- |
| "Contributor can read secrets/data" | No. Control plane ≠ data plane (Key Vault, Cosmos, App Config, Storage) |
| "`latest` always points to the newest image" | No. It's just the default tag |
| "Secret change creates a new ACA revision" | No. Restart the revision |
| "CPU rule scales ACA to zero" | No. Use HTTP or event rules |
| "Ingress internal blocks outbound calls" | No. Ingress = inbound only |
| "HTTP function can run 10 min with Premium" | The HTTP response limit is still **230 s**. Use the async pattern |
| "Basic App Service has slots" | No. Slots start at **Standard** |
| "Change feed includes deletes" | Not in latest-version mode. Use soft delete + TTL |
| "`vector(3072)` HNSW index" | Max 2,000 dims. Use `halfvec` |
| "PgBouncer on Burstable" | Not available |
| "`volatile-lru` evicts any key" | Only keys with a TTL |
| "Key Vault rotates secrets natively" | Keys (policy) and certificates (auto-renew) yes; secrets need Event Grid + a Function |
| "App Config reads Key Vault for you" | The **client app** resolves references, so the app identity needs Secrets User |
| "Selectors: first one wins" | **Last** selector wins |
| "Timer `*/5 * * * *`" | Functions NCRONTAB has 6 fields: `0 */5 * * * *`, `sec min hour day month week`, sec is only for function |

## Exam-day technique
- Read the **last sentence first** (what's being asked), then the requirements: *least privilege*, *minimize cost*, *minimize administrative effort*, *without code changes*.
- Eliminate options that **store credentials** when a managed identity is possible. Eliminate deprecated tech (pod-managed identity, single server PostgreSQL, admin user).
- Case studies: read the requirements once, then go question by question. You **can't go back** after leaving some sections (case studies, Yes/No series), so finish them before moving on.
- Mark uncertain questions for review. Don't leave any blank (no negative marking).
