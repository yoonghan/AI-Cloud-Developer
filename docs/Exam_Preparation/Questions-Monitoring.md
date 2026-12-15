# Practice Questions: Monitoring (OpenTelemetry, Application Insights, Azure Monitor, KQL)

Part of the **Secure, monitor, and troubleshoot** domain (20–25%). Expect `configure_azure_monitor()`, span kinds and the tables they map to, sampling, `itemCount`, KQL, alerts and Entra-only ingestion. Answer each one before you open the answer. If you get it wrong, re-read [Telemetry](../Monitoring/Telemetry.md) or [Monitor](../Monitoring/Monitor.md).

---

## OpenTelemetry and Application Insights

### Q1. Where does a span land?
A RAG API calls Azure OpenAI with `tracer.start_as_current_span("CallLlm", kind=SpanKind.CLIENT)`. In which Application Insights table do you find it?

- A. requests
- B. traces
- C. dependencies
- D. customEvents

??? success "Answer"
    **C.** `CLIENT`, `PRODUCER` and `INTERNAL` spans map to `dependencies`. `SERVER` and `CONSUMER` spans map to `requests`. `traces` holds log messages, not spans.

### Q2. A worker that reads a queue
A Python worker receives messages from Service Bus and wraps the handling code in a span. You want it to appear as a **request** in Application Insights. Which span kind?

- A. INTERNAL
- B. CLIENT
- C. PRODUCER
- D. CONSUMER

??? success "Answer"
    **D.** `CONSUMER` (like `SERVER`) maps to `requests`. `INTERNAL` is the default when no kind is given, and it maps to `dependencies`.

### Q3. Minimum code to send telemetry
You have a FastAPI app and want requests, outgoing HTTP calls and logs sent to Application Insights with the **least code**. What do you do?

- A. Install `azure-monitor-opentelemetry` and call `configure_azure_monitor()` once at startup
- B. Hand-write a `TracerProvider`, `BatchSpanProcessor` and exporter for each signal
- C. Use the deprecated `applicationinsights` SDK
- D. Enable Application Insights on the resource and change nothing in code

??? success "Answer"
    **A.** The distro wires traces, metrics and logs and auto-instruments supported libraries. It reads `APPLICATIONINSIGHTS_CONNECTION_STRING` when no `connection_string` is passed. B works but isn't the least code. C is retired. D gives codeless auto-instrumentation only for some App Service runtimes, not for Python.

### Q4. Sampling makes the counts too low
Sampling is at 10%. `requests | summarize count()` returns 1,000, but you need the **true** number of requests. What do you run?

- A. `summarize count() * 10`
- B. `summarize sum(itemCount)`
- C. `summarize dcount(id)`
- D. Disable sampling, then use `count()`

??? success "Answer"
    **B.** Each stored row carries `itemCount`, the number of original events it represents. `sum(itemCount)` is accurate even when the rate changes over time. A hard-codes a ratio that may not hold. D works only for data collected after the change.

### Q5. Cap telemetry volume per second
Traffic is bursty. You want **at most about 2 traces per second**, whatever the load. Which setting?

- A. `sampling_ratio=0.02`
- B. `traces_per_second=2`
- C. `OTEL_TRACES_SAMPLER=microsoft.fixed_percentage` with arg `2`
- D. `APPLICATIONINSIGHTS_SAMPLING_PERCENTAGE=2`

??? success "Answer"
    **B.** Rate-limited sampling caps traces per second. `sampling_ratio` is a fixed fraction (0.0 to 1.0), so it follows traffic. A fixed-percentage sampler argument of `2` is invalid because it's a ratio, not a percent.

### Q6. Broken traces after sampling
A teammate worries that lowering `sampling_ratio` will leave child spans without their parents. What is true?

- A. Yes, child spans are dropped independently
- B. No, the decision is made per trace from the trace ID, so a trace is kept or dropped whole
- C. Yes, but only for dependencies
- D. No, but only with rate-limited sampling

??? success "Answer"
    **B.** Sampling is deterministic on the trace ID and the decision is propagated, so all spans of a trace are kept or dropped together across services.

### Q7. Two services, one cloud role
Two services both show as `unknown_service` in Application Map. How do you give each its own node?

- A. Set a different connection string per service
- B. Set `OTEL_SERVICE_NAME` (and optionally `service.namespace` in `OTEL_RESOURCE_ATTRIBUTES`)
- C. Name the spans differently
- D. Use a different Log Analytics workspace per service

??? success "Answer"
    **B.** `service.name` (with `service.namespace`) becomes `cloud_RoleName`, and `service.instance.id` becomes `cloud_RoleInstance`. Span names don't affect the map.

### Q8. Block connection-string-only ingestion
Security requires that **only identities with RBAC** can send telemetry. A stolen connection string must be useless. What do you configure?

- A. Rotate the instrumentation key monthly
- B. Set "Disable local authentication" on the Application Insights resource, and pass a managed identity credential to `configure_azure_monitor`, with Monitoring Metrics Publisher on the resource
- C. Put the connection string in Key Vault
- D. Use Private Link only

??? success "Answer"
    **B.** With local auth disabled, ingestion needs an Entra token, so the identity needs `Monitoring Metrics Publisher`. Key Vault (C) still leaves a working shared secret. Private Link (D) limits the network path, not who may send.

### Q9. The collector exporter name
You run an OpenTelemetry Collector in AKS that forwards to Application Insights. Which exporter do you configure?

- A. `applicationinsights`
- B. `azuremonitor`
- C. `otlphttp` to the instrumentation key
- D. `jaeger`

??? success "Answer"
    **B.** The collector exporter is `azuremonitor`, and the destination is Azure Monitor (Application Insights is a feature of it). There is no `applicationinsights` exporter.

### Q10. Correlate across a queue
Service A puts a message on a queue and Service B processes it. You want one trace across both. What must you do when your code builds the message?

- A. Nothing, queues propagate context by themselves
- B. Inject the W3C `traceparent` into the message properties on send and extract it on receive
- C. Reuse the same span ID in both services
- D. Send both services to the same workspace

??? success "Answer"
    **B.** Context travels in HTTP headers automatically, but for custom carriers such as message properties you call `propagate.inject` and `propagate.extract`. The `traceparent` holds trace ID and parent span ID (`00-<trace-id>-<span-id>-01`).

---

## Azure Monitor, alerts and KQL

### Q11. Which table, which portal name?
In the Log Analytics workspace of a workspace-based Application Insights, the exceptions table is called:

- A. exceptions
- B. AppExceptions
- C. AzureDiagnostics
- D. ContainerAppConsoleLogs_CL

??? success "Answer"
    **B.** In the workspace the tables are `AppRequests`, `AppDependencies`, `AppExceptions`, `AppTraces`, `AppMetrics`. The classic names (`requests`, `exceptions`, ...) are used inside the Application Insights resource.

### Q12. Error rate over time
You need a chart of failed requests per 5 minutes for the last 24 hours. Which query?

- A. `requests | where success == false | summarize count() by timestamp | render timechart`
- B. `requests | where timestamp > ago(24h) and success == false | summarize sum(itemCount) by bin(timestamp, 5m) | render timechart`
- C. `requests | top 24h by timestamp | render barchart`
- D. `requests | project bin(timestamp, 5m) | render timechart`

??? success "Answer"
    **B.** Filter by time, then `summarize ... by bin(timestamp, 5m)` and `render timechart`. A groups by the raw timestamp, D does no aggregation, and C is not valid KQL.

### Q13. Slowest operations
Which query returns the 95th percentile duration of requests per operation name?

- A. `requests | summarize percentile(duration, 95) by name`
- B. `requests | summarize avg(duration) by name`
- C. `requests | top 95 by duration`
- D. `requests | summarize p95(duration)`

??? success "Answer"
    **A.** `percentile(column, n)` with `summarize ... by`. There is no `p95` function.

### Q14. Metric alert or log alert?
You need an alert when CPU of a container app is **above 80% for 5 minutes**, and a message when it goes back to normal. Which is the best fit?

- A. A log search alert with a KQL query
- B. A metric alert with a static threshold (stateful: it sends a resolved notification)
- C. An activity log alert
- D. A workbook

??? success "Answer"
    **B.** Metric alerts are near real time and stateful. Log search alerts fit conditions that need KQL, and activity log alerts react to control-plane events. If the "normal" level is unknown, use a dynamic threshold.

### Q15. Mask data before it is stored
Logs contain customer email addresses. They must be **masked before they are written** to the workspace, without changing the app. Which feature?

- A. A workbook parameter
- B. A transformation in a data collection rule (DCR)
- C. A KQL function used by readers
- D. A shorter retention period

??? success "Answer"
    **B.** A DCR transformation (KQL on the `source` stream) filters or masks data in flight. A and C hide data only at read time. D only deletes data later.

### Q16. A container app is crash-looping
Your Container Apps environment sends logs to Log Analytics. Where do you look for **why the revision failed to start** (image pull, probe failure)?

- A. `ContainerAppConsoleLogs_CL`
- B. `ContainerAppSystemLogs_CL`
- C. `AppTraces`
- D. `AzureActivity`

??? success "Answer"
    **B.** System logs hold platform events (image pull, probes, scaling). Console logs hold stdout and stderr of your code. `az containerapp logs show --type system` reads the same data.
