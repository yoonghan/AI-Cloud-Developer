# Open telemetry

!!! tip "Exam objective"
    *Monitor and troubleshoot AI apps with OpenTelemetry and Application Insights* (domain "Secure, monitor, and troubleshoot", 20–25%).
    Expect: `configure_azure_monitor()`, span kind to table mapping, sampling (`sampling_ratio`, `traces_per_second`, `itemCount`), cloud role name, context propagation, Entra-only ingestion, KQL. Practice: [Questions-Monitoring](../Exam_Preparation/Questions-Monitoring.md).

## Span
1. Trace ID: A globally unique identifier shared by all spans in the same trace. This ID links every operation in the request flow together.
2. Span ID: A unique identifier for this specific span within the trace.
3. Parent span ID: The span ID of the parent operation that initiated this span. Root spans don't have a parent.
4. Name: A descriptive label for the operation the span represents.
5. Start and end timestamps: The precise timing of the operation, which determines its duration.
6. Attributes: Key-value pairs that provide additional context about the operation, such as the HTTP method, URL, status code, or custom data like a model name.
7. Status: Indicates whether the operation succeeded or failed.

## Tracing
1. OpenTelemetry uses the W3C TraceContext standard to propagate context through HTTP headers. 
2. _traceparent_ header contains the trace ID and the calling span's ID split by hyphen. (e.g. 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01)
    * Version (00): The trace context format version.
    * Trace ID: A 32-character hexadecimal string that uniquely identifies the trace.
    * Parent span ID: A 16-character hexadecimal string identifying the calling span.
    * Trace flags (01): Indicates the trace is sampled.
3. _tracestate_ header contains additional tracing information that can be used by other tracing systems.

## Application Insight
OpenTelemetry concept | Python equivalent | Application Insights term
--- | --- | --- 
Tracer | trace.get_tracer("name") | N/A (instrumentation source)
Span | opentelemetry.trace.Span | Request or Dependency
Server Span | SpanKind.SERVER | Request
Client Span | SpanKind.CLIENT | Dependency
Internal Span | SpanKind.INTERNAL | Dependency
Consumer Span | SpanKind.CONSUMER | Request
Producer Span | SpanKind.PRODUCER | Dependency
Trace ID | span.get_span_context().trace_id | Operation ID
Span ID | span.get_span_context().span_id | ID or Operation Parent ID. Derives from Trace.
Span Attributes | span.set_attribute() | customDimensions. Derives from Span

## Cloud role name
1. Required 'service.name' + 'service.namespace'. Optional 'service.instance.id'
2. Possible also with environment variables:
```bash
export OTEL_SERVICE_NAME="embedding-service"
export OTEL_RESOURCE_ATTRIBUTES="service.namespace=rag-pipeline,service.instance.id=embedding-instance-1"
```

## Span types
- SpanKind.SERVER: Represents an incoming request handled by the service. Application Insights maps these spans to the requests table.
- SpanKind.CLIENT: Represents an outgoing call to an external service or resource. Application Insights maps these spans to the dependencies table.
- SpanKind.INTERNAL: Represents an internal operation within the service that doesn't cross process boundaries. Application Insights maps these spans to the dependencies table. This is the default when no kind is specified.
- SpanKind.PRODUCER: Represents a span that initiates an asynchronous operation, such as sending a message to a queue. Application Insights maps these spans to the dependencies table.
- SpanKind.CONSUMER: Represents a span that processes an asynchronous operation, such as receiving a message from a queue. Application Insights maps these spans to the requests table.
```python
with tracer.start_as_current_span("CallLlmApi", kind=SpanKind.CLIENT) as span: # In python "with" can help capture errors automatically.
    span.set_attribute("llm.provider", "azure-openai")
    span.set_attribute("llm.model", "gpt-4o")
    # LLM API call logic
    response = call_llm(prompt)
    span.set_attribute("llm.response_tokens", response.usage.completion_tokens)
```
- *Active* Span vs Span, both are the same, it's just that *active* span automatically copies parent span's attributes(except span kind). Normal span need to include parentId. So it is more convenient to use in nested calls.
```python
with tracer.start_as_current_span("parent") as parent_span:
    with tracer.start_span("child") as child_span:
        # child_span automatically inherits attributes from parent_span
        pass
```

## Sampling
1. Fixed-percentage sampling: Collects a fixed fraction of all traces. You specify a ratio between 0.0 and 1.0 where 0.1 means approximately 10% of traces are sampled.
2. Rate-limited sampling: Caps the number of traces collected per second. You specify the maximum traces per second, such as 1.5 for approximately one and a half traces per second.
```python
# Code fragment - focus on configuring sampling via configure_azure_monitor()
from azure.monitor.opentelemetry import configure_azure_monitor

# Fixed-percentage sampling: sample approximately 10% of traces
configure_azure_monitor(
    sampling_ratio=0.1,
)

# Rate-limited sampling: sample approximately 1.5 traces per second
# configure_azure_monitor(
#     traces_per_second=1.5,
# )
```
```bash
# Fixed-percentage sampling at approximately 10%
export OTEL_TRACES_SAMPLER="microsoft.fixed_percentage"
export OTEL_TRACES_SAMPLER_ARG=0.1
```

## Offline
1. Use Azure Monitor, The Azure Monitor exporter caches telemetry locally when the application loses connectivity to the Application Insights ingestion endpoint and retries sending for up to 48 hours. 
```python
# Code fragment - focus on configuring offline storage directory
from azure.monitor.opentelemetry import configure_azure_monitor

configure_azure_monitor(
    storage_directory="/var/telemetry/rag-pipeline",
)
```

## Application Insight
1. Store opentelemetry
2. To query:
```sql
requests
| where timestamp > ago(1h)
| project timestamp, name, duration, success, cloud_RoleName
| order by timestamp desc
| take 20
```
3. Security. Go to the Application Insights resource and set "Disable local authentication" to True. (This immediately blocks all Connection String-only traffic). Requires RBAC.
4. You always send to azure monitor.
```yaml
exporters:
  azuremonitor: # There is no 'applicationinsights' exporter. Application Insights is a feature of Azure Monitor, so the exporter is 'azuremonitor'.
    connection_string: "InstrumentationKey=12345..."    
```
5. Sampling, why item(count)
```
In the Azure Portal, go to your Container App -> Containers -> Edit and deploy -> Environment variables, and add:

Name: APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE

Value: 100 (to disable sampling and keep everything) or 50 (to keep 50% of traffic).
```

## Others
1. Monkey patching = auto instrumentation. E.g. import a otel http library and any http calls are logged automatically.
2. Application Map is only Macro view. Doesn't show spans.
3. To see Span, look in Performance (under Investigation) blade.
4. The "Missing Child Span" Mystery. The short answer is NO. Reducing your sampling ratio will never result in a broken trace or a missing child span. You will never see an activeSpan floating in the void without its parent.
5. Sampling type. Can use OTEL_TRACES_SAMPLER_ARG + OTEL_TRACES_SAMPLER
    - maxTracesPerSecond: 10 (rate limiting by time)
    - samplingRatio: 0.1 (default is 1.0), uses complex hash to know when to sample; statistically 10 in 100.

## Sampling
1. Using sum(itemCount), not count() when using sampling count in Application Insight.

```sql
exceptions
| summarize 
    StoredRows_Count = count(), 
    ActualExceptions_Sum = sum(itemCount)


requests
| where timestamp > ago(24h)
| summarize 
    StoredRequests_Count = count(), 
    ActualRequests_Sum = sum(itemCount) 
    by success
```

How Sampling Changes the Math
When your application generates high volumes of telemetry, Application Insights uses sampling to reduce costs and network traffic. This means it doesn't send every single exception to the cloud. Instead, it drops some events and only keeps a representative sample.

To make up for the dropped data, Application Insights automatically calculates a weight for the events it does keep and stores that weight in a property called itemCount.

For example, if your sampling rate is 10% (meaning 9 out of 10 exceptions are discarded):

The 1 exception that actually gets saved to your Log Analytics workspace will have an itemCount of 10.

This tells the system: "This single row represents 10 exceptions that actually occurred."

Comparing the Approaches
Because of this mechanism, the two KQL functions do very different things:

count() counts the rows in the database. If 100 exceptions occurred but your sampling rate is 10%, count() will return 10. It only tells you how many records were physically stored, ignoring the dropped data.

sum(itemCount) counts the actual events. It adds up the representative weights. In that same scenario, it adds up the itemCount of 10 for each of the 10 stored rows (10 x 10), returning 100. This gives you the accurate, real-world total of exceptions that your application threw.

(Note: If sampling is completely disabled, itemCount is simply 1 for every record, meaning count() and sum(itemCount) will return the exact same number.)

## Getting started (Python)
1. Install: `pip install azure-monitor-opentelemetry`. Call `configure_azure_monitor()` **once, as early as possible** (before importing/creating the web app), so auto-instrumentation can patch libraries.
2. The connection string comes from the `connection_string` argument or the `APPLICATIONINSIGHTS_CONNECTION_STRING` environment variable. Prefer the connection string over the old instrumentation key alone (the key alone is legacy; the connection string also carries the ingestion endpoint).
3. It configures all three signals at once: **traces** (spans), **metrics** and **logs**.
```python
from azure.monitor.opentelemetry import configure_azure_monitor
from azure.identity import ManagedIdentityCredential

configure_azure_monitor(
    connection_string="InstrumentationKey=...;IngestionEndpoint=https://...",  # or env var
    credential=ManagedIdentityCredential(),   # Entra auth (needs 'Monitoring Metrics Publisher')
    sampling_ratio=0.5,
    enable_live_metrics=True,
    # disable_offline_storage=True,
    # instrumentation_options={"flask": {"enabled": False}},
)
```
4. Auto-instrumented out of the box: Django, Flask, FastAPI, requests, urllib/urllib3, psycopg2, Azure SDK. Disable one with `instrumentation_options` or the env var `OTEL_PYTHON_DISABLED_INSTRUMENTATIONS=flask,requests`.
5. Classic Application Insights SDKs (`applicationinsights`, OpenCensus) are **retired**. The answer for a new Python app is always the Azure Monitor OpenTelemetry distro.
6. Application Insights must be **workspace-based** (data lives in a Log Analytics workspace). Classic resources are retired.

## The three signals and where they land
Signal | How you create it in Python | Application Insights table (workspace table)
--- | --- | ---
Request (SERVER / CONSUMER span) | auto, or `start_as_current_span(kind=SERVER)` | `requests` (`AppRequests`)
Dependency (CLIENT / PRODUCER / INTERNAL span) | auto for HTTP/DB, or `start_as_current_span(kind=CLIENT)` | `dependencies` (`AppDependencies`)
Log message | `logging.getLogger().info(...)` | `traces` (`AppTraces`)
Exception | `logger.exception(...)` or `span.record_exception(e)` | `exceptions` (`AppExceptions`)
Custom metric | `meter.create_counter("tokens")` | `customMetrics` (`AppMetrics`)
Custom event | log record with the `microsoft.custom_event.name` attribute | `customEvents` (`AppEvents`)
Browser page view | JavaScript SDK (not OpenTelemetry Python) | `pageViews` (`AppPageViews`)
Availability test result | Availability test (use *standard* tests; the old URL ping test is retired) | `availabilityResults` (`AppAvailabilityResults`)

!!! warning "Trap"
    Spans are **not** in `traces`. The `traces` table is for **log messages**. Questions often try this.

```python
import logging
from opentelemetry import trace, metrics

tracer = trace.get_tracer(__name__)
meter = metrics.get_meter(__name__)
token_counter = meter.create_counter("llm.tokens", unit="token")
logger = logging.getLogger(__name__)

with tracer.start_as_current_span("rag.retrieve") as span:
    try:
        docs = search(query)
        span.set_attribute("rag.docs", len(docs))
        token_counter.add(usage.total_tokens, {"model": "gpt-4o"})
    except Exception as e:
        span.record_exception(e)                          # -> exceptions table
        span.set_status(trace.Status(trace.StatusCode.ERROR))
        logger.exception("retrieval failed")             # -> traces + exceptions
        raise
```

## Telemetry for AI / LLM calls
1. OpenTelemetry has **GenAI semantic conventions**: attributes such as `gen_ai.system`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `gen_ai.operation.name`. Using the standard names lets tools and dashboards understand the data.
2. Instrumentation for OpenAI-style clients (for example the OpenAI/Azure OpenAI instrumentor) creates a CLIENT span per call, which ends up in `dependencies` with the attributes in `customDimensions`.
3. **Prompt and completion content is sensitive.** Message content capture is opt-in (for example `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true`). Leave it off in production unless needed, or mask it with a DCR transformation.
4. Typical questions: "find the slowest LLM calls" (KQL on `dependencies` ordered by `duration`), "track token cost per user" (custom metric/attribute), "tag calls by model".
```sql
dependencies
| where timestamp > ago(1d) and customDimensions["gen_ai.request.model"] != ""
| extend model = tostring(customDimensions["gen_ai.request.model"]),
         outTokens = toint(customDimensions["gen_ai.usage.output_tokens"])
| summarize calls = sum(itemCount), p95 = percentile(duration, 95), tokens = sum(outTokens) by model
```

## Context propagation across boundaries
1. HTTP: W3C `traceparent` and `tracestate` are injected and extracted **automatically** by instrumented clients and servers. Other W3C format: `baggage` carries key-value pairs for downstream services.
2. Messaging (Service Bus, Event Hubs, Storage Queue, Kafka) and other custom carriers: you may need to do it yourself.
```python
from opentelemetry import propagate, trace
from opentelemetry.trace import SpanKind

# Producer
carrier = {}
with tracer.start_as_current_span("send", kind=SpanKind.PRODUCER):
    propagate.inject(carrier)                  # adds traceparent
    message.application_properties = carrier

# Consumer
ctx = propagate.extract(message.application_properties)
with tracer.start_as_current_span("process", context=ctx, kind=SpanKind.CONSUMER):
    handle(message)
```
3. A **link** (`Link`) connects spans that are related but not parent/child (for example a batch consumer processing many messages).
4. Sampling is decided once at the root and propagated, which is why a trace is kept or dropped as a whole.

## Sampling summary
Item | Fixed-percentage | Rate-limited
--- | --- | ---
Python argument | `sampling_ratio=0.1` | `traces_per_second=1.5`
Env variables | `OTEL_TRACES_SAMPLER=microsoft.fixed_percentage`, `OTEL_TRACES_SAMPLER_ARG=0.1` | `OTEL_TRACES_SAMPLER=microsoft.rate_limited`, `OTEL_TRACES_SAMPLER_ARG=1.5`
Behaviour | Fraction of traffic (0.0 to 1.0) | Constant cap per second
Good for | Steady traffic | Bursty traffic, cost control

1. Defaults differ by language and version (the .NET distro defaults to a rate limit, Python used to keep everything). Read the version you use; the exam focuses on the two modes and their arguments.
2. Sampling applies to **traces** (requests, dependencies, exceptions linked to them). Metrics are **pre-aggregated** and are not reduced by sampling, so metric counts stay accurate. Use metrics (not sampled rows) for alerting on rates.
3. The old Application Insights **adaptive** sampling and `APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE` belong to the Application Insights auto-instrumentation agents (Container Apps and App Service "codeless"), not to `configure_azure_monitor()`.
4. Azure Functions (host.json) has its own sampling: `logging.applicationInsights.samplingSettings` with `isEnabled`, `maxTelemetryItemsPerSecond` and `excludedTypes` (for example `"Request"` so requests are never sampled).

## Security and access
1. Disable local auth (see Application Insights above). The role to **send** telemetry is **Monitoring Metrics Publisher**. Pass `credential=` to `configure_azure_monitor`.
2. Roles to **read**: Monitoring Reader (metrics, alerts, Application Insights data), Log Analytics Reader (query workspace), Application Insights Component Contributor (manage the resource).
3. **Do not log PII or secrets**: add attributes carefully, avoid logging full prompts, and use a DCR transformation to mask data. Telemetry can be exported out with queries, so treat the workspace as sensitive.
4. Private network: **Azure Monitor Private Link Scope (AMPLS)** keeps ingestion and queries on a private network. Cost control: **daily cap** on the workspace or the resource, and reduce volume with sampling.
5. Connection string is not a strong secret (it identifies the destination), but with local auth enabled anyone who has it can send data. Disabling local auth is the fix.

## Troubleshooting: no telemetry appears
1. Wrong or missing connection string (check `APPLICATIONINSIGHTS_CONNECTION_STRING`).
2. `configure_azure_monitor()` called **after** the libraries were imported or the app was created, so auto-instrumentation didn't patch them.
3. Local auth disabled but no credential passed (HTTP 401/403 on ingestion) or the identity lacks **Monitoring Metrics Publisher**.
4. Network blocked (firewall, AMPLS without access) → data is kept in offline storage for retry (up to 48 hours) and then lost.
5. Sampling too aggressive, or the daily cap was reached.
6. Ingestion delay: Application Insights shows data within seconds to a few minutes; Log Analytics queries can lag a few minutes more. **Live Metrics** is real time (no ingestion delay).
7. Short-lived processes (jobs, Functions) may exit before the batch exporter flushes. Flush or shut down the providers before exit.

## Application Insights portal features
Feature | Use it for
--- | ---
Live Metrics | Real-time rate, failures and CPU, no ingestion delay. Test a deployment
Application Map | Macro view of services and call failures (uses `cloud_RoleName`). No spans
Transaction search / End-to-end transaction | Find one request and see its full trace (spans and exceptions)
Failures | Failed requests, dependencies and exceptions grouped by operation
Performance | Slowest operations, drill down to spans and dependency timing
Availability | Standard tests from multiple locations, alert on failure
Smart detection | Automatic anomaly alerts (failure rate, response time)
Logs | KQL against the workspace
Workbooks | Reusable interactive reports

## KQL cheat sheet for the exam
Query shape: table, then pipe `|` through operators, top to bottom.

Operator | Purpose | Example
--- | --- | ---
`where` | filter | `where success == false and resultCode startswith "5"`
`project` / `project-away` | pick or drop columns | `project timestamp, name, duration`
`extend` | add computed column | `extend slow = duration > 2000`
`summarize` | aggregate | `summarize count(), avg(duration) by name`
`bin()` | bucket time or numbers | `by bin(timestamp, 5m)`
`order by` / `sort by` | sort (descending by default) | `order by timestamp desc`
`take` / `limit` | any N rows (no order) | `take 20`
`top N by` | N largest | `top 10 by duration desc`
`distinct` / `dcount()` | unique values | `summarize dcount(user_Id)`
`join` | combine tables (default `innerunique`) | `requests | join kind=inner (exceptions) on operation_Id`
`union` | stack tables | `union requests, dependencies`
`let` | variable or reusable subquery | `let window = 1h;`
`render` | chart | `render timechart` (or `barchart`, `piechart`)
`make-series` | time series with gaps filled | `make-series n=count() default=0 on timestamp step 5m`
`parse_json()` / `tostring()` / `toint()` | work with `customDimensions` | `tostring(customDimensions["gen_ai.request.model"])`
`arg_max()` | latest row per group | `summarize arg_max(timestamp, *) by cloud_RoleInstance`
`percentile()` | percentiles | `percentile(duration, 95)`
`ago()` / `between` | time ranges | `where timestamp > ago(1h)`

1. **Filter by time first.** It is the cheapest filter and reduces the data scanned.
2. `has` matches whole terms and is faster and indexed; `contains` matches substrings and is slower. `==` is exact and case-sensitive, `=~` is case-insensitive.
3. `duration` in `requests` and `dependencies` is in **milliseconds**.
4. `summarize` without `by` returns one row. `count()` counts stored rows, `sum(itemCount)` counts real events when sampling is on.
5. `operation_Id` = the trace ID. Use it to join `requests`, `dependencies`, `exceptions` and `traces` for one trace. `operation_ParentId` = the parent span ID. `cloud_RoleName` = the service.
```sql
// Failures by dependency, per 15 minutes
dependencies
| where timestamp > ago(6h) and success == false
| summarize failures = sum(itemCount) by target, bin(timestamp, 15m)
| render timechart

// Everything that happened in one trace
union requests, dependencies, exceptions, traces
| where operation_Id == "4bf92f3577b34da6a3ce929d0e0e4736"
| project timestamp, itemType, name, message, duration, success
| order by timestamp asc

// Exceptions with their request
requests
| where success == false
| join kind=inner (exceptions | project operation_Id, type, outerMessage) on operation_Id
| project timestamp, name, resultCode, type, outerMessage
```
