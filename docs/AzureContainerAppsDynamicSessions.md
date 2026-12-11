# Azure Container Apps Dynamic Sessions

!!! tip "Module"
    **Run AI-generated code securely in Azure Container Apps dynamic sessions.** You will need it when an LLM or agent writes code (Python, JS, shell) and you have to **run it without trusting it**.

## Overall (TL;DR)
1. **Problem**: an LLM writes code such as `pandas` analysis, chart generation or math. Running it in *your* app container is dangerous, because the code could read your secrets, env vars and files, or call the internet.
2. **Solution**: send the code to a **dynamic session**. It is a **Hyper-V isolated sandbox** taken from a **pre-warmed session pool**. It starts in milliseconds, runs the code, returns the result, and is **destroyed** after a cooldown.
3. Think of it as "**code interpreter as a service**". It is the same idea as ChatGPT's code interpreter, hosted in your subscription.
4. Key words to recognise in a question: *untrusted code*, *LLM-generated code*, *sandbox*, *strong isolation*, *per-user isolation*, *sub-second start*. The answer is **ACA dynamic sessions** (not ACI, not a plain container app, not Functions).

```mermaid
flowchart LR
    U[User] --> A[Your AI app / agent<br/>Container App]
    A -->|1. prompt| L[LLM<br/>Azure OpenAI / Foundry]
    L -->|2. generated code| A
    A -->|3. POST code + identifier<br/>Bearer token aud=dynamicsessions.io| P[Session pool<br/>management endpoint]
    P --> S1[Session user-1<br/>Hyper-V sandbox]
    P --> S2[Session user-2<br/>Hyper-V sandbox]
    P -.-> R[Ready / pre-warmed<br/>sessions]
    S1 -->|4. stdout / result / files| A
```

## Key concepts
| Concept | Meaning |
| --- | --- |
| **Session pool** | Azure resource (`Microsoft.App/sessionPools`). It keeps a set of **pre-warmed, unallocated** sessions ready. |
| **Session** | One ephemeral, isolated sandbox. It is allocated when a request arrives with a new **identifier**. |
| **Identifier** | A string **you** choose, unique within the pool (user ID, conversation ID, tenant ID). The same identifier returns the same session, so state is kept between calls. A new identifier gets a new session. |
| **Pool management endpoint** | The single URL your app calls. The path after it is routed to the session. |
| **Cooldown period** | Idle time before the session is destroyed. Every request **resets** the timer. |

!!! warning "Identifier is sensitive"
    Anyone who knows an identifier can reach that session and its files. **Your app** must make sure user A can never send user B's identifier. Never take the identifier straight from user input. Map it on the server side (for example, a hash of the authenticated user ID).

## Session pool types
| | **Code interpreter** | **Custom container** |
| --- | --- | --- |
| Image | Built in by Microsoft, nothing to build | **Your own** image (ACR or another registry) |
| `--container-type` | `PythonLTS`, `NodeLTS`, `Shell` | `CustomContainer` |
| Environment | Not needed | Needs a **workload profiles** ACA environment (`--environment`) |
| API | Fixed REST API (execute code, files) | **Your own** HTTP API on `--target-port` |
| Ready sessions | Managed by platform | You set `--ready-sessions` |
| Lifecycle | `Timed` | `Timed` or `OnContainerExit` |
| Logs | No Log Analytics session logs (metrics come back in response headers) | `AppEnvSessionConsoleLogs`, `AppEnvSessionLifecycleLogs`, `AppEnvSessionPoolEvents` |
| Billing | Per session duration | Per resources the pool consumes |
| Use when | LLM-generated Python/JS, data analysis, charts | You need extra libraries, another language or runtime, or a custom tool server |

1. Python code interpreter sessions come with common packages preinstalled: **NumPy, pandas, scikit-learn**, matplotlib and others.
2. Custom containers can use **health probes** (`Liveness`, `Startup`). Unhealthy ready instances are replaced.
3. Custom container image is **cached** at pool create or update. To change it, push a **new unique tag** and update the pool. Don't reuse `latest`.

## Security and isolation
1. Every session runs inside its own **Hyper-V boundary**. Sessions are isolated from each other and from the host. This is stronger than normal container isolation, which uses a shared kernel.
2. **Network egress**: `--network-status`
    - `EgressDisabled` (**default**): the code cannot reach the internet. This is safest, so use it for LLM code.
    - `EgressEnabled`: the code can call out (for example `pip install` or calling APIs). Enable it only if needed.
3. Design rule from the docs: *"Assume the code is malicious and has full access to the container, including its environment variables, secrets and files."* Don't put secrets in session env vars that the generated code shouldn't see.
4. Sessions are **ephemeral**. Files and variables disappear when the session is destroyed. Copy out anything you need to keep.

## Lifecycle
1. **Timed** (default, all pool types): the session is destroyed after `cooldownPeriodInSeconds` of no activity.
    - `--cooldown-period` range is **300–3600 s**. Each API call resets the timer.
2. **OnContainerExit** (custom containers): the session lives until the container process exits, or until `maxAlivePeriodInSeconds` is reached.
3. **Max sessions**: `--max-sessions` caps concurrent sessions. Code interpreter max is **600**.
4. **Ready sessions**: `--ready-sessions` (custom only) is how many pre-warmed sessions to keep. Raise it if sessions are allocated faster than the pool refills (cold start).

```json
"dynamicPoolConfiguration": {
  "lifecycleConfiguration": {
    "lifecycleType": "Timed",
    "cooldownPeriodInSeconds": 600
  }
}
```

## Authentication
1. Calls to the pool management endpoint need a **Microsoft Entra ID bearer token**:
    - Token **audience** is `https://dynamicsessions.io`
    - The caller (ideally your app's **managed identity**) needs the role **Azure ContainerApps Session Executor** on the session pool.
2. No keys or connection strings. It is Entra only.
3. Framework integrations (LangChain, LlamaIndex, Semantic Kernel) get the token for you through `DefaultAzureCredential`.

```bash
# give the app's managed identity rights to run sessions
az role assignment create \
    --role "Azure ContainerApps Session Executor" \
    --assignee <APP_PRINCIPAL_ID> \
    --scope <SESSION_POOL_RESOURCE_ID>

# get a token manually (testing)
az account get-access-token --resource https://dynamicsessions.io --query accessToken -o tsv
```

## Create a session pool (CLI)
```bash
az extension add --name containerapp --upgrade --allow-preview true -y

# 1) Code interpreter (Python) pool
az containerapp sessionpool create \
    --name my-session-pool \
    --resource-group rg-ai \
    --location westus2 \
    --container-type PythonLTS \
    --max-sessions 100 \
    --cooldown-period 300 \
    --network-status EgressDisabled

# 2) Custom container pool (needs a workload-profiles environment)
az containerapp sessionpool create \
    --name my-custom-pool \
    --resource-group rg-ai \
    --environment my-aca-env \
    --container-type CustomContainer \
    --image myregistry.azurecr.io/my-sandbox:1.0 \
    --registry-server myregistry.azurecr.io \
    --cpu 0.25 --memory 0.5Gi \
    --target-port 80 \
    --cooldown-period 300 \
    --network-status EgressDisabled \
    --max-sessions 10 \
    --ready-sessions 5 \
    --env-vars "key1=value1"

# get the endpoint your app calls
az containerapp sessionpool show -n my-session-pool -g rg-ai \
    --query "properties.poolManagementEndpoint" -o tsv
```
Other subcommands: `az containerapp sessionpool list | update | delete`.

## Calling the session (REST, code interpreter)
Endpoint formats:

- Code interpreter: `https://<region>.dynamicsessions.io/subscriptions/<sub>/resourceGroups/<rg>/sessionPools/<pool>`
- Custom container: `https://<pool>.<env-id>.<region>.azurecontainerapps.io`

Every call needs `Authorization: Bearer <token>`, `api-version=...` and `identifier=<session-id>`.

```http
POST {endpoint}/executions?api-version=2025-10-02-preview&identifier=user-123
Authorization: Bearer <token>
Content-Type: application/json

{
  "properties": {
    "codeInputType": "inline",
    "executionType": "synchronous",
    "code": "import pandas as pd\nprint(pd.__version__)"
  }
}
```

| Action | Call |
| --- | --- |
| Execute code | `POST /executions` (older API: `POST /code/execute`) |
| Upload file | `POST /files` (multipart, field `file`). Saved to **`/mnt/data`** |
| List files | `GET /files` |
| Download file | `GET /files/{name}/content` |
| Get session | `GET /session?identifier=...` |
| Delete session | `DELETE /session?identifier=...` (custom: `POST /.management/stopSession`) |
| List sessions | `GET /listSessions` (custom: `POST /.management/listSessions`) |

!!! note "API versions move"
    The docs show both `2024-02-02-preview` (`code/execute`, `files/upload`) and `2025-10-02-preview` (`executions`, `files`). For the exam, remember the **concepts**: POST code plus an identifier, files live in `/mnt/data`, and the token audience is `dynamicsessions.io`. The exact path is less important.

Custom containers: everything after the endpoint is forwarded to **your** container's HTTP server (for example `POST {endpoint}/run?identifier=abc`).

## Limits
1. Max **220 seconds** per code execution.
2. File upload max **128 MB** (HTTP 413 above that).
3. Max **600** concurrent sessions for a code interpreter pool.
4. Cooldown **300–3600 s**.

## Framework integration
| Framework | Package / tool |
| --- | --- |
| LangChain | `langchain-azure-dynamic-sessions` → `SessionsPythonREPLTool(pool_management_endpoint=...)` |
| LlamaIndex | `llama-index-tools-azure-code-interpreter` → `AzureCodeInterpreterToolSpec` |
| Semantic Kernel | `semantic-kernel` → `SessionsPythonTool` plugin |

```python
from langchain_azure_dynamic_sessions import SessionsPythonREPLTool

tool = SessionsPythonREPLTool(pool_management_endpoint=POOL_ENDPOINT)
# give `tool` to the agent; the LLM decides to call it and the code runs in the sandbox
tool.invoke("1 + 1")
```

## Typical exam traps
| Scenario | Answer |
| --- | --- |
| Run LLM-generated Python safely, per user, starts fast | Dynamic sessions, **code interpreter** pool (`PythonLTS`) |
| Need a library or runtime the built-in pool lacks | **Custom container** session pool |
| Generated code must **not** reach the internet | `--network-status EgressDisabled` (the default) |
| App gets 401/403 calling the pool | Missing **Azure ContainerApps Session Executor** role, or token not for `https://dynamicsessions.io` |
| Keep variables/files between a user's prompts | Reuse the **same identifier** within the cooldown period |
| Users must not see each other's files | A different identifier per user, generated on the **server side** |
| Sessions slow to start under burst load | Increase `--ready-sessions` (custom) |
| Long-running job > 220 s | Not a code interpreter fit. Use a custom container with `OnContainerExit`, or a Container Apps **Job** |
| Where are uploaded files? | `/mnt/data` |
| "Use ACI to sandbox each request" | Distractor: ACI is slow to start (seconds to minutes), has no pre-warmed pool and no per-session routing |

## References
1. [Dynamic sessions overview](https://learn.microsoft.com/en-us/azure/container-apps/sessions)
2. [Code interpreter sessions](https://learn.microsoft.com/en-us/azure/container-apps/sessions-code-interpreter)
3. [Custom container sessions](https://learn.microsoft.com/en-us/azure/container-apps/sessions-custom-container)
4. [Session pools](https://learn.microsoft.com/en-us/azure/container-apps/session-pool)
