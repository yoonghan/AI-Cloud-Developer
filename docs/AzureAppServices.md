# Azure App services

!!! tip "Exam objective"
    *Deploy containers to Azure App Service, including configuring App Service to supply environment variables and secrets.*

## Plan
1. App Service plans determine the location, scale, and features available for the web app.
2. Dedicated Plans (Basic, Standard, Premium): You select a VM size and pay a fixed hourly rate for that server to be powered on 24/7. You are billed the same amount whether 10,000 users visit your site or zero.
3. **Free/Shared** have **no** VNet integration. **Basic and above** support regional VNet integration. It needs a dedicated subnet delegated to `Microsoft.Web/serverFarms`: minimum /28, recommended /26.
4. Standard have slots.
5. All apps in one plan **share the same VMs**. Scaling the plan scales every app in it.

## Deploying a container
```bash
az appservice plan create -g rg -n plan-ai --is-linux --sku P1v3
az webapp create -g rg -p plan-ai -n my-ai-api \
    --container-image-name myregistry.azurecr.io/ai-api:v1

# Pull from ACR with the app's managed identity (no admin user / password)
az webapp identity assign -g rg -n my-ai-api
az role assignment create --assignee <principalId> --role AcrPull --scope <acr-resource-id>
az webapp config set -g rg -n my-ai-api --generic-configurations '{"acrUseManagedIdentityCreds": true}'
# For a user-assigned identity also set: acrUserManagedIdentityID=<client-id>
```
- **Continuous deployment**: `az webapp deployment container config --enable-cd true -g rg -n my-ai-api` returns a **webhook URL**. Register it as an ACR webhook so a push of the tag restarts the app with the new image.
- Container settings: `DOCKER_REGISTRY_SERVER_URL`, `DOCKER_REGISTRY_SERVER_USERNAME`, `DOCKER_REGISTRY_SERVER_PASSWORD` (legacy password auth).
- Sidecar containers are supported on Linux (e.g. an OpenTelemetry collector next to the app).

## Configuration 

1. See [environment variables](https://learn.microsoft.com/en-us/azure/app-service/reference-app-settings).
    - **App settings** are injected into the container as **environment variables** (`az webapp config appsettings set --settings KEY=value`). Changing them **restarts** the app.
    - **Connection strings** are also env vars, with a type prefix (`CUSTOMCONNSTR_`, `SQLAZURECONNSTR_`, `POSTGRESQLCONNSTR_`, ...).
    - App settings are encrypted at rest, but for real secrets use **Key Vault references** (below).
2. **health** endpoint are configured in App Service Configuration -> Health Check. It can be /health or /healthz or custom.
    - It pings the path every minute. After repeated failures (default **10 minutes**) the instance is **removed from the load balancer** and later replaced.
    - Only useful with **2+ instances**. With one instance there's nowhere to route traffic.
3. WEBSITES_ENABLE_APP_SERVICE_STORAGE = true mounts persistent shared storage at `/home`. For custom containers it defaults to **false**, so anything written to the container file system is **lost on restart**. It's shared (SMB) across instances and slow; prefer Azure Storage.
4. **Always On** keeps the app loaded. When it's **off**, the app is **unloaded after 20 minutes without requests**, and the next request has a cold start. You still pay for the plan either way. Always On is **required** for continuous WebJobs and timer-triggered Functions on a Dedicated plan. It's not available on Free/Shared.
5. **WEBSITES_PORT**: App Service sends traffic to port **80** by default (it auto-detects 8080 in many cases). If the container listens on another port (e.g. 8000 for gunicorn/uvicorn), set `WEBSITES_PORT=8000`. Otherwise the container **fails to start** ("didn't respond to HTTP pings").
6. `WEBSITES_CONTAINER_START_TIME_LIMIT`: how long to wait for the container to start (default 230 seconds, max 1800). Raise it for large AI images that load models at startup.
7. Start up with 
```bash
az webapp config set \
    --resource-group myResourceGroup \
    --name myDocumentProcessor \
    --startup-file "/bin/bash -c 'python migrate.py && gunicorn app:application'"
```
8. Can use file `--settings @settings.json` instead of `--startup-file` for multiple configurations.
9. Using keyvault.
    - By default, the **system-assigned** managed identity resolves Key Vault references. Give it **Key Vault Secrets User** on the vault.
    - Enable with `az webapp update --resource-group <group-name> --name <app-name> --set keyVaultReferenceIdentity=$(az identity show --resource-group <group-name> --name <identity-name> --query id -o tsv)`. 
        - This is for UAMI (User Managed Identity), not for System Managed Identity.
    - Set keyvault with `--settings API_KEY="@Microsoft.KeyVault(SecretUri=https://myvault.vault.azure.net/secrets/api-key)"`.
    - Auto update secret change check interval is 24 hours due to cache. [link](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references)
    - A versionless reference picks up a new secret version within 24 hours. **Any config change or restart** forces an immediate re-fetch.
    - If the reference can't be resolved (wrong role, firewall), the app setting holds the **literal reference string**. The portal shows a red status on the setting; check it there.
    - If the vault has a firewall or private endpoint, the app needs **VNet integration** to reach it.

## Deployment Slots

1. Available on **Standard (5 slots), Premium (20) and Isolated (20)**. Not on Free, Shared or **Basic**.
2. How a swap works: App Service first applies the target slot's settings to the source slot's instances and **warms them up** (hits the root or `applicationInitialization` paths). Only when they're ready does it **switch the routing**. Result: **no downtime and no cold start** in production. If anything goes wrong, **swap back** for an instant rollback.
    - Blue/Green: deploy to staging, test, swap.
    - Canary / testing in production: **traffic routing %**, e.g. send 10% of production traffic to staging (`az webapp traffic-routing set --distribution staging=10`). Users get the `x-ms-routing-name` cookie, so they stay on the same slot.
    - **Swap with preview** (multi-phase): apply settings and warm up, validate, then complete or cancel.
    - **Auto swap**: every deployment to staging automatically swaps into production after warm-up (not supported on Linux custom containers in some scenarios).
3. Enable promote and also change for "API_ENDPOINT".
```bash
az webapp config appsettings set \
    --resource-group myResourceGroup \
    --name myDocumentProcessor \
    --slot staging \
    --slot-settings \
        ENVIRONMENT=staging \
        API_ENDPOINT=https://api-staging.example.com
```
4. Sticky connection is important! Sticky Connection - for stateful apps where prod/staging has own configuration. When swapped only the app configuration will be swapped, not the sticky connection. It means prod/staging still use own configuration after swap. If not check, swap will swap database and configurationas well. Check it in Configuration -> General Settings.
```
**Scenario A**: The Checkbox is UNCHECKED (Not Sticky)

By default, settings are not sticky. This means the configuration is glued to your Code.

Before Swap: Your Staging slot is running Code_v2 and has the Test_Database configuration. Your Production slot is running Code_v1 and has the Prod_Database configuration.

The Swap: You click swap.

After Swap: Code_v2 moves to Production, but it brings the Test_Database configuration with it! Your production users are now accidentally reading and writing to your test database. Meanwhile, Code_v1 goes to Staging and takes the Prod_Database setting with it. (This is usually a disaster for backend systems).

***Scenario B***: The Checkbox is CHECKED ("Deployment slot setting" / Sticky)

When you check this box, you un-glue the configuration from the code and nail it to the floor of the Slot itself.

Before Swap: Staging has Code_v2 (nailed down: Test_Database). Prod has Code_v1 (nailed down: Prod_Database).

The Swap: You click swap.

After Swap: The code swaps, but the settings stay exactly where they were! Production now gets the shiny new Code_v2, but because the Prod_Database setting is nailed to the Production slot floor, Code_v2 automatically connects to the real production data. Staging gets Code_v1 and connects to the test data.
```

5. What swaps and what doesn't:

| Swapped (follows the code) | Never swapped (always stays with the slot) |
| --- | --- |
| General settings (stack version, 32/64-bit, web sockets) | Publishing endpoints, custom domain names |
| App settings & connection strings **unless marked sticky** | Non-public certificates and TLS/SSL bindings |
| Handler mappings, public certificates | **Scale settings**, Always On |
| WebJobs content | IP restrictions, CORS, VNet integration |
| Path mappings, hybrid connections | **Managed identities**, diagnostic settings, WebJob schedulers |

## Kudu
Kudu is a service for deploying and managing web applications.

![Kudu](img/kudu.png)

## Troubleshooting
1. Logs

| Category | Description
| --- | --- |
| AppServiceConsoleLogs | Container stdout and stderr output |
| AppServiceHTTPLogs | HTTP request and response information |
| AppServicePlatformLogs | Container lifecycle events and platform messages |
| AppServiceAppLogs | Application-level logs (when configured) |

2. SSH, but image must have SSH support, `RUN apt-get update && apt-get install -y openssh-server`
3. **Log stream**: `az webapp log tail -g rg -n my-ai-api`. First enable container logging: `az webapp log config --docker-container-logging filesystem`.
4. Send the categories above to **Log Analytics** with a **diagnostic setting**, then query them with KQL:
```kusto
AppServiceConsoleLogs
| where TimeGenerated > ago(1h)
| where ResultDescription has "error"
| project TimeGenerated, ResultDescription
```
5. Common container startup failures: wrong `WEBSITES_PORT`, image pull denied (missing AcrPull, or `acrUseManagedIdentityCreds` not set), startup time limit exceeded, architecture mismatch (an ARM image on x64).

## Pricing Tier

| Tier | Description |
| --- | --- |
| **Free** | Limited features and performance. These tiers are intended to be used for development and testing purposes only. No SLA is provided for the Free and Shared service plans. |
| **Shared** | Shared resources with other apps. Same as Free, no SLA. |
| **Basic** | Dedicated resources with basic features.  Built-in network load-balancing support automatically distributes traffic across instances. The Basic service plan with Linux runtime environments supports Web App for Containers.|
| **Standard** | Dedicated resources with advanced features. The Standard service plan with Linux runtime environments supports Web App for Containers. Built-in network load-balancing support automatically distributes traffic across instances. |
| **Premium** | High-performance dedicated resources with advanced features. Offering Dav4 and Ddv4-series virtual machines and SSD storage. |
| **Isolated** | Dedicated resources in a private network with advanced features. IsolatedV2 is the preferred tier offering newer hardware, up to 200 instances, private environments, and enhanced security. |

| Feature | Free F1 | Basic B1 | Standard S1 | Premium P1V3 | Isolated V2 |
| --- | --- | --- | --- | --- | --- |
| Usage | Development, Testing | Development, Testing | Production workloads | Enhanced scale, performance | Network-isolated workloads |
| Staging slots | N/A | N/A | 5 | 20 | 20 |
| Auto scale | N/A | Manual | Rules | Rules, Elastic | Rules |
| Scale instances | N/A | 3 | 10 | 30 | 200 |
| Daily backups | N/A | N/A | 10 | 50 | 50 |

## Logging and Logging Types
1. **Application Logs**: These capture the messages generated directly by your application's code (e.g., using ILogger in .NET or console.log in Node.js). You use these to debug the internal logic of your app. 
    - **File System**: logging is designed exclusively for short-term, temporary debugging and automatically turns itself off after 12 hours. To reliably store application logs for any meaningful period, you must route them to a Blob container.
    - **Blob Storage**: Blob storage is a durable and scalable storage solution for long-term log retention.logs are stored in the Blob storage account as .txt files and can be downloaded or analyzed using various tools.
2. **Web Server Logs**: These record raw HTTP request data handled by the server infrastructure. They contain details like the client IP address, requested URL, and the HTTP status code returned. This is useful for analyzing overall traffic or verifying if a request successfully reached the server. 
3. **Detailed Error Messages**: This saves a copy of the HTML error page generated when a request fails with an HTTP status code of 400 or higher. It helps you see exactly what the server attempted to return to the client. 
4. **Failed Request Tracing**: This provides an extremely detailed, step-by-step trace of how the underlying IIS components processed a specific request. It is typically used for diagnosing complex performance bottlenecks or obscure server-level routing issues. 
5. **Deployment Logs**: These track the automated steps that occur when you publish your application (such as via Git or a CI/CD pipeline). You check these if your application code fails to deploy correctly. 

## Web Jobs
1. Run in container and none
2. [link](https://learn.microsoft.com/en-us/azure/app-service/overview-webjobs)

## Security
1. Use `--enable-cd true` for auto redeployment for image push (webhook).
2. **HTTPS Only** + **minimum TLS 1.2**; **client certificates** for mTLS.
3. **Built-in authentication ("Easy Auth")**: sign-in with Microsoft Entra ID (and other providers) without code changes. The user's identity arrives in the `X-MS-CLIENT-PRINCIPAL-*` headers.
4. **Access restrictions**: allow/deny inbound by IP, service tag, or VNet subnet. A **private endpoint** makes the app private-only.

## Sidecar pattern

1. it is 2 containers. The difference is in how they're coupled, not in whether they're separate containers.
2. A fair comparison is a Kubernetes pod with two containers, not two pods. A pod's containers also share localhost and scale together, and App Service sidecars are modelled on that.
3. "linuxFxVersion": "sitecontainers" tells App Service this app is a multi-container app whose containers will be registered separately. Without it, the app would be a single-image app or a runtime-stack app.
4. Artifacts has to be shared, ideally to /home directory. 
    - For durable write to something like Azure Blob or Azure File.
    - The built-in mount is available unless the app sets WEBSITES_ENABLE_APP_SERVICE_STORAGE=false. 
5. Must use "localhost" (not container name) to communicate.


| Aspect | App Service sidecar | 2 pods/services + ingress |
| --- | --- | --- |
| Network | Shared network namespace, so localhost:11434 | Separate IPs, so service DNS or ingress URL |
| Scaling | Scales together, 1 instance means 1 of each | Scale each independently |
| Lifecycle | Deployed, restarted and placed together on the same instance | Independent |
| Exposure | Only the **isMain** container gets public traffic; the sidecar isn't reachable from outside | Anything with an ingress rule is |
| Latency and security | Loopback only, with no network hop and nothing to secure between them | Network hop, so you need TLS, auth and network policy |
| Ops overhead | Almost none (no cluster, ingress or service discovery) | You run and configure all of that |

See
```json
{
       "kind": "app,linux",
        "identity": {
            "type": "UserAssigned",
            "userAssignedIdentities": {identity_resource_id: {}},
        },
        "properties": {
            "serverFarmId": plan_id,
            "reserved": True,
            "httpsOnly": False,
            "siteConfig": {
                "linuxFxVersion": "sitecontainers",
                "alwaysOn": True,
                "acrUseManagedIdentityCreds": True,
            },
        }
}
```

4. Side car for ACA/Kube
```
# app.yaml
properties:
  environmentId: <container-apps-environment-resource-id>
  configuration:
    ingress:
      external: true
      targetPort: 8080          # only this port is exposed
    registries:
      - server: <acr>.azurecr.io
        identity: <user-assigned-identity-resource-id>
  template:
    containers:
      - name: chat-api          # main app
        image: <acr>.azurecr.io/chat-api:v1
      - name: model-server      # sidecar
        image: <acr>.azurecr.io/model-server:v1
        resources:
          cpu: 2
          memory: 4Gi
```