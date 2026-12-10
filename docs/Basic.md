# Basic

## Enable

```bash
az extension add --name containerapp # Container Apps
az provider register --namespace Microsoft.App # Container Apps
az provider register --namespace Microsoft.OperationalInsights # Log Analytics
az provider register --namespace Microsoft.ContainerRegistry # ACR
az provider register --namespace Microsoft.EventGrid # Event grid

az extension add --name eventgrid --yes # Enable for Standard Tier namespace
```

## Authentication
1. `DefaultAzureCredential` tries credentials in order and uses the **first one that works**:

- EnvironmentCredential: Reads AZURE_CLIENT_ID, AZURE_TENANT_ID, and AZURE_CLIENT_SECRET environment variables for service principal authentication.
- WorkloadIdentityCredential: Authenticates using Kubernetes workload identity tokens.
- ManagedIdentityCredential: Uses the Azure managed identity (system-assigned or user-assigned) attached to the compute resource.
- Developer tools: Visual Studio / VS Code, **AzureCliCredential** (`az login`), **AzurePowerShellCredential** (`Connect-AzAccount`), **AzureDeveloperCliCredential** (`azd auth login`). The exact order of the developer tools differs slightly per language SDK, so don't memorise it. Do remember: **environment → workload identity → managed identity → developer tools**.

2. Exam consequences:
    - The **same code** works locally (your `az login`) and in Azure (managed identity), so you change no code.
    - If `AZURE_CLIENT_SECRET` etc. are set in the app's environment, the **service principal wins over the managed identity**. Leftover env vars are a classic "why is it using the wrong identity" question.
    - **User-assigned managed identity**: set **`AZURE_CLIENT_ID`** = the UAMI's client ID (or pass `managed_identity_client_id`). Otherwise, with several identities attached, it can't choose.
    - In production, many teams use `ManagedIdentityCredential` directly (faster, more predictable).
3. Token **scopes** to know:

| Service | Scope / audience |
| --- | --- |
| Azure Resource Manager | `https://management.azure.com/.default` |
| Key Vault | `https://vault.azure.net/.default` |
| Storage | `https://storage.azure.com/.default` |
| Azure Database for PostgreSQL | `https://ossrdbms-aad.database.windows.net/.default` |
| Redis | `https://redis.azure.com/.default` |
| Azure OpenAI / Foundry | `https://cognitiveservices.azure.com/.default` |
| Service Bus / Event Hubs | `https://servicebus.azure.net/.default` / `https://eventhubs.azure.net/.default` |

4. **Managed identity types**:
    - **System-assigned**: tied to one resource's lifecycle (deleted with it), one per resource.
    - **User-assigned**: a standalone resource, shareable across many apps, survives app deletion. Pick this when several apps need the same permissions, or the identity must exist **before** the app (e.g. to grant AcrPull before the first image pull).

## Azure Files
1. Container App/Container Instances or Kubernetes can connect to Azure File directly. Because Azure Files operates as a managed SMB file share, it allows multiple containers within the exact same container group to mount the volume and read/write to the persistent storage simultaneously.
2. Containers (ACI, ACA) defaults has 10GB and ephermeral. It's simply a local disk space sliced out of the underlying host Virtual Machine that Microsoft is using to run your container.
3. AKS uses a seamless automation process called Dynamic Provisioning using CSI (Container Storage Interface) drivers to create storage. Need to request via PersistentVolumeClaim (PVC). In this file, you simply state what you need: "I need 50GB of storage, and I want it to use the azurefile-csi (Azure Files) or managed-csi (Azure Disks) Storage Class."
4. At the operating system level, mounting an SMB network drive in ACA or ACI currently requires the raw Storage Account Key for authentication. You pass the Storage Account Name, Storage Account Key, and File Share Name directly into this volume definition file. ACA has a specialty.

## Sovereign Cloud
To authenticate with a resource in a Sovereign Cloud, you will need to set the audience in the AppConfigurationClient constructor options.

```javascript
import { AppConfigurationClient, KnownAppConfigAudience } from "@azure/app-configuration";
import { DefaultAzureCredential } from "@azure/identity";

// The endpoint for your App Configuration resource
const endpoint = "https://example.azconfig.azure.cn";
// Create an AppConfigurationClient that will authenticate through AAD in the China cloud
const client = new AppConfigurationClient(endpoint, new DefaultAzureCredential(), {
  audience: KnownAppConfigAudience.AzureChina,
});
```

## Python codes

Concept | Python Representation | Purpose
--- | --- | ---
Null Object | None | Represents missing, empty, or unassigned data.
Null Character | '\0' | A specific character byte with the numeric value of 0. App Configuration uses it as the "no label" filter.
Empty String | "" | A string object containing zero characters.

## Network
1. Application Gateway WAF is for HTTP(S) application-layer protection.

## Dedicated Private Network
Each compute service needs its **own delegated subnet** for VNet integration:

| Service | Subnet delegation | Size |
| --- | --- | --- |
| App Service / Functions (Premium, Dedicated) | `Microsoft.Web/serverFarms` | min **/28**, recommended **/26** (room to scale out) |
| Functions Flex Consumption | `Microsoft.App/environments` | min /28 |
| Container Apps (workload profiles env) | `Microsoft.App/environments` | min **/27** |
| Container Apps (consumption-only env, legacy) | none (dedicated, empty) | min **/23** |
| Container Instances | `Microsoft.ContainerInstance/containerGroups` | any size; no other resource types |
| PostgreSQL flexible server (private access) | `Microsoft.DBforPostgreSQL/flexibleServers` | dedicated |

- VNet integration is **outbound** (the app reaches private resources). For private **inbound** access, use a **private endpoint**.

## The Golden Rules for Azure CMK
To immediately eliminate wrong answers on the exam, lock these rules into your mental map:

1. Supported RSA Sizes: For Customer-Managed Keys across Azure PaaS (like Storage, Cosmos DB, and Azure AI Services), Azure strictly supports RSA and RSA-HSM keys of sizes 2048, 3072, and 4096 bits.
2. The 1024-bit Trap: Microsoft considers RSA 1024 insecure. It is never supported for CMK. If you see 1024 in an exam option, eliminate it instantly.
3. Elliptic-Curve (EC) Keys: While EC keys are highly efficient and supported in Key Vault for things like TLS certificates, they are generally not supported for wrapping and unwrapping root data encryption keys (CMK) for most Azure services.
4. Mandatory Vault Features: You cannot use an Azure Key Vault for CMK unless both Soft Delete and Purge Protection are explicitly enabled. This protects the enterprise from accidentally deleting the key and instantly crypto-shredding their own databases.

Question: You have an Azure subscription and plan to deploy a new storage account. You need to configure Customer-Managed Key (CMK) encryption for the account. The solution must meet the following requirements:

Use a customer-managed key stored in an Azure Key Vault.

Use the maximum supported bit length to ensure the highest level of security.

Which type of key and which bit length should you use?

A. An EC key that uses the P-521 curve
B. An RSA key with a size of 1024 bits
C. An RSA key with a size of 2048 bits
D. An RSA key with a size of 4096 bits (Correct)

## Core Azure TLS Rules for Exams
1. Minimum TLS Version: Microsoft enforces TLS 1.2 as the minimum standard baseline across PaaS services (such as App Service, Azure Container Apps, and Storage Accounts). Exam distractors will often suggest TLS 1.0 or 1.1; eliminate them immediately.
2. Secure Transfer Required: For Azure Storage, this setting ensures that HTTP requests are rejected and only HTTPS traffic is permitted. For Azure App Service and Container Apps, the equivalent setting is HTTPS Only.
3. Mutual TLS (mTLS): Standard TLS only verifies the server's identity to the client. When an exam scenario requires the Azure service to cryptographically verify the calling client device without changing application code, you must enable Client Certificates (mTLS) on the App Service, Container App Ingress, or API Management gateway.

Scenario: You are architecting a secure web application hosted on Azure App Service that acts as a proxy to Azure OpenAI. Your Chief Information Security Officer (CISO) mandates the following requirements:

All traffic attempting to use deprecated cryptographic protocols must be rejected at the platform level.

Unencrypted HTTP traffic must be automatically redirected or blocked.

The App Service must verify the calling client's identity using a certificate before the request reaches your application code.

Which three configurations must you enable on the Azure App Service?

A. Set the Minimum Inbound TLS Version to 1.2 (Correct)
B. Set the Minimum Inbound TLS Version to 1.0
C. Enable HTTPS Only (Correct)
D. Configure Azure Key Vault with an RSA 4096-bit key
E. Enable Client Certificates (mTLS) (Correct)

## Compute
1. AI are *Memory* intensive. High-dimensional vector indexes (such as HNSW used in pgvector) need to be loaded entirely into RAM to perform lightning-fast similarity searches without incurring heavy disk I/O penalties. While F-Series is compute-optimized, vector databases are notoriously memory-bound for indexing and searching.