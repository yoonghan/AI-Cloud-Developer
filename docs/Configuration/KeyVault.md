# Key Vault

!!! tip "Exam objective"
    *Secure secrets by using Azure Key Vault, including rotation and retrieval* (domain "Secure, monitor, and troubleshoot", 20–25%).
    Expect: data-plane vs control-plane roles, soft delete/purge protection, rotation with Event Grid, Key Vault references in App Service/Functions/Container Apps, SDK retrieval.

1. You cannot change retention period of soft delete once created.
2. Throttling limits are per vault, per region, **per 10 seconds** (not per second). For secrets it's roughly **4,000 transactions per 10 seconds**. Above that you get **HTTP 429** and must back off (the SDKs retry with exponential back-off). The fix is to **cache** secrets in the app or use App Configuration references; don't call Key Vault on every request.
3. Endpoint: `https://<vault-name>.vault.azure.net/`. Names are globally unique.

## Tiers
1. Standard tier: Encrypts keys using software libraries validated to FIPS 140 Level 1. This tier is suitable for most application scenarios where software-protected keys provide sufficient security.
2. Premium tier: Protects keys using FIPS 140-3 Level 3 validated hardware security modules (HSMs). Key material never leaves the HSM boundary. You can choose this tier when regulatory or compliance requirements mandate HSM-protected keys.
3. Both tiers have the same features and the same price for secrets. Premium adds **HSM-protected keys** (key type `RSA-HSM`, `EC-HSM`), which cost more.
4. **Managed HSM** is a separate, single-tenant, fully managed HSM pool (FIPS 140-3 Level 3) for the strictest compliance. It holds keys only, no secrets or certificates.

## Limitation
1. Vault names: 3 to 24 characters, alphanumerics and hyphens, must start with a letter, globally unique.
2. Secret
    - Value up to **25 KB**
    - Name up to **127 characters** (alphanumerics and dashes)
    - Secrets are just strings: Key Vault doesn't interpret them. `content_type` is only a hint.
3. Key
    - Keys support RSA (2048, 3072, and 4096 bit)
    - elliptic curve (P-256, P-256K, P-384, P-521)
    - symmetric (oct) key types (Managed HSM only)
    - Keys never leave the vault: you call **operations** (encrypt, decrypt, sign, verify, wrapKey, unwrapKey) via `CryptographyClient`. You can't "download" a private key.
4. Certificates
    - X.509 certificates along with their private keys
    - Creating a certificate creates **three objects**: a certificate, an addressable **key** and an addressable **secret** (the secret holds the PFX/PEM with the private key). This is why "read a certificate's private key" requires secret permissions.

# RBAC
!!! note "Permission model"
    Key Vault has two permission models: **Azure RBAC** (recommended, the default for new vaults) and legacy **Vault access policies**. Under access policies, anyone with Contributor on the vault can grant *themselves* data access, which is a classic exam security trap. With RBAC, data access is controlled by the data-plane roles below.

1. Control plane (manage the vault resource: create, delete, networking, tags)
    - Owner - can manage user access.
    - Contributor / **Key Vault Contributor** - can manage the vault but **cannot read** secrets, keys or certificates.
2. Data plane (THIS IS REQUIRED TO LIST SECRETS/KEYS/CERTIFICATES)
    - Key Vault Secrets User: Grants read-only access to secret values, including the ability to read certificate private keys stored as secrets. Assign this role to application managed identities that need to retrieve credentials at runtime.
    - Key Vault Secrets Officer: Grants full management permissions on **secrets**(no key and certificate), including create, update, delete, and list operations. Assign this role to operators or CI/CD pipelines responsible for secret lifecycle management.
    - Key Vault Crypto User: perform cryptographic operations with keys (encrypt/decrypt/sign/wrap).
    - Key Vault Crypto Officer: manage keys (create, rotate, delete), no secrets.
    - Key Vault Crypto Service Encryption User: wrap/unwrap only. Give this to a **service's managed identity for CMK** (e.g. Storage, Cosmos DB, ACR encrypting with your key).
    - Key Vault Certificates Officer: manage certificates.
    - Key Vault Administrator: Grants all data plane operations on keys, secrets, and certificates. This role doesn't grant control plane permissions to manage the vault resource itself or modify role assignments.
    - Key Vault Reader: Grants read access to vault metadata (such as secret names and properties) without revealing secret values or key material. Useful for monitoring and discovery tools that need to verify which secrets exist without accessing their contents.
3. Apply **least privilege** and scope narrowly. Roles can be assigned at the vault scope or on an **individual secret/key/certificate**. A common recommendation is one vault per application per environment.

## Networking
1. **Firewall**: allow selected VNets/IP ranges. "Allow trusted Microsoft services to bypass this firewall" lets services like App Service deployments and Azure Backup through.
2. **Private endpoint**: private IP in your VNet. Needs a Private DNS zone **`privatelink.vaultcore.azure.net`** linked to the VNet so `<vault>.vault.azure.net` resolves to the private IP.
3. Network access never replaces authentication: the caller still needs a data-plane role.

## Soft delete
- Enable by default during vault creation.
- Once enabled cannot disable (it is now mandatory for all vaults).
- Retention is 7 - 90days (default 90). Can be set only during creation.
- While an object is soft-deleted, its **name can't be reused**. You must **recover** it or **purge** it first. This is a common error when re-running deployment scripts.
- Key Vault itself is soft-deleted, its RBAC role assignments and Event Grid subscriptions are also deleted.

### Purge Protection
- Prevents permanent deletion of soft-deleted objects during the retention period.
- Once enabled cannot disable.
- **Required** (together with soft delete) for any vault used for customer-managed keys (CMK).

## Versioning
- Every update creates a **new version**; old versions stay readable.
- A versionless URI (`https://myvault.vault.azure.net/secrets/api-key`) always returns the **latest** version. Add the version ID to pin a specific one (`.../secrets/api-key/<version-id>`).
- You can disable a version, or set `not_before` / `expires_on` on it.

## Retrieval (SDK)
```python
from azure.identity import DefaultAzureCredential
from azure.keyvault.secrets import SecretClient

client = SecretClient(vault_url="https://myvault.vault.azure.net/", credential=DefaultAzureCredential())

secret = client.get_secret("openai-api-key")              # latest version
old = client.get_secret("openai-api-key", version="abc123") # specific version
print(secret.value, secret.properties.version, secret.properties.expires_on)

for props in client.list_properties_of_secrets():          # names + metadata only, NO values
    print(props.name)
```
- Clients: `SecretClient` (azure-keyvault-secrets), `KeyClient` + `CryptographyClient` (azure-keyvault-keys), `CertificateClient` (azure-keyvault-certificates).
- Listing returns properties only; you need `get_secret` (and Secrets User) to see the value.
- `begin_delete_secret()` is a long-running operation (soft delete), then `purge_deleted_secret()` or `begin_recover_deleted_secret()`.

## Rotation
1. Manual: set a new value, which creates a new version. Apps using versionless URIs pick it up on their next fetch or refresh.
2. Automatic, which differs by object type:
    - **Keys**: native **rotation policy** (e.g. rotate every 90 days, notify 30 days before expiry). Key Vault creates the new key version itself.
    - **Certificates**: lifetime actions with an integrated CA (DigiCert/GlobalSign) **auto-renew**; otherwise "email contacts" at a % of lifetime.
    - **Secrets**: **no built-in rotation**, because Key Vault doesn't know how to change a database password. Pattern: set `expires_on`, subscribe to the **`SecretNearExpiry`** Event Grid event, and have an **Azure Function** generate the new credential at the source and write a new secret version.
3. Event Grid events (Microsoft.KeyVault.*):
    - CertificateNewVersionCreated / CertificateNearExpiry (30 days before) / CertificateExpired
    - SecretNewVersionCreated / SecretNearExpiry (30 days before) / SecretExpired
    - KeyNewVersionCreated / KeyNearExpiry (30 days before) / KeyExpired
    - VaultAccessPolicyChanged
4. Dual credential rotation (for services with two keys, e.g. Storage account key1/key2, Cosmos primary/secondary)
    - Apps use key1 while the function regenerates key2 and stores it as the new secret version, then the next rotation alternates. There's no downtime because one valid credential is always in use.
5. Secrets can be set to expired manually.
```python
client.set_secret(
    "openai-api-key",
    "sk-newkey789",
    expires_on=expiration_date,
    content_type="text/plain",
    tags={"rotation-policy": "90-days", "service": "azure-openai"}
)
```
6. Note: `expires_on` is **informational**. Key Vault still returns an expired secret through the data-plane API; it only fires events. Disabling a version (`enabled=False`) blocks reads.

## Key Vault references (App Service / Functions / Container Apps)
1. App Service and Functions app setting:
    - `@Microsoft.KeyVault(SecretUri=https://myvault.vault.azure.net/secrets/api-key/)`
    - `@Microsoft.KeyVault(VaultName=myvault;SecretName=api-key)`
2. Uses the **system-assigned** identity by default. To use a user-assigned identity, set `keyVaultReferenceIdentity` on the app.
3. A versionless reference is re-fetched **within 24 hours**. Any change to the app's configuration (or restarting) forces an immediate re-fetch.
4. Container Apps: define a secret with `keyVaultUrl` + `identity`, then reference it from env vars with `secretRef`. Changing the secret does NOT create a new revision; restart the revision or deploy a new one.
5. AKS: **Secrets Store CSI Driver** (`azure-keyvault-secrets-provider` add-on) with a `SecretProviderClass`. It mounts secrets as files and can optionally sync them to Kubernetes Secrets.

## Caching
1. Due to limit on query, good to cache.
2. To invalidate caching
    - Use a special key. Sentinal Key Pattern.
    - Subscribe to Event Grid (`SecretNewVersionCreated`)
    - Use App Config as the cache (Key Vault references + `secret_refresh_interval`)

## Good to know.
- App Config can be free.
- Has purge protection/softdelete
- Use **managed identities**. Storing a client secret to fetch secrets is a "secret zero" problem the exam wants you to avoid.
