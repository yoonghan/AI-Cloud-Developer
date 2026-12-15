# Azure Monitor

!!! tip "Exam objective"
    *Monitor and troubleshoot* (domain "Secure, monitor, and troubleshoot", 20–25%).
    Expect: Log Analytics workspace vs Application Insights, diagnostic settings, metric vs log alerts, action groups, DCR transformations, Container Apps / Functions / AKS logging, retention and cost. Practice: [Questions-Monitoring](../Exam_Preparation/Questions-Monitoring.md).

Read [link](https://yoonghan.github.io/AZ-104-Azure-Administrator-Associate/Monitoring/).

1. Azure Monitor can collect all metrics. I.e. metrics of every single VM can be shown under Azure Monitor.
2. Log Analytics have a subset "Log Workspace". This might be confusing but all the table & retention are stored here. So a table "dependencies" are alias to actual table "AppDependencies" in Log Workspace. 1 App Workspace can have many Insights but not the other way.

       ┌─────────────────────────────────────────────────────────┐
       │                      AZURE MONITOR                      │
       │                  (The Whole Ecosystem)                  │
       └────────────────────────────┬────────────────────────────┘
                                    │
                  ┌─────────────────┴─────────────────┐
                  ▼                                   ▼
        Application Insights                Other Sources (VMs,
        (Frontend Lens/APM)                 Kubernetes, Firewalls)
                  │                                   │
                  └─────────────────┬─────────────────┘
                                    │ (Streams logs to)
                                    ▼
                        Log Analytics Workspace
                          (Backend Database)

## Azure Monitor Workbooks
Azure Monitor Workbooks provide a flexible canvas for data analysis and the creation of rich visual reports within the Azure portal. They allow you to combine text, log queries (KQL), metrics, and parameters into interactive, shared reports.

- **Key Features:**
    - **Multi-Source Data Integration:** Pull data from Azure Resource Graph, Log Analytics, Metrics, Application Insights, and more into a single view.
    - **Interactive Visualizations:** Build charts, grids, honeycombs, maps, and flow diagrams that update dynamically based on user interaction or parameters.
    - **Collaborative Sharing:** Workbooks can be saved as Azure resources, shared with team members, and integrated directly into Azure Portal dashboards.
    - **Templates:** Azure provides a wide range of pre-built templates for common services (e.g., AKS, Key Vault, Storage) to start monitoring immediately.

## Azure Monitor metrics alerts
Metrics alerts in Azure Monitor provide a way to get notified when one of your resource metrics crosses a specified threshold. They operate on near real-time metric data and are highly responsive.

- **Key Features:**
    - **Static Thresholds:** Triggered when a metric value exceeds or falls below a fixed value (e.g., CPU Usage > 90%).
    - **Dynamic Thresholds:** Uses machine learning algorithms to learn the historical behavior of the metric and dynamically set thresholds, identifying anomalies (e.g., unusual spikes in traffic).
    - **Stateful Alerts:** Metric alerts are stateful, meaning they notify you when the alert fires and also send a resolution notification once the condition is no longer met.
    - **Action Groups:** When triggered, alerts can execute actions such as sending emails/SMS, calling Webhooks, triggering Azure Functions, Logic Apps, or Automation Runbooks.

## DCR (Data Collection Rules)
Data Collection Rules (DCR) define the ETL (Extract, Transform, Load) pipeline for telemetry data entering Azure Monitor. They specify exactly *what* data to collect, *how* to transform it, and *where* (destination) to send it.

- **Key Features:**
    - **Centralized Management:** Define collection settings once and apply them to multiple resources (e.g., virtual machines using the Azure Monitor Agent).
    - **Data Transformation (KQL-based):** Filter, mask, or enrich incoming data in-flight using a subset of Kusto Query Language (KQL) before it is written to the destination.
    - **Flexible Destinations:** Route data to Log Analytics Workspaces, Azure Monitor Metrics, Event Hubs, or Azure Storage.
    - **Use Cases:** Standardizing log collection across VM fleets, collecting custom log formats, and filtering out noisy events to save ingestion costs.

## Sampling (Container Apps / App Service auto-instrumentation)
1. This is the Application Insights agent-style sampling, separate from `sampling_ratio` in `configure_azure_monitor()` (see [Telemetry](Telemetry.md)). Rate-based sampling is expressed per second; the default depends on the language and version.
2. In the Azure Portal, go to your Container App -> Containers -> Edit and deploy -> Environment variables, and add:
- Name: APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE
- Value: 100 (to disable sampling and keep everything) or 50 (to keep 50% of traffic).

## Shared AKS.
1. The best way, unlike ACA or Function is to create an OTEL collector.
2. Use OTEL Collector to authenticate(if required) and send to application insights.

## Data platform: the two kinds of data
Kind | Store | Query | Characteristics
--- | --- | --- | ---
Metrics | Azure Monitor metrics database | Metrics Explorer, metric alerts | Numeric, lightweight, near real time, kept **93 days** by default
Logs | Log Analytics workspace | KQL, log search alerts | Rich records, flexible, retention is configurable per table

1. Platform metrics are collected automatically and free. Resource **logs** are **not** collected until you create a **diagnostic setting**.
2. **Diagnostic setting** = pick a resource, pick log categories and metrics, pick destinations: Log Analytics workspace, Storage account (cheap archive), Event Hub (stream to other tools), or partner solution. You can have several destinations.
3. **Activity log** = control-plane events (who created or deleted what). It is subscription-level and needs a diagnostic setting to be kept beyond 90 days.
4. Logs reach the workspace in either **Azure diagnostics** mode (all in `AzureDiagnostics`) or **resource-specific** mode (dedicated tables). Prefer resource-specific.
5. Application Insights **workspace-based**: telemetry is stored in your Log Analytics workspace tables (`AppRequests`, `AppDependencies`, `AppExceptions`, `AppTraces`, `AppMetrics`). Classic Application Insights is retired.

## Log Analytics workspace
1. **Retention**: default 30 days interactive (up to 730), then optional long-term (archive) retention up to 12 years. Application Insights tables (`App*`) keep **90 days** at no extra charge. Set retention **per table**.
2. **Table plans**: *Analytics* (full KQL, alerts, default), *Basic* (cheap, limited KQL, short retention, no alerts), *Auxiliary* (very cheap, for high-volume, rarely queried data).
3. **Pricing**: per GB ingested. Control cost by: filtering in a DCR transformation, sampling, a **daily cap** (data after the cap is dropped), commitment tiers and Basic logs.
4. **Access control**: workspace-context (all tables) or resource-context (just the logs of resources you can access). Built-in roles: Log Analytics Reader, Log Analytics Contributor, Monitoring Reader, Monitoring Contributor, Monitoring Metrics Publisher (send telemetry).
5. **Cross-workspace queries**: `workspace("name").AppRequests` or `app("name")` for an Application Insights resource.

## Alerts
Type | Based on | State | Typical use
--- | --- | --- | ---
Metric alert | Platform or custom metric | Stateful (fired, then resolved) | CPU > 80%, replicas at max, 5xx count
Log search alert | KQL result (count, measure) | Fires each evaluation; can auto-resolve | Error pattern, missing heartbeat, token usage
Activity log alert | Control-plane event | Event | Resource deleted, role assignment changed
Smart detection | Application Insights anomalies | Automatic | Sudden rise in failure rate

1. An alert rule has: **scope** (resource), **condition** (signal and logic), **action group**, and details (severity 0 to 4, where 0 is critical).
2. **Metric alert** settings: **evaluation frequency** (how often it runs) and **window size** (look-back period). Static threshold, or **dynamic threshold** (learns the pattern, needs sensitivity setting). Can monitor multiple resources of the same type and splits by dimension.
3. **Action group** = who or what to notify: email, SMS, push, voice, webhook, Azure Function, Logic App, Automation runbook, ITSM, Event Hub. One action group can be reused by many alert rules.
4. **Alert processing rules** (formerly action rules) suppress or add action groups, for example during planned maintenance. They don't change whether the alert fires.
5. To alert on a **rate that sampling would distort**, use metrics (pre-aggregated), not counts of sampled rows.

## Azure services: where do the logs go?
Service | Logs and how to read them
--- | ---
Container Apps | Environment sends logs to Log Analytics (or Azure Monitor, or none). **Console logs** (`ContainerAppConsoleLogs_CL`) = stdout/stderr of your container. **System logs** (`ContainerAppSystemLogs_CL`) = platform events (image pull, probes, revisions, scaling). `az containerapp logs show -n app -g rg --follow`. Optional managed OpenTelemetry agent can forward traces, metrics and logs to Application Insights or an OTLP endpoint
Functions | Set `APPLICATIONINSIGHTS_CONNECTION_STRING` app setting. Tune `host.json` `logging` (log levels and sampling). Streaming logs and Live Metrics for quick checks
App Service | Application Insights (codeless for .NET, Java, Node; use the SDK/distro for Python), plus App Service logs (application logging, web server logging, `AppServiceHTTPLogs`, `AppServiceConsoleLogs`) via diagnostic settings, and Log stream
AKS | Container insights (Azure Monitor Agent, `ContainerLogV2`, `KubePodInventory`), Prometheus metrics (managed Prometheus) with Managed Grafana. Quick checks: `kubectl logs`, `kubectl describe pod`, `kubectl get events`
Azure OpenAI / Foundry | Diagnostic settings (request and response logs, `AzureDiagnostics` or resource-specific tables) and platform metrics (for example token usage, latency, 429 throttling); application-level traces via OpenTelemetry
Cosmos DB / PostgreSQL / Redis | Diagnostic settings for query logs, plus metrics such as RU consumption, 429 count, CPU, connections, cache hit rate
Service Bus / Event Grid | Metrics (active messages, dead-letter count, delivery failures) and diagnostic logs

## Troubleshooting approach (what to check first)
1. **Symptom is an HTTP error or latency**: Application Insights **Failures** and **Performance** blade, then **End-to-end transaction** to find the failing dependency span.
2. **App won't start or restarts**: platform logs first (Container Apps system logs, `kubectl describe pod`, App Service log stream), then console logs.
3. **Throttling (429)**: metrics for the target service (Cosmos RU, Azure OpenAI tokens per minute, Key Vault requests). Fix with back-off, caching or more capacity.
4. **Authentication failures (401/403)**: check the managed identity, the role assignment (data-plane vs control-plane) and propagation delay (up to a few minutes).
5. **Missing data in Log Analytics**: diagnostic setting not created, wrong category, table retention, or the ingestion delay.
6. **Want to know who changed something**: Activity log.

## Other features
1. **Managed Grafana / Managed Prometheus**: Prometheus metrics for AKS and apps, dashboards in Grafana. Choose Prometheus for Kubernetes metrics at scale.
2. **Dashboards vs Workbooks**: dashboards are tiles pinned from many sources; workbooks are interactive reports with parameters and KQL.
3. **Azure Monitor Agent (AMA)** replaces the older Log Analytics agent (MMA). It is configured with DCRs and a DCR association to each machine.
4. **Availability tests**: *standard* tests (HTTP, multiple locations) replace the retired URL ping test. Alert on test failure.
