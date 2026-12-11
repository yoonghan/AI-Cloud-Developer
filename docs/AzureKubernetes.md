# Azure Kubernetes Service

!!! tip "Exam objectives"
    *Deploy and manage applications to AKS by using **manifest files*** · *Monitor and troubleshoot solutions on AKS (and Container Apps) by inspecting **logs, events, and end-to-end connectivity***.

## Manifests: the essentials
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: inference-api
  namespace: ai-workloads
spec:
  replicas: 3
  selector:
    matchLabels: { app: inference-api }      # must match the template labels
  template:
    metadata:
      labels: { app: inference-api }
    spec:
      containers:
        - name: api
          image: myregistry.azurecr.io/inference-api:1.4.2
          ports: [{ containerPort: 8080 }]
          resources:
            requests: { cpu: "500m", memory: "1Gi" }   # used by the scheduler to place the pod
            limits:   { cpu: "1",    memory: "2Gi" }   # memory over the limit = OOMKilled
          env:
            - name: OPENAI_ENDPOINT
              valueFrom: { configMapKeyRef: { name: app-settings, key: OPENAI_ENDPOINT } }
            - name: OPENAI_KEY
              valueFrom: { secretKeyRef: { name: openai, key: api-key } }
          readinessProbe: { httpGet: { path: /ready, port: 8080 } }
          livenessProbe:  { httpGet: { path: /healthz, port: 8080 }, initialDelaySeconds: 30 }
---
apiVersion: v1
kind: Service
metadata: { name: inference-api, namespace: ai-workloads }
spec:
  type: ClusterIP
  selector: { app: inference-api }        # routes to pods with this label
  ports: [{ port: 80, targetPort: 8080 }] # service port → container port
```

- Apply and manage: `kubectl apply -f app.yaml` (declarative, idempotent), `kubectl delete -f app.yaml`, `kubectl get deploy,rs,pods,svc -n ai-workloads`.
- Get credentials first: `az aks get-credentials -g rg -n myAKS`.
- Rolling update by changing the image: `kubectl set image deployment/inference-api api=myregistry.azurecr.io/inference-api:1.5.0`, then `kubectl rollout status deployment/inference-api`. Roll back with **`kubectl rollout undo deployment/inference-api`**, and see revisions with `kubectl rollout history`.
- Scale: `kubectl scale deployment inference-api --replicas=5`.
- **GPU workloads**: a GPU node pool (`az aks nodepool add --node-vm-size Standard_NC6s_v3 --node-taints sku=gpu:NoSchedule`). Pods need a matching **toleration** plus `resources.limits: nvidia.com/gpu: 1`.
- **KAITO** (Kubernetes AI Toolchain Operator) add-on: deploys open-source LLMs on AKS and provisions GPU nodes automatically.

## Troubleshooting toolkit (exam objective)
| Command | What you learn |
| --- | --- |
| `kubectl get pods -o wide` | Status (Pending, CrashLoopBackOff, ImagePullBackOff), restarts, node, pod IP |
| `kubectl describe pod <pod>` | **Events** at the bottom: scheduling failures, image pull errors, probe failures, OOMKilled |
| `kubectl logs <pod> [-c container]` | stdout/stderr. **`--previous`** shows logs of the crashed (previous) container instance |
| `kubectl get events --sort-by=.lastTimestamp -n ns` | Namespace-wide event timeline |
| `kubectl exec -it <pod> -- sh` | Shell inside: test DNS (`nslookup backend`) and connectivity (`curl http://backend.ns.svc.cluster.local`) |
| `kubectl get endpointslices -l kubernetes.io/service-name=<svc>` | Does the Service actually have pod IPs behind it? |
| `kubectl port-forward svc/<svc> 8080:80` | Test a service from your laptop, bypassing ingress |
| `kubectl top pods` / `kubectl top nodes` | CPU/memory usage (metrics-server) |

| Pod status / reason | Typical cause | Fix |
| --- | --- | --- |
| `Pending` | Not enough CPU/memory on nodes, no node matches a taint or selector, PVC not bound | Lower requests, add nodes or the cluster autoscaler, add a toleration |
| `ImagePullBackOff` / `ErrImagePull` | Wrong image or tag, AKS has no **AcrPull** (`--attach-acr` missing), private registry without a pull secret | Fix the tag, `az aks update --attach-acr` |
| `CrashLoopBackOff` | App exits on start: missing env var or secret, bad config, failing liveness probe | `kubectl logs --previous`, `describe` |
| `OOMKilled` (exit code 137) | Memory above the **limit** | Raise the memory limit, fix the leak |
| Running but no traffic | Service **selector doesn't match** pod labels, wrong `targetPort`, readiness probe failing | Check EndpointSlices, labels, ports |

- **Container insights** (Azure Monitor add-on: `az aks enable-addons -a monitoring`) sends logs to Log Analytics. Key tables: **`ContainerLogV2`** (stdout/stderr), **`KubePodInventory`**, **`KubeEvents`**, **`KubeNodeInventory`**, `InsightsMetrics`. **Managed Prometheus + Managed Grafana** handle metrics.
```kusto
ContainerLogV2
| where PodNamespace == "ai-workloads" and LogMessage has "error"
| summarize count() by PodName, bin(TimeGenerated, 5m)

KubeEvents
| where Reason in ("BackOff", "Failed", "FailedScheduling", "OOMKilling")
| project TimeGenerated, Namespace, Name, Reason, Message
```

## Topology
1. Need not to understand for exam
```mermaid
graph TD
    subgraph FleetLayer ["Azure Kubernetes Fleet Manager (Optional Enterprise Layer)"]
        Fleet["Fleet Resource Manager"]
        FleetPolicy["Multi-Cluster Workload & Upgrade Placement"]
        Fleet --> FleetPolicy
    end

    subgraph Cluster1 ["AKS Cluster 1 (Managed Control Plane)"]
        CP1["Kubernetes Control Plane API"]
        
        subgraph NodePoolA ["Node Pool 1 (System Pool)"]
            Node1["System Node (VM)"]
            CorePods["System Pods / Core Services"]
            Node1 --- CorePods
        end

        subgraph NodePoolB ["Node Pool 2 (User / GPU Pool)"]
            Node2["Worker Node (VM)"]
            Node3["Worker Node (VM)"]
            AppPod1["App / AI Pod"]
            AppPod2["App / AI Pod"]
            Node2 --- AppPod1
            Node3 --- AppPod2
        end

        CP1 --> NodePoolA
        CP1 --> NodePoolB
    end

    subgraph Cluster2 ["AKS Cluster 2 (Managed Control Plane)"]
        CP2["Kubernetes Control Plane API"]
        NodePoolC["Node Pool 1"]
        CP2 --> NodePoolC
    end

    FleetPolicy -->|Orchestrates| CP1
    FleetPolicy -->|Orchestrates| CP2

    classDef optional fill:#f9f9f9,stroke:#999,stroke-dasharray: 5 5;
    class FleetLayer optional;
```

## Authentication to talk with other resources.
1. Need to use UAMI (User-Assigned Managed Identity) for authentication with Azure resources (**Microsoft Entra Workload ID**). In this case you need to:
    - Create a UAMI in Azure Portal. Note its Client ID and Resource ID.
    - Example UAMI command:
      ```bash
      az identity create --name my-uami --resource-group my-resource-group --location my-location
      UAMI_CLIENT_ID=$(az identity show --name $UAMI_NAME --resource-group $RESOURCE_GROUP --query 'clientId' -o tsv)
      UAMI_PRINCIPAL_ID=$(az identity show --name $UAMI_NAME --resource-group $RESOURCE_GROUP --query 'principalId' -o tsv)
      ```
    - Not required to assign role to UAMI.
    - Then create a Service Account in the AKS cluster, using the UAMI's Client ID and Resource ID.
    - Example of Service Account:
      ```bash
      apiVersion: v1
      kind: ServiceAccount
      metadata:
        annotations:
          azure.workload.identity/client-id: <UAMI_CLIENT_ID>
        name: azure-workload-identity
        namespace: default
      ```
    - Enable workload identity in AKS (needs the **OIDC issuer** too):
      ```
      az aks update \
        --resource-group myResourceGroup \
        --name myAKSCluster \
        --enable-oidc-issuer \
        --enable-workload-identity \
        --attach-acr <acr-name>
      ```
    - Link the UAMI to the Service Account in AKS, create Federated Identity:
      ```
      AKS_OIDC_ISSUER=$(az aks show --resource-group <resource-group> --name <cluster-name> --query "oidcIssuerProfile.issuerUrl" -o tsv)

      az identity federated-credential create \
        --name <federated-identity-name> \
        --identity-name <workload-identity-name> \
        --resource-group <resource-group> \
        --issuer "$AKS_OIDC_ISSUER" \
        --subject "system:serviceaccount:<namespace>:<service-account-name>" \
        --audiences "api://AzureADTokenExchange"
      ```
    - Each resources that needs to be accessed by the pod needs to be assigned to the UAMI in Azure Portal. I.e assign the role to UAMI's UAMI_PRINCIPAL_ID.
    - Federated Identity is required! A ServiceAccount (SA) is a Kubernetes concept (it only exists inside your cluster). A UAMI is an Azure concept (it exists in Entra ID / Azure AD). By default, Azure has absolutely no idea what a Kubernetes ServiceAccount is. The Federated Credential is the literal "bridge of trust" between these two entirely different systems. "Hey Azure, if you ever receive a token request that is cryptographically signed by my specific AKS cluster ($AKS_OIDC_ISSUER), AND the subject asking for it is exactly system:serviceaccount:walcron-app:walcron-sa, I want you to trust that request and let them act as my UAMI."
    - Bind pod with the service-account
      ```yaml
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: study-buddy-api
        namespace: ai-workloads
      spec:
        replicas: 2
        template:
          metadata:
            labels:
              app: study-buddy
              # 1. REQUIRED: Triggers the AKS webhook to inject the tokens
              azure.workload.identity/use: "true" 
          spec:
            # 2. REQUIRED: Run as the ServiceAccount we annotated in Step 1
            serviceAccountName: study-buddy-sa
      ```
2. A system-assigned managed identity doesn't work for workload identity: federated credentials can only be added to a **user-assigned** identity (or an Entra app registration).
    - Note: **Pod-managed identity (aad-pod-identity) is deprecated**. Workload identity replaced it. If an answer says "pod-managed identity", it's the old approach.
3. Need to use workload identity for authentication with Azure resources.
4. Service Principal (Client ID + Client Secret) do work, but is not recommended, it can be exposed.
5. For repository, it needs to be specified in Kubernetes.
```bash
kubectl create secret docker-registry ghcr-secret \
    --namespace $NAMESPACE \
    --docker-server=ghcr.io \
    --docker-username=$GHCR_USERNAME \
    --docker-password=$GHCR_PASSWORD \
    --docker-email="noreply@example.com" \
    --dry-run=client -o yaml | kubectl apply -f -

#or 
az aks update --resource-group rg --name myAKS --attach-acr myacr
```

### Overall
1. Create the Azure Identity (UAMI) - You start in Azure by creating a User-Assigned Managed Identity. This identity is given the permissions (RBAC roles) to access target resources like Key Vault or Azure OpenAI.
2. Create the Kubernetes Service Account - Inside your cluster, you create a standard Service Account and annotate it with the UAMI's Client ID so Kubernetes knows they are linked.
3. Enable Workload Identity on AKS - You turn on the feature on your cluster, which spins up the cluster's public OIDC Issuer URL (acting as your cluster's official "Passport Office").
4. Build the Bridge (Federated Credential) - Azure and Kubernetes don't automatically know about each other. By creating a Federated Credential in Azure Entra ID, you tell Azure: "Trust tokens coming from this specific AKS OIDC URL, but only if they originate from this exact Kubernetes Service Account."
5. In your Deployment YAML, you specify the serviceAccountName and the webhook label (azure.workload.identity/use: "true"). When the pod boots up, AKS automatically injects the right configuration files so your application code can securely fetch Azure tokens passwordless.

```mermaid
graph TD
    subgraph Azure ["1. Azure Entra ID (The Cloud)"]
        UAMI["User Assigned Managed Identity (UAMI)<br/>- Has Client ID & Principal ID<br/>- Assigned permissions to Azure resources"]
        FedCred["Federated Credential<br/>(The 'Bridge of Trust')"]
        UAMI --- FedCred
    end

    subgraph AKS ["2. Azure Kubernetes Service (The Cluster)"]
        OIDC["AKS OIDC Issuer URL<br/>(The Cluster's 'Passport Office')"]
        SA["Kubernetes Service Account<br/>- Annotated with UAMI Client ID"]
        Pod["Pod / Deployment YAML<br/>- Bound to Service Account<br/>- Uses azure.workload.identity/use: true"]
        
        OIDC -.->|Cryptographically signs| SA
        SA -->|Injected into| Pod
    end

    %% The Bridge Connection
    FedCred ==>|Trusts OIDC Issuer &<br/>matches Service Account subject| OIDC
    
    %% Runtime Flow
    Pod -->|1. Requests Token| OIDC
    Pod -->|2. Presents token to Azure Entra ID| UAMI

    classDef azure fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef aks fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    class Azure azure;
    class AKS aks;
```

## Service / Virtual Service
1. To expose, use either Service or Virtual Service. Virtual Service allows you to define traffic management rules, such as routing, load balancing, and circuit breaking. Service is a simpler way to expose a service. Virtual Service is built on top of Service and uses Istio under the hood.
2. To map service to pod, use labels.
```
# Code fragment - focus on selector matching
# In your Deployment:
template:
  metadata:
    labels:
      app: inference-api     # Pods get this label

# In your Service:
selector:
  app: inference-api         # Service routes to Pods with this label
```
3. Get with `kubectl get svc public-webapp-svc`

Service Type | Exposed to Internet? | How it works in AKS | Best Used For
--- | --- | --- | ---
ClusterIP | ❌ | No | Internal-only IP address. | Backend databases, internal APIs, microservices
LoadBalancer | ✅  | Yes | AKS provisions an official Azure Public IP and Azure Load Balancer  |  Exposing a single service directly to the public web.
NodePort | ⚠️ | Port Only | Opens a specific high port (30000–32767) on all cluster VMs. | Testing or legacy setups. Rarely used in cloud production.
ExternalName | ❌ | No | Maps a local Kubernetes service name to an external DNS record. | Pointing cluster apps to an external service (e.g., Azure SQL).

## Expose Services
1. Methods to expose the service to the internet:
    - Use LoadBalancer to expose the service to the internet. Get public IP with `kubectl get svc public-webapp-svc`.
    - Use Ingress to expose the service to the internet. It is more powerful than LoadBalancer.
2. Use port-forward for debugging from local to cluster pod.
```
# Code fragment - focus on port-forwarding
kubectl port-forward <resource-type>/<resource-name> [local-port]:<remote-port> [-n <namespace>]
```

## Config Map 
1. Link [here](https://learn.microsoft.com/en-us/training/modules/configure-apps-azure-kubernetes-service/2-define-configmaps?pivots=text)
2. ConfigMap: A ConfigMap is an API object used to store non-confidential data in key-value pairs. It allows you to decouple configuration from your application code, making it easier to manage and update configurations without rebuilding your application image.
3. Secret: A Secret is an API object used to store sensitive data in key-value pairs. To allow integration with Azure Key Vault, you need to enable `--enable-addons azure-keyvault-secrets-provider`. See [link](https://learn.microsoft.com/en-us/azure/aks/csi-secrets-store-driver?pivots=azure-cli-create).
4. Maximum size for a ConfigMap is 1 MiB.
5. Maximum size for a Secret is 1 MiB.
6. Use _valueFrom_ or _envFrom_ to inject ConfigMap into container.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web-api
  template:
    metadata:
      labels:
        app: web-api
    spec:
      containers:
      - name: api
        image: myregistry.azurecr.io/web-api:v1
        env:
        - name: FEATURE_X_ENABLED
          valueFrom:
            configMapKeyRef: # which configMap to use
              name: app-settings
              key: FEATURE_X_ENABLED
        # Alternative: load all keys as environment variables
        # envFrom: # load all key-value pairs in app-settings as environment variables
        # - configMapRef:
        #     name: app-settings
```
7. For larger configuration files or binary data, use persistent volumes or external configuration services. 
```
# Code fragment - focus on volume mount
volumes:
- name: config-volume
  configMap:
    name: app-settings
    # Optional: select specific keys to mount as files
    # items:
    # - key: app.config
    #   path: application.conf
containers:
- name: api
  volumeMounts:
    - name: config-volume
    mountPath: /app/config
    readOnly: true
```

## Connecting to ACR
1. Requires ACR to be attached to the AKS cluster using `az aks update --resource-group rg --name myAKS --attach-acr myacr` or use the Azure Container Registry task to build the image and push it to ACR. In the Exam, you will not be able to connect to ACR, so you need to use Azure Container Registry task to build the image and push it to ACR.
2. Kubernetes needs to be allowed to pull image from ACR. Use `az aks update --name <aks-name> --resource-group <resource-group> --attach-acr <acr-name>`. Behind the hood with '--attach-acr' it does:
    - It looks up the Kubelet Managed Identity (or Service Principal) that is attached to your AKS agent nodes.
    - It goes to your Azure Container Registry.
    - It creates an Azure RBAC role assignment, granting the "AcrPull" role to the AKS Kubelet identity, scoped to that specific registry.

## Storage
1. Link [Container Storage](https://learn.microsoft.com/en-us/azure/storage/container-storage/container-storage-introduction), [CSI](https://learn.microsoft.com/en-us/azure/aks/csi-storage-drivers?pivots=azure-disks)
2. Volume to choose:
    - **CSI drivers** (Azure Disk `managed-csi`, Azure Files `azurefile-csi`, Blob): the standard, built-in way. Disk = ReadWriteOnce (one node), Files = ReadWriteMany (shared).
    - Azure Container Storage - Requires to be enabled `az aks update -n myAKSCluster -g myResourceGroup --enable-azure-container-storage ephemeralDisk`, then in YAML specify `storagePools` in `storageClass`.
3. Choose Azure Container Storage for data-heavy AI workloads (like vector databases) because it pools underlying hardware—like lightning-fast local NVMe drives—into a unified, software-defined layer. It also bypasses standard Azure Disk attach/detach bottlenecks, enabling much faster pod failovers and volume scaling across your cluster.

## Advantage over ACA
1. Complete control over the environment.
2. Can use any container image.
3. Can choose VM. AKS allows you to pick the exact Azure VM SKU (e.g., you specifically want Nvidia A100s, V100s, or T4s). ACA gives you "T-shirt sizes" for GPU profiles, which limits your hardware tuning capabilities.
4. Support different node pools. 
5. Support CSI storage.
6. Full Kubernetes API: custom operators (KAITO, Istio), DaemonSets, network policies, any Helm chart. (Dapr is available on **both**: built-in on ACA, an extension on AKS, so it's not a differentiator.)

## Disadvantage compared to ACA
1. More complicated setup and management.

## Pod Scaling
1. Horizontal pod autoscaling. Not great it only checks on health and CPU/Memory usage and not based on external events.
```bash
kubectl apply -f hpa-scale-up.yaml
```
2. KEDA scaler (this does not include authentication, to allow authentication you need TriggerAuthentication/Subscription)
```bash
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: queue-scaler
  namespace: ai-workloads
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-api
  minReplicaCount: 1
  maxReplicaCount: 10
  triggers:
    - type: azure-queue
    metadata:
      queueName: ai-tasks
      queueLength: "10"
      connectionStringFromEnv: QUEUE_CONNECTION_STRING
```
3. This is a trigger authentication, the namespace must be the same as ScaledObject.
```bash
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata:
  name: azure-queue-auth
  namespace: ai-workloads       # Must be in the same namespace as the ScaledObject
spec:
  podIdentity:
    provider: azure-workload
    identityId: "11111111-2222-3333-4444-555555555555" # The Client ID of your UAMI
```
4. But this is only a part, you also need to add authentication to KEDA in the federated credentials.
```bash
az identity federated-credential create \
    --name "keda-queue-scaler-auth" \
    --identity-name "my-uami-name" \
    --resource-group "my-rg" \
    --issuer "<AKS-OIDC-ISSUER-URL>" \
    --subject "system:serviceaccount:keda:keda-operator" \
    --audience "api://AzureADTokenExchange"
```

## Cluster scaling
1. Manual
2. Automatic Scaling (The Cluster Autoscaler)
What it is: The cluster automatically adds or removes nodes based on real-time pod demands.

How it works: You set a minimum and maximum boundary (e.g., Min: 1, Max: 5).

Under the hood:

If your Horizontal Pod Autoscaler (HPA) or KEDA spins up more pods, and those pods enter a Pending state because your current nodes are out of CPU/Memory, the Kubernetes Cluster Autoscaler detects the bottleneck.

The Cluster Autoscaler talks to Azure and instructs the underlying VMSS to spin up a new virtual machine.

Once the VM boots and joins the cluster, Kubernetes safely schedules the pending pods onto it.

Conversely, if nodes remain underutilized for a sustained period, the Cluster Autoscaler cordons, drains, and tells VMSS to delete the idle nodes down to your minimum limit.

## Troubleshooting
1. Inspect Services using kubectl
You can use kubectl commands to examine Services in detail:

```bash
kubectl get service -n ai-workloads
kubectl describe service <service-name> -n ai-workloads
kubectl get endpointslices -l kubernetes.io/service-name=<service-name> -n ai-workloads
```

2. In the Service definition, you check:
    - Selector labels that should match pod labels
    - Ports and targetPorts that should align with container ports
    - EndpointSlices that list the actual pod IPs that receive traffic
    - If a Service has no EndpointSlices, your AI API can't receive traffic even if pods are healthy. Resolving label mismatches or port configuration restores connectivity.

## Azure Container Interface (CNI)
1. Kubernetes uses Container Networking Interface (CNI) plugins to manage networking in Kubernetes clusters. CNI plugins handle assigning IP addresses to pods, routing network traffic between pods, routing Kubernetes service traffic, and more.
2. Azure CNI plugin assigns each pod a virtual network IP address from the subnet, which enables AKS pods to communicate directly with other resources in your Azure virtual network.
3. CNI with AKS - choose correct mode
    - Azure CNI: Requires an address space that has enough unreserved IP addresses for all pods across all nodes.
![Container Network Interface](img/cni.png)

### Question
1. You must deploy an AKS cluster so the Kubernetes API server is accessible only from inside your virtual network (no public endpoint), while cluster nodes still need outbound access to pull container images. Which configuration should you choose?
    - A) Create a standard AKS cluster and restrict access with an Azure Firewall rule.
    - B) Enable an AKS private cluster so the API server has a private endpoint in the VNet. **ANSWER**
    - C) Deploy the API server behind an Azure Application Gateway and disable the public endpoint.
    - D) Use Azure CNI with kubenet to remove the API server public endpoint.


## Need to read
1) AKS security & best practices (Microsoft)
    - https://learn.microsoft.com/azure/aks/security-best-practices
    - https://learn.microsoft.com/azure/aks/use-azure-policy
2) AKS and Azure networking (Azure Container Interface)
    - Azure CNI & networking for AKS: https://learn.microsoft.com/azure/aks/configure-azure-cni
    - Azure Firewall overview: https://learn.microsoft.com/azure/firewall/overview
    - Azure NAT Gateway: https://learn.microsoft.com/azure/virtual-network/nat-gateway/nat-overview
3) Core Kubernetes primitives (official k8s docs)
    - Namespaces: https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/
    - RBAC: https://kubernetes.io/docs/reference/access-authn-authz/rbac/
    - ResourceQuota: https://kubernetes.io/docs/concepts/policy/resource-quotas/
    - LimitRange: https://kubernetes.io/docs/concepts/policy/limit-range/
    - NetworkPolicy: https://kubernetes.io/docs/concepts/services-networking/network-policies/
    - Taints & Tolerations: https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/
    - Pod Security Admission & Pod Security Standards: https://kubernetes.io/docs/concepts/security/pod-security-admission/ and https://kubernetes.io/docs/concepts/security/pod-security-standards/
4) Network plugin / egress controls
    - Project Calico (network policies & egress support): https://docs.projectcalico.org/
5) Admission/Policy engines (enforcement)
    - Azure Policy + Gatekeeper for AKS: https://learn.microsoft.com/azure/aks/gatekeeper-overview and https://learn.microsoft.com/azure/aks/use-azure-policy
    - Open Policy Agent Gatekeeper: https://open-policy-agent.github.io/gatekeeper/ (policy examples)
    - Kyverno (policy engine that many teams prefer for Kubernetes-native policies): https://kyverno.io/
6) Image registry / ACR guidance
    - Azure Container Registry docs: https://learn.microsoft.com/azure/container-registry/
    - Enforce allowed registries via admission controllers (Gatekeeper/Kyverno policy examples) — see Kyverno/Gatekeeper examples pages.
7) Security Policy
    - https://learn.microsoft.com/en-us/azure/aks/network-policy-best-practices

## Thoughts
Sure! The way Kubernetes handles network traffic can be a bit confusing at first because it uses a layered approach.

Here is the breakdown of Service vs Ingress vs VirtualService, and why the plan uses an Ingress.

### Kubernetes Service (Layer 4)
A Service is a core Kubernetes concept used to group your pods together under a single IP address.

ClusterIP (Internal): By default, a Service is internal. It allows App A to talk to App B inside the cluster. (This is what is defined in the service-ingress.yaml artifact).
LoadBalancer (External): You can expose your app directly to the internet by changing the Service type to LoadBalancer. When you do this, AKS talks to Azure to automatically provision a public Azure Standard Load Balancer.
The Catch: A Load Balancer operates at Layer 4 (TCP/UDP). It does not understand HTTP. It cannot do URL-based routing (e.g., send /api to one pod and /web to another), it cannot easily handle CORS, and it cannot terminate SSL/HTTPS certificates effectively. Also, if you have 10 apps, you will pay for 10 Public IP addresses.
### Kubernetes Ingress (Layer 7) - The Recommended Approach
An Ingress solves the limitations of the LoadBalancer. It is a "smart router" for HTTP/HTTPS traffic.

In the script, we installed the NGINX Ingress Controller. This controller creates one Azure Load Balancer with one Public IP.
The Ingress YAML you deploy acts as the configuration rulebook for NGINX.
Why we use it: It operates at Layer 7. It understands hostnames (www.walcron.com), URL paths, and can terminate SSL certificates. Most importantly for your app, we can use Ingress annotations (like nginx.ingress.kubernetes.io/enable-cors: "true") to perfectly replicate the CORS rules you had set up in your Azure Container App environment!
### VirtualService (Istio / Service Mesh)
I saw your note in AzureKubernetes.md about VirtualService. It is important to clarify: A VirtualService is not a native Kubernetes object.

It is a custom resource that only exists if you install a Service Mesh called Istio into your cluster.
If you use Istio, you replace the NGINX Ingress Controller with an Istio Gateway, and you replace the Ingress YAML with a VirtualService YAML.
Why use VirtualService? It is incredibly powerful. It allows for advanced traffic management like sending 90% of traffic to v1 of your app and 10% to v2 (Canary deployments), automatic retries, and circuit breakers.
Should you use it? Since you are already using Dapr, I recommend against using Istio right now. Dapr and Istio overlap significantly. Dapr already handles service-to-service mTLS encryption, observability, and retries. Running both Dapr and a Service Mesh like Istio at the same time is extremely complex and usually overkill unless you have a massive enterprise microservice architecture.
Summary
To directly answer your question:

Can you use a Service to expose it? Yes (using type: LoadBalancer), but you lose CORS, SSL termination, and path-based routing. It's too basic for web apps.
Can you use a VirtualService? Yes, but it requires installing Istio, which is very complex and overlaps with your existing Dapr setup.
Why Ingress? It is the sweet spot. It provides the exact Layer 7 HTTP routing, CORS support, and SSL capabilities that your Azure Container App was giving you out of the box, without the overhead of a full Service Mesh.

## Sample question
1. You have an AKS cluster and an Azure Container Registry (ACR) in the same subscription. You want AKS to pull container images from ACR without storing credentials in Kubernetes. Which configuration is the most secure and recommended approach?
    A. Create a Kubernetes imagePullSecret with ACR admin credentials and reference it in pod specs.
    B. Enable the ACR admin user and configure the cluster to use those credentials.
    C. *Assign the AKS cluster’s managed identity the AcrPull role on the ACR resource.
    D. Whitelist the AKS node public IP addresses in the ACR network rules so no auth is required.
2) You want to use your organization's cloud identity accounts to control who can administer Kubernetes resources in your AKS cluster. Which approach is recommended now that Azure AD is rebranded?
    A. Create equivalent local Kubernetes users and map them to Microsoft Entra groups.
    B. *Integrate the cluster with Microsoft Entra ID (formerly Azure AD) and use Kubernetes RBAC tied to Entra principals.
    C. Use the cluster service principal as the single admin and share its credentials with operators.
    D. Rely only on Kubernetes RoleBindings without integrating Microsoft Entra ID.
3. Your application running in AKS needs to access Azure Key Vault without storing long-lived credentials in pods. Which is the best, recommended pattern?
    A. Store a service principal secret in a Kubernetes Secret and mount it into pods.
    B. *Use Microsoft Entra Workload ID (the replacement for the deprecated pod-managed identities) so pods can obtain short-lived tokens to access Key Vault.
    C. Use imagePullSecrets to provide Key Vault credentials to pods.
    D. Copy secrets from Key Vault into Kubernetes Secrets and update them manually.
4. You need to enforce Kubernetes NetworkPolicies in AKS so pods in one namespace cannot reach pods in another. Which configuration should you choose when creating the cluster?
    A) Use the kubenet network plugin and deploy Calico as a DaemonSet to enforce NetworkPolicies.
    B) *Use Azure CNI and select the Azure Network Policy option for the cluster (Calico or Cilium are also valid network policy engines).
    C) NetworkPolicies are not supported on AKS.
    D) Use Azure CNI with default routing; AKS will automatically isolate namespaces without further configuration.
5. You want node pools to scale automatically based on pending pods. Which is the correct requirement and configuration for AKS cluster autoscaler?
    A) Cluster autoscaler works only with Availability Set-backed node pools; enable autoscaler and set the min/max for the node pool.
    B) No special configuration is needed; AKS autoscaler is on by default for all node pools.
    C) *Use Virtual Machine Scale Set (VMSS)-backed node pools and enable the cluster autoscaler for the node pool with appropriate min and max node counts.
    D) AKS does not support autoscaling; you must write custom scripts to add/remove nodes.
6. You want to collect container logs and performance metrics from an AKS cluster into Azure for alerting and troubleshooting. Which configuration is required?
    A) Install a third-party Fluentd daemonset and forward logs to Azure Monitor directly.
    B) *Enable Azure Monitor for containers (Container insights) and connect the cluster to a Log Analytics workspace.
    C) Configure each application to push logs to an Event Hub and then ingest into Azure Monitor.
    D) Enable diagnostic settings on the AKS resource; this alone will capture container stdout/stderr and metrics into Azure Storage.
7. Your application must scale automatically when load increases. You want pods to scale based on CPU usage and the cluster to add nodes when there are not enough resources. Which combination should you use?
    A) Virtual Node + manual VMSS autoscale.
    B) *Horizontal Pod Autoscaler (HPA) for pods and Cluster Autoscaler (node autoscaler) for nodes.
    C) KEDA alone for both pod and node scaling.
    D) Use only VM scale set autoscale rules based on average CPU across VMs.    