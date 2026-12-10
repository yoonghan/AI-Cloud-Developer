# Practice Questions: Topics (Containers, App Service, Functions)

Exam-style scenarios for **ACR, App Service, Container Apps, AKS, Functions and identity**. Answer each one before you open the answer. If you get it wrong, re-read the linked note.

!!! info "How to use"
    - Aim for **80%+** before the exam. Real questions have the same "pick the best option" style.
    - Watch for **trap words**: *least privilege*, *minimize cost*, *without storing credentials*, *without code changes*.

---

## Azure Container Registry

### Q1. Build without Docker
Your CI agent can't run Docker. You need to build the `Dockerfile` in the current folder and push it to `contosoacr` as `rag-api:1.0.0`. What should you run?

- A. `docker build -t contosoacr.azurecr.io/rag-api:1.0.0 . && docker push ...`
- B. `az acr build --registry contosoacr --image rag-api:1.0.0 .`
- C. `az acr import --name contosoacr --source rag-api:1.0.0`
- D. `az acr task run --registry contosoacr --name rag-api`

??? success "Answer"
    **B.** `az acr build` is an ACR **quick task**: it uploads the build context (`.`) and builds and pushes **in Azure**, so you need no local Docker. `import` copies existing images from another registry. `task run` runs a task that already exists. [ACR notes](../AzureContainerRegistry.md)

### Q2. Patch base images automatically
All your images use `FROM contosoacr.azurecr.io/base/python:3.12`. When the security team updates that base image, every app image must be rebuilt automatically. What should you configure?

- A. An ACR webhook that calls a Logic App
- B. An ACR task created with `az acr task create` that has a **base image update trigger**
- C. Microsoft Defender for Containers
- D. A retention policy on untagged manifests

??? success "Answer"
    **B.** ACR Tasks track the base image in the `FROM` line and rebuild dependent images when it's updated. Defender *scans* images but doesn't rebuild them. A webhook works but needs custom code, so it isn't the native, low-effort answer.

### Q3. Deploy exactly the tested image
Testers approved `rag-api:stable`. Someone later pushed a different image with the same tag, and production picked it up. How do you guarantee production runs **exactly** the tested image?

- A. Use the `latest` tag
- B. Reference the image by **digest** (`rag-api@sha256:...`)
- C. Enable the admin user
- D. Enable geo-replication

??? success "Answer"
    **B.** Tags are **mutable**; digests are **immutable**. You can also lock the tag (`az acr repository update --write-enabled false`), but only a digest *guarantees* the content. `latest` is just the default tag name, nothing special.

### Q4. External CI with repository-scoped access
An external build system (no Microsoft Entra ID support) must **push only** to repositories under `partner/` in a Premium registry. What should you use?

- A. The admin user
- B. A **token** associated with a **scope map** that grants `content/write` on `partner/*`
- C. Assign AcrPush to a service principal at the registry scope
- D. Anonymous pull

??? success "Answer"
    **B.** Tokens with scope maps give **repository-level**, non-Entra credentials. The admin user and a registry-scoped AcrPush both grant access to **every** repository. (For Entra identities, ABAC repository conditions are the equivalent.)

### Q5. Multi-region clusters
AKS clusters in East US, West Europe and Southeast Asia pull from one registry. You need low-latency pulls and resilience to a regional outage, with **one registry name**. What do you need?

- A. Three Basic registries and a script that copies images
- B. A **Premium** registry with **geo-replication** to the three regions
- C. A Standard registry with zone redundancy
- D. `az acr import` on every push

??? success "Answer"
    **B.** Geo-replication is **Premium only**. It keeps one login server name and serves pulls from the nearest replica.

---

## App Service (containers)

### Q6. Container won't start
A custom container listens on port **8000**. The App Service log shows *"Container didn't respond to HTTP pings on port: 80"*. What should you do?

- A. Set `WEBSITES_ENABLE_APP_SERVICE_STORAGE=true`
- B. Set app setting `WEBSITES_PORT=8000`
- C. Enable Always On
- D. Scale up to Premium

??? success "Answer"
    **B.** App Service routes to port 80 by default. Set `WEBSITES_PORT` to the container's port.

### Q7. Pull from ACR without credentials (choose THREE)
An App Service for Containers must pull from ACR **without storing any password**. Which three actions are required?

- A. Enable a managed identity on the web app
- B. Enable the ACR admin user
- C. Assign the identity the **AcrPull** role on the registry
- D. Set `acrUseManagedIdentityCreds` to `true` on the web app
- E. Set `DOCKER_REGISTRY_SERVER_PASSWORD`

??? success "Answer"
    **A, C, D.** Identity → role → tell App Service to use the identity for pulls. B and E use credentials.

### Q8. Rotated secret still old
An app setting is `@Microsoft.KeyVault(SecretUri=https://kv1.vault.azure.net/secrets/openai-key/)`. You rotated the secret 10 minutes ago, but the app still uses the old value. What's the fastest supported fix?

- A. Wait: the app never refreshes Key Vault references
- B. **Restart the app** (or change any app setting) to force a re-fetch
- C. Add the version ID to the URI
- D. Give the app Key Vault Administrator

??? success "Answer"
    **B.** Versionless references are re-fetched **within 24 hours**. A restart or config change forces it now. Pinning a version (C) would *prevent* future rotation pick-up.

### Q9. Swap without changing databases
Production and staging slots each have their own `DB_CONNECTION`. After a swap, production must keep using the production database. What should you do?

- A. Use separate App Service plans
- B. Mark `DB_CONNECTION` as a **deployment slot setting** (sticky)
- C. Disable auto swap
- D. Store it in `web.config`

??? success "Answer"
    **B.** Sticky settings stay with the slot. Non-sticky settings travel with the code during a swap.

### Q10. Cheapest tier with slots
You need staging slots and autoscale rules at the lowest cost. Which tier?

- A. Free  B. Basic  C. **Standard**  D. Premium v3

??? success "Answer"
    **C.** Slots and rule-based autoscale start at **Standard** (5 slots). Basic has neither.

---

## Azure Container Apps

### Q11. Private backend
A `web` container app must be public. An `inference` container app must be reachable **only** by `web`, without going over the internet. What should you configure? (choose TWO)

- A. Deploy both apps in the **same environment**
- B. `inference`: ingress **internal**
- C. `inference`: ingress **external** with IP restrictions
- D. `web` calls `inference` by its public FQDN
- E. Disable ingress on `web`

??? success "Answer"
    **A, B.** Internal ingress is reachable only inside the environment (or VNet). `web` calls `http://inference`. Remember: ingress controls **inbound** traffic only.

### Q12. Secret updated, app unchanged
You ran `az containerapp secret set` to update `openai-key`. The running app still uses the old value. Why, and what fixes it?

- A. Secrets are cached for 24 hours, so wait
- B. Updating a secret **doesn't create a new revision**: **restart the revision** (or deploy a new one)
- C. Secrets require multiple revision mode
- D. Delete and recreate the app

??? success "Answer"
    **B.** Secrets belong to `configuration`, not `template`, so they don't trigger a new revision. Existing replicas keep the old value until restarted.

### Q13. What creates a new revision? (Yes/No)
For each change, does it create a new revision?

1. Change an environment variable value
2. Change a secret value
3. Change the scale rule's max replicas
4. Change ingress from external to internal
5. Change the container image tag

??? success "Answer"
    1 **Yes** · 2 **No** · 3 **Yes** · 4 **No** · 5 **Yes**. Template changes (image, env, scale, probes, volumes) create revisions. Configuration changes (secrets, ingress, registries, Dapr, revision mode) don't.

### Q14. Blue/green order
Arrange the steps for a label-based blue/green release in Container Apps:

1. Shift traffic: `az containerapp ingress traffic set --label-weight blue=0 green=100`
2. Set the app to `--revision-mode multiple`
3. Deploy the new image with `--revision-suffix green`
4. Add label `green` to the new revision and test via the label URL
5. Label the current revision `blue`

??? success "Answer"
    **2 → 5 → 3 → 4 → 1.** Labels give each revision a stable URL for testing before you move production traffic. Rollback = set the weights back.

### Q15. Scale on a Service Bus queue, to zero
A worker app (no ingress) must process `ai-jobs` from Service Bus, scale from **0 to 30** replicas (about one replica per 5 messages), and use **no connection strings**. Which configuration?

- A. CPU scale rule at 70%, min replicas 0
- B. `azure-servicebus` custom rule, `messageCount=5`, `--scale-rule-identity system`, min 0, max 30, and the identity granted rights on the namespace
- C. HTTP scale rule with 5 concurrent requests
- D. `azure-servicebus` rule with `--scale-rule-auth connection=sb-conn-secret`

??? success "Answer"
    **B.** A KEDA Service Bus scaler with a managed identity. A: CPU rules **can't scale to zero**. C: no ingress, and the jobs come from a queue, not HTTP. D works but uses a connection string, which breaks the requirement.

### Q16. Nightly batch
A re-embedding process must run **every night at 02:00 UTC**, run to completion, and retry once on failure. What should you create?

- A. A container app with a cron KEDA rule
- B. A Container Apps **job** with `--trigger-type Schedule --cron-expression "0 2 * * *" --replica-retry-limit 1`
- C. A container app with min replicas 1
- D. A Container Apps job with `--trigger-type Event`

??? success "Answer"
    **B.** Jobs are for finite work. Trigger types are **Manual / Schedule / Event**.

### Q17. Revision failed
A new revision shows *Provisioning failed*. Where do you look first to see the image pull error?

- A. `ContainerAppConsoleLogs_CL`
- B. `ContainerAppSystemLogs_CL` (or `az containerapp logs show --type system`)
- C. Application Insights `requests`
- D. Azure Activity Log only

??? success "Answer"
    **B.** Platform events (image pull, probe failures, scaling) are **system logs**. Console logs only contain your app's stdout/stderr, and an app that never started has none.

### Q18. User-assigned identity in code
A container app has **two** user-assigned identities. `DefaultAzureCredential()` fails to get a token for Key Vault. What should you add?

- A. `AZURE_TENANT_ID`
- B. `AZURE_CLIENT_ID` set to the client ID of the identity that has Key Vault access
- C. `AZURE_CLIENT_SECRET`
- D. Enable the system-assigned identity

??? success "Answer"
    **B.** With user-assigned identities, the credential must know **which** one to use. Adding a client secret (C) would switch to a service principal instead.

---

## AKS

### Q19. Crashed container logs
A pod is in `CrashLoopBackOff`. `kubectl logs mypod` shows nothing useful because the container just restarted. Which command shows the logs of the crashed instance?

- A. `kubectl describe node`
- B. `kubectl logs mypod --previous`
- C. `kubectl get events -A`
- D. `kubectl top pod mypod`

??? success "Answer"
    **B.** `--previous` (`-p`) prints logs from the last terminated container. `describe pod` shows the *reason* (e.g. OOMKilled), but not app logs.

### Q20. Pods healthy, no traffic
Pods are `Running` and `Ready`, but the `inference-api` Service returns connection errors. `kubectl get endpointslices -l kubernetes.io/service-name=inference-api` shows **no endpoints**. Most likely cause?

- A. The cluster autoscaler is disabled
- B. The Service **selector doesn't match** the pod labels
- C. ACR isn't attached
- D. The pods lack a liveness probe

??? success "Answer"
    **B.** A Service finds its pods by label selector. No matching labels means no endpoints. Also check `targetPort` against `containerPort`.

### Q21. Passwordless access from pods
Order the steps so pods in namespace `ai` (service account `rag-sa`) can read Key Vault **without secrets**:

1. Create a federated credential on the UAMI with the cluster OIDC issuer and subject `system:serviceaccount:ai:rag-sa`
2. Enable `--enable-oidc-issuer --enable-workload-identity` on the cluster
3. Create a user-assigned managed identity and grant it Key Vault Secrets User
4. Create the service account annotated with `azure.workload.identity/client-id`
5. Label the pod template `azure.workload.identity/use: "true"` and set `serviceAccountName: rag-sa`

??? success "Answer"
    **2 → 3 → 4 → 1 → 5** (steps 2 and 3 can swap). The federated credential is the trust bridge between the Kubernetes service account and the Entra identity.

### Q22. ImagePullBackOff from ACR
New pods show `ImagePullBackOff` with *unauthorized*. The image exists in `contosoacr`. Best fix?

- A. Enable the ACR admin user and create an imagePullSecret
- B. `az aks update -n aks1 -g rg --attach-acr contosoacr`
- C. Make the registry public
- D. Restart the nodes

??? success "Answer"
    **B.** It grants **AcrPull** to the cluster's kubelet identity, with no stored credentials.

### Q23. Bad release
You deployed version 1.5 with `kubectl set image` and errors spiked. What's the fastest way back to the previous version?

- A. `kubectl delete deployment` and re-apply the old YAML
- B. `kubectl rollout undo deployment/inference-api`
- C. `kubectl scale --replicas=0`
- D. `az aks upgrade`

??? success "Answer"
    **B.** Deployments keep ReplicaSet history for rollbacks.

---

## Azure Functions

### Q24. Long HTTP processing
An HTTP-triggered function summarizes large documents and sometimes needs 6 minutes. Clients get a timeout after about 4 minutes. What should you implement?

- A. Raise `functionTimeout` to 10 minutes
- B. Move to the Premium plan
- C. **Durable Functions async HTTP API** pattern (return 202 with a status URL)
- D. Increase the instance memory

??? success "Answer"
    **C.** HTTP requests have a hard **230-second** load-balancer limit regardless of plan or `functionTimeout`. Return 202 and process asynchronously.

### Q25. Plan choice
You need serverless billing with **scale to zero**, **VNet integration** to reach a private PostgreSQL, and fast scale-out. Which hosting plan?

- A. Consumption  B. **Flex Consumption**  C. Dedicated  D. Premium

??? success "Answer"
    **B.** Flex Consumption = serverless + VNet + always-ready option. Classic Consumption has no VNet integration. Premium can't scale to zero.

### Q26. Timer expression
A timer trigger must fire every **15 minutes**. Which schedule?

- A. `*/15 * * * *`
- B. `0 */15 * * * *`
- C. `15 * * * * *`
- D. `0 0 */15 * * *`

??? success "Answer"
    **B.** NCRONTAB has **six** fields (seconds first). A is a 5-field Unix cron. D = every 15 *hours*.

### Q27. Identity-based trigger connection
A Service Bus queue trigger uses `connection="SbConn"`. You must remove the connection string and use the app's managed identity. What do you configure? (choose TWO)

- A. App setting `SbConn__fullyQualifiedNamespace = contoso.servicebus.windows.net`
- B. App setting `SbConn = Endpoint=sb://...;SharedAccessKey=...`
- C. Assign **Azure Service Bus Data Receiver** to the function app identity
- D. Assign **Contributor** on the namespace

??? success "Answer"
    **A, C.** The `__fullyQualifiedNamespace` suffix switches the binding to identity-based. A data-plane role is required: Contributor is control plane and can't receive messages.

### Q28. Poison messages
A queue-triggered function keeps failing on one malformed message. What happens by default?

- A. It retries forever
- B. After **5** dequeue attempts the message moves to `<queue>-poison`
- C. It's deleted after the first failure
- D. It moves to a Service Bus dead-letter queue

??? success "Answer"
    **B.** Storage queues: `maxDequeueCount` = 5, then the `-poison` queue. (Service Bus uses its own DLQ after `MaxDeliveryCount`, default 10.)
