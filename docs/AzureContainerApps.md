# Azure Container Apps (ACA)

!!! tip "Exam objectives"
    Deploy to Container Apps incl. **environment configuration and revision management** · **KEDA event-driven scaling** · **monitor and troubleshoot** (logs, events, end-to-end connectivity).

## Container App Environment
1. Base infrastructure for Container Apps. It is a logical isolation boundary.
2. Can be shared by multiple container apps. Creating container apps requires at least one environment.
3. Container apps in the same environment share:
    - virtual network
    - networking rules
    - monitoring
    - log rules
4. Cannot change environment configuration after creation (VNet, subnet, internal/external, zone redundancy).
5. **Environment types**:
    - **Workload profiles** (the default today): a free **Consumption** profile (serverless, scale to zero, per-second billing) plus optional **Dedicated** profiles that you pay for per node: General purpose (D-series), Memory optimized (E-series), **GPU** (NC-series, for model inference). Subnet min **/27**.
    - **Consumption only** (legacy): serverless only, subnet min **/23**.
6. **Internal environment**: no public endpoint at all, only reachable from the VNet. External environment: public IP.
7. Apps in the same environment reach each other by **app name** (`http://backend-api`) over the internal network, with built-in service discovery.
8. If lazy can use `az containerapp up`. I.e.
```bash
az containerapp up \
    --name order-api \
    --resource-group rg-ecommerce \
    --image myregistry.azurecr.io/order-api:v1 \
    --cpu 0.5 \
    --memory 1.0Gi \
    --min-replicas 2 \
    --max-replicas 20 \
    --ingress external \
    --target-port 8080 \
    --registry-server myregistry.azurecr.io
```
9. You can create a container app using a YAML file `az containerapp create --yaml <yaml_file_name>`.

## Revisions
!!! note "Revision basics"
    - A **revision** is an immutable snapshot of the app's **template** (`properties.template`: containers, image, env vars, scale rules, volumes). Changing the template creates a **new revision**.
    - Changing **configuration** (`properties.configuration`: secrets, ingress, registries, revision mode, Dapr) applies to the app and does **not** create a revision.
    - Name: `<app-name>--<suffix>`. Set your own suffix with `--revision-suffix v2`.
    - **Single revision mode** (default): the new revision gets 100% of traffic once it's healthy, and the old one is deactivated.
    - **Multiple revision mode**: several active revisions, and you split traffic by weight or label (blue/green, canary, A/B).

1. Use Digest instead of tag for container images if you want to ensure specific version. I.e. `myregistry.azurecr.io/myapp@sha256:<digest>`. Updating is:
```
az containerapp update \
    --name <app-name> \
    --resource-group <resource-group> \
    --image <registry>/<repo>@sha256:<digest>
```
2. You can deactivate a revision `az containerapp revision deactivate`. This option is useful when you want to rollback to the previous version.
3. ACA does **not** watch the registry. Pushing a new image to the same tag (e.g. `latest`) does nothing until a new revision is created or the revision is restarted. (`--enable-cd` is an **App Service** feature.) For CI/CD use `az containerapp update --image ...`, GitHub Actions (`az containerapp github-action add`), or Azure Pipelines.
4. Check revisions `az containerapp revision list`
5. Delete revision `az containerapp revision delete --name <app-name> --resource-group <resource-group> --revision <revision-name>`
6. Update default replica `az containerapp update --name <app-name> --resource-group <resource-group> --revision <revision-name>`
7. **Secret** change does not bump revision. You need to update the image to bump revision and also issue `az containerapp revision restart --name <app-name> --resource-group <resource-group>`. However, you can use `az containerapp update --name <app-name> --resource-group <resource-group> --set template.containers[0].env[0].secretRef=<new-secret-ref>` to update the secret reference, and it will bump the revision.
8. **Keyvault Secret** also does not bump revision, but there is a caveat that there is _cache_ and might not be updated. The best force is to update revision!
9. Change in condition of:
    - container image
    - environment variables
    - __secrets__ <--No
    - resource allocation
    - scale rules
    - init containers

## Image pull behavior (App Service, for comparison)
1. Understanding when App Service pulls images helps you plan for deployment scenarios and troubleshoot issues.
    - Initial deployment: App Service pulls all image layers when you first deploy the container or change the image reference.
    - App restart: On restart, **App Service checks for changes and pulls only modified layers**. If the image is unchanged, the cached layers are used.
    - Scale out: When App Service adds new instances, each instance pulls the image. New instances might need to pull the full image if layers aren't cached on the underlying infrastructure.
    - Pricing tier changes: Moving to a different pricing tier might allocate new infrastructure, which pulls the image fresh and can affect startup time.


## Ingress
Ingress controls **inbound** traffic only. Outbound calls from the container work either way.

1. **external**: reachable from outside the environment (the public internet, or the VNet if the environment is internal). FQDN `<app>.<env-unique-id>.<region>.azurecontainerapps.io`.
2. **internal**: reachable only from **inside the environment** (other container apps) or the VNet. FQDN contains `.internal.`.
3. **No ingress**: no inbound HTTP at all. Use it for background workers (queue processors).
4. `--target-port` must match the port the container listens on, otherwise you get 502/504 errors and failed health probes. Transport: `auto`, `http`, `http2` (gRPC), or `tcp`.
5. Other ingress features: **IP restrictions** (allow/deny), CORS, client certificates (mTLS), **session affinity** (sticky sessions), custom domains with free managed certificates.
6. Deploy both containers to the same ACA Environment if there is a frontend and backend; with frontend communicating with backend without using internet, i.e. it is faster and more secure. Enable External Ingress on the Frontend app, and enable Internal Ingress on the Backend app.
7. Code:

```bash
az containerapp ingress enable \
    --name myapp \
    --resource-group myresourcegroup \
    --type external \
    --target-port 8080

# or at create/update time:
az containerapp update \
    --name myapp \
    --resource-group myresourcegroup \
    --ingress external \
    #--ingress internal \ then use properties.configuration.ingress.fqdn in frontend config to connect to backend.
    --target-port 8080 \
    --registry-server myregistry.azurecr.io
```

## Registry authentication
1. Similar to Azure App Service, ACA uses managed identity or service principal for registry authentication.
2. Pull from ACR with a managed identity: `az containerapp registry set -n app -g rg --server myregistry.azurecr.io --identity system` (or a UAMI resource ID), and give that identity **AcrPull**. Use a **user-assigned** identity when the image must be pulled *at creation*: a system-assigned identity doesn't exist yet when the first revision is created.
3. Note any application that uses UAMI (not system managed identity), a CLIENT_ID needs to be provided via environment variable. You MUST set the AZURE_CLIENT_ID environment variable in your Container App. Why? Because a single Container App can have multiple User-Assigned Identities attached to it. When your code calls new DefaultAzureCredential(), it uses that variable to know which specific identity it should request an Entra ID token for.

## Revision Update
1. Change in condition of:
    - container image
    - environment variables
    - __secrets__ <--No
    - resource allocation
    - scale rules
    - init containers
2. Revision can be deactivated.
3. You can set label to each revision.

```bash
az containerapp revision label add \
    --name <CONTAINER_APP_NAME> \
    --resource-group <RESOURCE_GROUP_NAME> \
    --revision <REVISION_NAME> \
    --label <LABEL_NAME>
```

## Environment Variables
1. Two types
    - manual
    - secretref - reference to a secret
2. Secrets are encrypted and stored separately from the environment, hence secretref:X.
3. Can be defined in YAML `az containerapp update/create --yaml`
4. Env variables can be deleted.
5. CLI:
```bash
# secret stored in ACA
az containerapp secret set -n app -g rg --secrets "openai-key=sk-123"
# secret that references Key Vault (the identity needs Key Vault Secrets User)
az containerapp secret set -n app -g rg \
    --secrets "db-password=keyvaultref:https://myvault.vault.azure.net/secrets/db-password,identityref:/subscriptions/.../userAssignedIdentities/my-uami"
# use it in an env var
az containerapp update -n app -g rg --set-env-vars "OPENAI_KEY=secretref:openai-key" "LOG_LEVEL=info"
```
6. Secrets can also be **mounted as files** in a volume (`secretRef` volume type). Each secret becomes a file.
7. Secret names: lowercase alphanumerics and `-`.

```json
{
  "properties": {
    "configuration": {
      "secrets": [
        {
          "name": "db-password-ref",
          "keyVaultUrl": "https://<VAULT_NAME>.vault.azure.net/secrets/<SECRET_NAME>",
          "identity": "<MANAGED_IDENTITY_RESOURCE_ID_OR_system>"
        }
      ]
    },
    "template": {
      "containers": [
        {
          "name": "my-app",
          "env": [
            {
              "name": "DATABASE_PASSWORD",
              "secretRef": "db-password-ref"
            }
          ]
        }
      ]
    }
  }
}
```

![Environment Variables](img/aca-env-variables.png)

## Health Probes
1. Liveness Probe - determines if the container is running. A failure **restarts** the container.
2. Readiness Probe - determines if the container is ready to receive traffic. A failure **removes it from load balancing**; it isn't restarted.
3. **Startup Probe** - for slow starters (loading a big model). Liveness and readiness checks wait until it succeeds, so the app isn't killed while it starts.
4. Default is TCP, means it will check the connection to the specified port, not via httpGET. (Default probes are added only when ingress is enabled.) Configure `httpGet` with a path such as `/healthz` in YAML.

```yaml
probes:
  - type: Startup
    httpGet: { path: /healthz, port: 8080 }
    initialDelaySeconds: 10
    periodSeconds: 10
    failureThreshold: 30     # allow up to ~5 min to load the model
  - type: Liveness
    httpGet: { path: /healthz, port: 8080 }
  - type: Readiness
    httpGet: { path: /ready, port: 8080 }
```

## Container
1. Rule: Always have Memory request 2x of CPU request.
```bash
az containerapp create \
    --name order-api \
    --resource-group rg-ecommerce \
    --environment my-environment \
    --image myregistry.azurecr.io/order-api:v1 \
    --cpu 0.5 \
    --memory 1.0Gi \
    --min-replicas 2 \
    --max-replicas 20
```
2. There is a **Dedicated** vs **Pay-as-you-go** pricing model.
3. **Consumption** (pay as you go): billed per second of vCPU and memory, with a monthly free grant. Scale to zero means no cost. Max per app: 4 vCPU / 8 GiB.
4. **Dedicated** - you reserve the capacity, hence you pay for the capacity even if not in use. You can choose:
   - **General purpose** (D-series): balanced CPU and memory
   - **Memory optimized** (E-series): large in-memory caches or models
   - **GPU** (NC A100 / T4): inference. **Serverless GPUs** on the Consumption profile also exist (scale to zero GPU).
5. Pick Dedicated when you need predictable cost, more than 4 vCPU or 8 GiB, GPUs, or network isolation guarantees.
6. **Sidecars & init containers**: several containers in one app share the network (localhost) and volumes. **Init containers** run to completion *before* the app container starts (e.g. download a model, run migrations).
7. **Volumes**: ephemeral (`EmptyDir`, per replica), **Azure Files** (persistent, shared; the storage is registered on the environment with `az containerapp env storage set`), and secret volumes.

## Dapr
1. ACA has **built-in, managed Dapr**: enable it per app (`--enable-dapr --dapr-app-id orders --dapr-app-port 8080`). The Dapr sidecar is injected for you.
2. Building blocks: **service invocation** (call another app by app ID, with mTLS and retries), **state management** (e.g. Cosmos DB or Redis as a state store), **pub/sub** (Service Bus, Event Hubs, Redis), bindings, secrets.
3. Dapr **components** are defined at the **environment** level and scoped to app IDs. Swapping Redis for Service Bus is a component change, not a code change.

## Dynamic sessions (AI scenarios)
1. **Session pools** give you pre-warmed, Hyper-V isolated sandboxes on demand. Use case: run **LLM-generated code** safely (a code interpreter) or untrusted user code. Built-in Python/Node.js code interpreter pools or custom containers.
2. Each session is identified by an ID you choose (e.g. per user or conversation). It's destroyed after a cooldown period.
3. Full notes: [Dynamic Sessions](AzureContainerAppsDynamicSessions.md).


## Scale

### Scaling Rules 
1. Works via KEDA - Kubernetes Event-driven Autoscaling.
2. Rules:
    - HTTP Scaling - concurrent requests per replica (**default rule: 10 concurrent requests**). [IMPORTANT] Jobs cannot be triggered via HTTP, use cron or events.
    - TCP Scaling - concurrent TCP connections
    - CPU/Memory Scaling - based on cpu/memory utilization percentage
    - KEDA Scaling - External Scaling
    - Azure Service Bus Scaling - topic name + queue name + queue length
    - Azure Queue Scaling - queue name + queue length
    - Cron job Scaling - based on cron expression
    - Kafka Scaling - topic name + partition count
    - Redis Scaling - Redis length
    - RabbitMQ Scaling - queue length
    - Redis Stream Scaling - Redis length
2. Can use Managed identity.
3. Properties to be aware of:
    - --scale-rule-auth "connection=my-queue-connection-string-secret" = method to use connection string to queue or event bus
    - --scale-rule-identity = preferred way
  ```bash
  az containerapp job create \
    --name "my-event-job" \
    --resource-group "my-rg" \
    --environment "my-environment" \
    --image "myregistry.azurecr.io/processor:v1" \
    --trigger-type "Event" \
    --replica-timeout 600 \
    --polling-interval 30 \
    --min-executions 0 \
    --max-executions 10 \
    --scale-rule-name "queue-trigger" \
    --scale-rule-type "azure-queue" \
    --scale-rule-metadata "accountName=mystorageaccount" "queueName=tasks" "queueLength=1" \
    --scale-rule-auth "connection=storage-connection-secret"
  ```
    - Defaults: **`min-replicas` 0** (scale to zero) and **`max-replicas` 10**. Max replicas limit is 1,000.
    - **Scale to zero is not possible with CPU/memory rules**: there's nothing to measure at zero replicas. Use HTTP or event rules, or set min ≥ 1.
    - Set `--min-replicas 1` (or more) to **avoid cold starts** on latency-sensitive AI APIs.
    - If you define **no** scale rule, the default HTTP rule applies (when ingress is enabled).
    - **Several rules**: the app scales to whichever rule asks for the **most** replicas.
    - KEDA polls event sources every **30 seconds** (`pollingInterval`), and scales in after a **cooldown of 300 seconds**.
    - Queue scaler math: replicas ≈ queue length / `queueLength` (messages per replica). For example, 100 messages with `queueLength=10` gives 10 replicas, capped by max-replicas.
4. Can use yaml.

```bash
# Service Bus scale rule using managed identity (preferred over a connection string)
az containerapp update -n worker -g rg \
    --min-replicas 0 --max-replicas 30 \
    --scale-rule-name sb-queue \
    --scale-rule-type azure-servicebus \
    --scale-rule-metadata "queueName=ai-jobs" "namespace=mysbns" "messageCount=5" \
    --scale-rule-identity system
# the identity needs "Azure Service Bus Data Owner" (KEDA reads queue metrics) on the namespace/queue
```

```yaml
# YAML equivalent (properties.template.scale)
scale:
  minReplicas: 0
  maxReplicas: 30
  rules:
    - name: sb-queue
      custom:
        type: azure-servicebus
        metadata:
          queueName: ai-jobs
          namespace: mysbns
          messageCount: "5"
        identity: system
```
5. To see replicas use `az containerapp replica list -n N -g G`.
6. To see specific replica logs
```
az containerapp logs show \
    --name <APP_NAME> \
    --resource-group <RESOURCE_GROUP> \
    --revision <REVISION_NAME> \
    --replica <REPLICA_NAME> \
    --container <CONTAINER_NAME> \
    --type console \
    --tail 50 \
    --follow true
```
7. [link](https://learn.microsoft.com/en-us/training/modules/scale-containers-azure-container-apps/4-keda-scalers-custom-workloads?pivots=text)
8. You can create jobs with. **Jobs** run to completion (unlike apps, which run continuously). Trigger types: **`Manual`** (start with `az containerapp job start`), **`Schedule`** (cron, UTC), **`Event`** (KEDA scaler, e.g. one execution per queue message).
    - `--replica-timeout`: max seconds per execution; `--replica-retry-limit`: retries on failure; `--parallelism` and `--replica-completion-count` for parallel work.
    - View runs with `az containerapp job execution list`.
```
az containerapp job create \
    --name "daily-five-pm-job" \
    --resource-group "MyResourceGroup" \
    --environment "MyContainerAppEnv" \
    --trigger-type "Schedule" \
    --cron-expression "0 17 * * *" \
    --replica-timeout 1800 \
    --replica-retry-limit 1 \
    --image "myregistry.azurecr.io/my-task-image:latest" \
    --cpu "0.5" --memory "1.0Gi"
```

### Traffic Management
1. Need to "enable" multi-revision mode in 'ingress'.
2. To have traffic-based scaling, enable `--revision-mode multiple`. Example: 
  ```bash
    az containerapp ingress traffic set \
    --name <APP_NAME> \
    --resource-group <RESOURCE_GROUP> \
    --revision-weight <REVISION_1>=50 <REVISION_2>=50
  ```
3. Can use latest, `--revision-weights <OLD_REVISION_NAME>=80 latest=20` or `--latest-revision true --weight 100`.
4. Labelling with revision-weight is only for traffic management. 
5. Labelling with `az containerapp revision label add --name <APP_NAME> --resource-group <RESOURCE_GROUP> --revision <REVISION_NAME> --label <LABEL_NAME>`.
6. Remember you cannot scale specific revision! You need redeployment, hence only the latest version is scaled; and you need to update the traffic control.
7. Blue/green, remember to update but traffic does go to new.
    - Set revision to `az containerapp create .. --revisions-mode multiple`
    - Set with `az containerapp revision label add ... --label blue --revision $APP_NAME--$BLUE_COMMIT_ID`.
    - Deploy new green `az containerapp update --name $APP_NAME ... --image mcr.microsoft.com/k8se/samples/test-app:$GREEN_COMMIT_ID --revision-suffix $GREEN_COMMIT_ID`.
    - Set with `az containerapp revision label add ... --label green --revision $APP_NAME--$GREEN_COMMIT_ID`.
    - Swith with `az containerapp ingress traffic set --name $APP_NAME --resource-group $RESOURCE_GROUP --label-weight blue=0 green=100`.

![ACA Scale Rules](img/aca-scale-rules.png)

## Restrictions
1. Subnet must be dedicated just like ACI or APPService.
2. Private Endpoints: If your container apps need secure access to Azure PaaS services (like Storage or Key Vault), you must use Private Endpoints instead of Service Endpoints.
```
ACA set to subnet and set with (AKV ipaddress/url) -> AKV with private end point
```
3. Service Endpoints: 
    - Compared to private endpoint it still have public access (and no private IP address - the diff). However the subnet can be set to to connect to AKV service endpoint. 
    ```
    ACA (in VNet Subnet) -> Subnet (Service Endpoint enabled for Microsoft.KeyVault) -> Azure Backbone -> AKV (Firewall configured to allow the Subnet)
    ```
    - Can only be created ONLY during creation in Container environment!
    ```
    az containerapp env create \
    --name $ENV_NAME \
    --resource-group $RESOURCE_GROUP \
    --location $LOCATION \
    --infrastructure-subnet-resource-id $SUBNET_ID
    ```
4. Need to fulfil (private endpoint):
    - VNet Integration (Network Visibility) \
    Your ACA Environment must be integrated into the same Virtual Network (or a peered VNet) where the Key Vault's Private Endpoint resides.
    - Private Endpoint & Public Access Disabling on Key Vault \ On your Azure Key Vault resource, public network access must be turned off, and a Private Endpoint must be provisioned in your private subnet. **Verification**: Under the Key Vault Networking blade, confirm that public access is set to Disabled and the Private Endpoint connection state is Approved.
    - Private DNS Resolution \ When your containerized application calls https://<your-vault-name>.vault.azure.net/, it needs to resolve the vault's name to a private IP address rather than a public one. Action: Ensure you have an Azure Private DNS Zone named privatelink.vaultcore.azure.net linked to your VNet, containing the correct A-record pointing to the private endpoint's IP.
    - Managed Identity & RBAC Authorization \ Even with the private network path established, network security does not replace data-plane authentication. \ Action: Enable a System-Assigned (or User-Assigned) Managed Identity on your Container App, and assign it the Key Vault Secrets User role directly on the Key Vault scope.

## Resilience (Preview)
1. Allow to retry calling next service (downstream) for basic transient error. Your application code (Service A) does not handle the retry logic itself. Your code simply makes a standard, single-shot REST call to Service B (e.g., using fetch() or axios).
2. The magic happens in the infrastructure layer outside your container code:
    - The Ingress/Sidecar Proxy: Azure Container Apps injects a proxy (built on Envoy) in front of and alongside your container.
    - Intercepting the Call: When Service A calls Service B's URL, the proxy intercepts the outgoing request.
    - Managing the Timeout & Retry: If Service B times out (e.g., returns a 504 Gateway Timeout or a connection refused), the proxy itself catches that failure. It pauses, checks your resiliency configuration, and automatically re-sends the HTTP request to Service B behind the scenes—all before Service A ever realizes anything went wrong.

## Deployment Stack
1. It's in a blade, but this is just to configure logs.
![Deployment Stack](img/aca-deployment-stack.png)

## Monitoring & Troubleshooting (exam objective)
1. Logs go to the environment's **Log Analytics workspace** (or Azure Monitor via diagnostic settings). Two tables:
    - **`ContainerAppConsoleLogs_CL`**: your app's stdout/stderr
    - **`ContainerAppSystemLogs_CL`**: platform events (image pull failures, probe failures, scaling, revision provisioning, crash/restart)
    - With the "Azure Monitor" log destination the tables are `ContainerAppConsoleLogs` / `ContainerAppSystemLogs` (no `_CL`).
```kusto
ContainerAppSystemLogs_CL
| where ContainerAppName_s == "order-api"
| where Log_s has_any ("probe", "pull", "failed")
| project TimeGenerated, RevisionName_s, Reason_s, Log_s
| order by TimeGenerated desc
```
2. CLI:
    - `az containerapp logs show -n app -g rg --follow` (console), `--type system` (system events)
    - `az containerapp exec -n app -g rg --command /bin/sh`: a shell inside the running container to test DNS or connectivity (`curl http://backend-api`)
    - `az containerapp revision show` → `provisioningState`, `runningState`, `healthState`
3. **Log stream** and **Console** in the portal; **Metrics** (requests, replica count, CPU/memory, restarts).
4. Troubleshooting checklist:

| Symptom | Likely cause |
| --- | --- |
| Revision "Provisioning failed" / `ImagePullBackOff` | Wrong image name or tag, missing AcrPull, registry not configured, ACR firewall |
| Revision unhealthy, keeps restarting | App crashes on start, wrong `--target-port`, liveness probe path wrong, startup too slow (add a startup probe) |
| 404 from the app URL | Ingress not enabled or set to internal, wrong revision label |
| Frontend can't reach backend | Backend ingress disabled; calling the external FQDN instead of the app name or internal FQDN; different environments |
| Not scaling on a queue | Scale rule auth or identity lacks rights, wrong queue name or namespace, max replicas reached |
| Secret change not visible | Secrets don't create a revision, so **restart the revision** |

5. **OpenTelemetry**: the environment can run a managed **OpenTelemetry agent** that forwards traces, metrics and logs to Application Insights, Datadog, or any OTLP endpoint.