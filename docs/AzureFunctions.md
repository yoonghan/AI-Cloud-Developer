# Azure Functions

!!! tip "Exam objectives (domain: Connect to and consume Azure services)"
    *Build serverless APIs, including implementing **triggers and bindings*** · *Configure and deploy function apps*.

## Tiers
1. **Flex Consumption Plan** - Pay as you go. This is Microsoft's recommended serverless tier. It addresses historical cold-start and networking limitations of Azure Functions by offering native Virtual Network (VNet) integration and optional "always-ready" instances. You are billed per second of active execution time.
2. **Consumption Plan** - Traditional serverless tier with automatic scaling. Cold starts can occur when idling. Billed per execution count and resource consumption (GB-s).
3. **Premium Plan** - Supports extended execution duration (up to 30 min default, configurable to unbounded) and reliable VNet integration for secure backend access. Designed for mission-critical workloads requiring high performance. You pay for pre-warmed compute instances (guaranteeing zero cold starts).
4. **Dedicated (App Service) Plan** - Run functions on an existing App Service plan at no extra compute cost. Scaling is rule-based rather than purely event-driven, but instances remain constantly warm.
5. **Container Apps Plan** - Deploy containerized Azure Functions directly into an Azure Container Apps environment. Runs serverless functions alongside microservices on the exact same VNet using KEDA autoscaling rules.

| | Flex Consumption | Consumption (legacy) | Premium (Elastic) | Dedicated |
| --- | --- | --- | --- | --- |
| Scale to zero | Yes (or always-ready instances) | Yes | No (min 1 always warm) | No |
| Cold start | Reduced by always-ready | Yes | **None** (pre-warmed) | None (Always On) |
| Billing | On-demand GB-s + executions; **$0 compute when idle** if always-ready is off. Always-ready instances add a baseline charge even when idle | Per execution + GB-s; $0 compute when idle | vCPU-s + GB-s for allocated instances; **always charged** for min 1 instance (EP1 ≈ $150+/month idle) | Fixed App Service plan price, whether used or not |
| VNet integration | **Yes** | No | Yes | Yes (Basic+) |
| Max scale out | 1,000 instances | 200 (Windows) / 100 (Linux) | 100 | 10–30 (App Service limits) |
| OS | **Linux only** | Windows/Linux | Windows/Linux | Windows/Linux |
| Default / max timeout | 30 min / unbounded | **5 / 10 min** | 30 min / unbounded | 30 min / unbounded |
| Custom container | No | No | Yes | Yes |

- Exam rule of thumb: "serverless + VNet + fast scale" → **Flex Consumption**. "No cold start ever / custom container / long runs" → **Premium**. "Already paying for an App Service plan" → **Dedicated**. "Functions next to my microservices with KEDA" → **Container Apps**.
- Flex Consumption: **per-function scaling** (HTTP functions scale separately from queue functions), instance memory sizes 512 MB / 2 GB / 4 GB, deployment from a blob container.
- Idle costs on every plan, even when compute is $0: the required **storage account** (Flex also keeps its deployment blob container there), **Application Insights** / Log Analytics ingestion, and **networking** (NAT gateway, private endpoints) if you use VNet integration.

## Project Structure

| File / Folder | Description | Local | Required for App to Run in Azure |
| --- | --- | --- | --- |
| `function_app.py` | Main script where Azure Functions and triggers are defined using decorators (Python v2 model). | Yes | ✅ |
| `host.json` | Global configuration for all functions in the function app. | Yes | ✅ |
| `requirements.txt` | Python dependencies installed during deployment / remote build (Oryx). | Yes | ✅ (for remote build) |
| `local.settings.json` | Local-only app settings and secrets (never committed). Environment variables (e.g., `os.environ["AI_SERVICE_ENDPOINT"]`). Configures `UseDevelopmentStorage=true`. | Yes (Do not commit) | ❌ |
| `.funcignore` | Specifies files and folders to exclude from deployment (e.g., `.venv/`, `tests/`, `local.settings.json`). | Yes | ❌ (recommended) |
| `.venv/` | Local virtual environment for Python (excluded from deployment). | Optional | ❌ |
| `.vscode/` | Editor configuration for Visual Studio Code. | Optional | ❌ |
| `shared/` | Holds helper code shared across the Function App project. | Yes | ❌ |
| `additional_functions/` | Modular code organization (e.g., using Blueprints). | Yes | ❌ |
| `tests/` | Unit tests for your function app. Excluded from Azure deployment. | Optional | ❌ |
| `Dockerfile` | Defines a custom container image for containerized deployment. | Optional | ❌ |

## Architecture

### Azurite Emulator
1. The Azure Functions runtime requires a storage account connection (configured via `AzureWebJobsStorage`).
2. Use Azurite storage emulator in `local.settings.json`:
```json
{
    "IsEncrypted": false,
    "Values": {
        "AzureWebJobsStorage": "UseDevelopmentStorage=true",
        "FUNCTIONS_WORKER_RUNTIME": "python"
    }
}
```
3. When deployed to Azure, the platform uses a linked Azure Storage account. `UseDevelopmentStorage=true` applies only to local development.
4. Run Azurite using Docker:
   `docker run -p 10000:10000 -p 10001:10001 -p 10002:10002 mcr.microsoft.com/azure-storage/azurite`

### Limits & Timeouts
1. **HTTP Trigger Gateway Timeout**: **230 seconds (~3 minutes 50 seconds)**. This is a hard response timeout enforced by the Azure Load Balancer / App Service Gateway for HTTP triggers. For operations exceeding 230s, use an asynchronous pattern (e.g., return `202 Accepted` with a status polling URL) or decouple work via Service Bus or Durable Functions.
2. **Function Execution Duration Limits**:
   - **Consumption Plan**: Default is 5 minutes; maximum configurable limit is 10 minutes.
   - **Flex Consumption Plan**: Default is 30 minutes; maximum is unbounded (only 60 minutes are guaranteed during scale-in).
   - Set it in `host.json`: `"functionTimeout": "00:10:00"`.
   - **Premium / Dedicated Plans**: Default is 30 minutes; can be configured to unbounded (`-1` or `0`).

## Triggers & Bindings (exam objective)
1. **Trigger**: what starts the function. **Exactly one** per function.
2. **Bindings**: declarative connections to data. **Input** bindings read data in, **output** bindings write data out. **Zero or more** per function. No SDK code is needed for the connection.
3. Common ones:

| Service | Trigger | Input | Output |
| --- | --- | --- | --- |
| HTTP | ✅ | | ✅ (HTTP response) |
| Timer | ✅ (NCRONTAB) | | |
| Blob Storage | ✅ (use the **Event Grid**-based source for low latency; required on Flex) | ✅ | ✅ |
| Queue Storage | ✅ | | ✅ |
| Service Bus | ✅ | | ✅ |
| Event Grid | ✅ | | ✅ |
| Event Hubs | ✅ | | ✅ |
| Cosmos DB | ✅ (change feed + lease container) | ✅ | ✅ |
| Azure SQL | ✅ | ✅ | ✅ |
| Azure OpenAI (extension, preview) | | ✅ (text completion, embeddings, semantic search) | ✅ (embeddings store) |
| MCP (extension) | ✅ (MCP tool trigger) | | |

4. **Timer NCRONTAB has 6 fields** including **seconds**: `{second} {minute} {hour} {day} {month} {day-of-week}`. For example `0 */5 * * * *` = every 5 minutes, `0 0 9 * * 1-5` = 09:00 on weekdays. Time zone is UTC unless `WEBSITE_TIME_ZONE` is set (not supported on Linux Consumption).
5. `connection` property = the **name of an app setting** (not the connection string itself). With identity-based connections the app setting is a prefix, e.g. `ServiceBusConnection__fullyQualifiedNamespace = mysb.servicebus.windows.net`.
6. Python v2 programming model example (HTTP trigger + Cosmos DB output + queue output):
```python
import azure.functions as func, json
app = func.FunctionApp(http_auth_level=func.AuthLevel.FUNCTION)

@app.route(route="documents", methods=["POST"])
@app.cosmos_db_output(arg_name="doc", database_name="ragdb", container_name="documents",
                      connection="CosmosDBConnection")
@app.queue_output(arg_name="msg", queue_name="embed-jobs", connection="AzureWebJobsStorage")
def add_document(req: func.HttpRequest, doc: func.Out[func.Document], msg: func.Out[str]) -> func.HttpResponse:
    body = req.get_json()
    doc.set(func.Document.from_dict(body))     # write to Cosmos DB
    msg.set(json.dumps({"id": body["id"]}))   # enqueue embedding job
    return func.HttpResponse(status_code=202)

@app.service_bus_queue_trigger(arg_name="m", queue_name="ai-jobs", connection="ServiceBusConnection")
def process(m: func.ServiceBusMessage):
    payload = m.get_body().decode()

@app.timer_trigger(arg_name="t", schedule="0 0 2 * * *")   # 02:00 UTC daily
def nightly_reindex(t: func.TimerRequest): ...
```
7. In the older model (C# in-process, JavaScript v3, Python v1) bindings live in **`function.json`** per function: `type`, `direction` (`in`/`out`), `name`, `connection`. In C# isolated they're **attributes** (`[HttpTrigger]`, `[CosmosDBOutput]`).
8. **Retries & poison messages**: Queue Storage moves a message to `<queue>-poison` after **5** failed attempts (`maxDequeueCount`). Service Bus moves it to the **dead-letter queue** after `MaxDeliveryCount` (default 10). Timer, Event Hubs and Cosmos DB triggers support **retry policies** (`fixedDelay` / `exponentialBackoff`).
9. `host.json` per-trigger settings, e.g. Service Bus `maxConcurrentCalls`, Queue `batchSize` + `newBatchThreshold`, `maxDequeueCount`, HTTP `routePrefix` (default `api`, giving `https://<app>.azurewebsites.net/api/<route>`).

## Deploy & configure
1. Create: storage account + plan + function app (`az functionapp create --flexconsumption-location eastus --runtime python --runtime-version 3.12 ...`). **Application Insights** is linked through `APPLICATIONINSIGHTS_CONNECTION_STRING`.
2. Deploy:
    - `func azure functionapp publish <app>` (Core Tools)
    - **Zip deploy** / **run from package** (`WEBSITE_RUN_FROM_PACKAGE=1`): the package is mounted read-only. Fast and atomic.
    - GitHub Actions (`Azure/functions-action`), Azure Pipelines, VS Code.
    - Python: a **remote build** (`SCM_DO_BUILD_DURING_DEPLOYMENT=true`, Oryx) installs `requirements.txt` on the server, which matters for native wheels.
3. Required app settings: `FUNCTIONS_WORKER_RUNTIME` (python, node, dotnet-isolated, java, powershell), `FUNCTIONS_EXTENSION_VERSION=~4`, `AzureWebJobsStorage`.
4. **Deployment slots**: Premium/Dedicated (and Consumption with 2 slots). **Not supported on Flex Consumption.**
5. Disable a single function without redeploying: app setting `AzureWebJobs.<FunctionName>.Disabled = true`.
6. **CORS** for browser clients: `az functionapp cors add --allowed-origins https://myweb.com`.
7. For **.NET**, use the **isolated worker** model. The in-process model reaches end of support in November 2026.

## Key Vault & Configuration

1. **Key Vault Reference Syntax in App Settings**:
    - `@Microsoft.KeyVault(SecretUri=https://<vault-name>.vault.azure.net/secrets/<secret-name>/)`
    - `@Microsoft.KeyVault(VaultName=<vault-name>;SecretName=<secret-name>)`
2. **Key Rotation & Refresh**: Key Vault references automatically re-fetch updated secret values within 24 hours. To trigger an immediate refresh, update any app setting (e.g., touch a configuration value) or implement a sentinel key pattern with Azure App Configuration.
3. **Version Pinning**: To pin a specific secret version, append the version GUID to the URI (`https://<vault-name>.vault.azure.net/secrets/<secret-name>/<version-guid>`) or specify `SecretVersion=<version-guid>`.
4. **Authentication**: Enable System-Assigned or User-Assigned Managed Identity on the Function App and grant the identity the `Key Vault Secrets User` role on the Key Vault.
5. **Local Development**: Key Vault references (`@Microsoft.KeyVault(...)`) do **NOT** automatically resolve in `local.settings.json` during local execution (`func start`). For local dev, put actual secret values in `local.settings.json` or fetch secrets in code using `DefaultAzureCredential` from `azure-identity`.

## Identity via Storage (`AzureWebJobsStorage`)

1. **Runtime Storage Usage**: Azure Functions uses `AzureWebJobsStorage` for:
    - **Code Storage**: Deployment package storage for serverless execution.
    - **State & Coordination**: Storage blob leases ensure singleton execution (e.g., Timer Triggers fire on only one instance when scaled out).
    - **Internal Queues**: Managing execution retries, scale-out behavior, and Durable Functions orchestration state.
    - **Logging**: Temporary log buffers before ingestion into Application Insights.
2. **Connection Methods**:
    - **Connection String (Legacy / Local)**: `AzureWebJobsStorage = "DefaultEndpointsProtocol=https;AccountName=<account>;AccountKey=<key>;EndpointSuffix=core.windows.net"` or `"UseDevelopmentStorage=true"`.
    - **Identity-based Connection (Recommended)**: Configured using `AzureWebJobsStorage__accountName = <account_name>` (or `__blobServiceUri`, `__queueServiceUri`, `__tableServiceUri`). Uses Managed Identity without storing connection keys.
3. **Required Azure RBAC Data Plane Roles**:
    - `Storage Blob Data Contributor`: Required for blob read/write/delete access (deployment packages, state, blob triggers). *(Note: `Storage Account Contributor` is a Management Plane role and does NOT grant data plane access).*
    - `Storage Queue Data Contributor`: Required for queue triggers and runtime coordination.
    - `Storage Table Data Contributor`: Required for keys, locks, and Durable Functions storage tables.
4. **Secret Storage Setting**: Setting `"AzureWebJobsSecretStorageType": "Files"` in `local.settings.json` stores function auth keys in the local file system instead of Azure Blob Storage.

## Authentication & Authorization

1. **Authorization Levels (`auth_level`)**:
    - **Function key**: Scoped to a single function. Passed via `x-functions-key` header or `?code=` query parameter.
    - **Host key**: Scoped to all HTTP-triggered functions in the app.
    - **System key**: Used by runtime extensions (e.g., `mcp_extension` system key).
    - **Master key**: Administrative key that grants full access and overrides all other keys. Keep confidential.
2. **Code Examples**:
   ```python
   @app.route(route="classify", methods=["POST"], auth_level=func.AuthLevel.FUNCTION)
   def classify_document(req: func.HttpRequest) -> func.HttpResponse:
       # Requires function key or host key
       pass

   @app.route(route="health", methods=["GET"], auth_level=func.AuthLevel.ANONYMOUS)
   def health_check(req: func.HttpRequest) -> func.HttpResponse:
       return func.HttpResponse("OK", status_code=200)
   ```

   ```javascript
   app.http('HttpExample', {
       methods: ['GET', 'POST'],
       authLevel: 'anonymous',
       handler: HttpExample
   });
   ```

### Standard Azure RBAC Roles Summary
1. `Azure Service Bus Data Receiver` / `Azure Service Bus Data Sender`: Grants permission to receive/send Service Bus messages using Managed Identity.
2. `Storage Blob Data Contributor`, `Storage Queue Data Contributor`, `Storage Table Data Contributor`: Data-plane roles required on the Storage Account for `AzureWebJobsStorage`.
3. `Key Vault Secrets User`: Required on Key Vault for reading secrets via Managed Identity.

## Tips & Best Practices

1. **Azure Documentation & `host.json` Settings**:
    - Search for exact binding property names in `host.json` (e.g., `maxConcurrentCalls` for Service Bus triggers).
    - Reference: [Service Bus bindings for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus?tabs=isolated-process%2Cextensionv5&pivots=programming-language-csharp)
2. **Log Streaming**: On Linux Function Apps, Application Insights must be configured properly to stream live execution logs.
3. **Durable Functions**: Extension of Azure Functions for stateful workflows. Core components:
    - **Client Function (Starter)**: Triggers orchestrations from HTTP requests, timers, or queue events.
    - **Orchestrator Function**: Defines workflow logic in code (must be deterministic).
    - **Activity Function**: Executes individual steps/tasks (I/O, database access, API calls).
    - **Entity Functions**: Manages a small piece of durable state through explicit operations. Entities can help coordinate shared state, but an orchestrator and activities are sufficient for the document-processing scenario in this module.
4. **Durable patterns** (know which one a scenario describes):
    - **Function chaining**: A → B → C, the output of each step feeds the next.
    - **Fan-out/fan-in**: run N activities in parallel (e.g. embed 500 document chunks), then aggregate with `Task.WhenAll` / `context.task_all`.
    - **Async HTTP API**: the starter returns **202 Accepted** with a status-query URL, and the client polls. This solves the **230-second HTTP timeout**.
    - **Monitor**: a recurring check with a durable timer until a condition is met.
    - **Human interaction**: wait for an external event (approval) with a timeout (`wait_for_external_event` + a durable timer).
    - **Aggregator**: entity functions that collect events into state.
5. Orchestrator code must be **deterministic**: no `datetime.now()` (use `context.current_utc_datetime`), no direct I/O, no random values or GUIDs. Do I/O in **activities**. Orchestrators are **replayed** from history.
6. Storage backends: Azure Storage (default), MSSQL, Netherite, and the managed **Durable Task Scheduler** (recommended for high throughput).