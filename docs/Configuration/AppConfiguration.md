# Azure Application Configuration

!!! tip "Exam objective"
    *Store and retrieve app configuration information by using Azure App Configuration* (domain "Secure, monitor, and troubleshoot", 20–25%).
    Expect: labels and selectors, sentinel-key refresh, Key Vault references, feature flags, snapshots, RBAC.

1. Tiers: **Free**, **Developer**, **Standard**, **Premium**. (There is no "Basic" tier; don't mix it up with Key Vault or Redis tier names.)
    - Free: 1,000 requests per **day**, 10 MB, 7 days of revision history, no SLA, 1 store per subscription
    - Developer: 6,000 requests per hour, 7 days of revision history
    - Standard: 30,000 requests per hour, 30 days of revision history
    - Premium: 30 days of revision history, **geo-replication** included
2. Possible to import/export too (`az appconfig kv import/export`: from/to a file, another App Configuration store, or App Service app settings).

| Feature | Free | Developer | Standard | Premium |
| --- | --- | --- | --- | ---|
| SLA (Service Level Agreement) | None | None (Best effort) | 99.9% | 99.99% |
| Request Quota | 1,000 / day | 6,000 / hour | 30,000 / hour | Unlimited |
| Geo-Replication | No | No | Yes (replicas are charged) | Yes (1 replica included) |
| Revision History | 7 Days | 7 Days | 30 Days | 30 Days |
| Storage Capacity | 10 MB | 500 MB | 1 GB | 4 GB |
| Soft delete / purge protection | No | No | Yes | Yes |

!!! warning "Throttling"
    When you exceed the quota, App Configuration returns **HTTP 429 Too Many Requests** with a `retry-after-ms` header. The fixes are a longer refresh interval, caching (the provider libraries cache already), a sentinel key instead of watching every key, or a higher tier.

## Authentication & RBAC
1. Two options: **access keys** (connection string with `Id`/`Secret`) or **Microsoft Entra ID** (recommended). You can disable access keys entirely (`--disable-local-auth true`).
2. Data-plane roles (needed to read/write key-values with Entra ID):
    - **App Configuration Data Reader**: read key-values. Give this to the app's managed identity.
    - **App Configuration Data Owner**: read/write/delete key-values.
3. Control-plane roles (Owner, Contributor, Reader) do **not** let you read key-values with Entra ID. A Contributor can only read them through the access keys, the same trap as with Key Vault.

## Grouping
1. Key: A case-sensitive unicode string that identifies the setting. Keys support hierarchical naming through delimiters such as : or /, which lets you organize related settings under logical groupings. 
2. Value
3. Label - Cannot be edited once created
4. Content-Type
5. Tags - useful only for Azure search, also useful for snapshot
6. NOTE: Label & Key cannot be edited after creation. The **key + label** combination must be unique, so the same key can exist once per label (e.g. `Pipeline:Model` with label `Dev` and with label `Production`).
7. Content types worth recognising:
    - Key Vault reference: `application/vnd.microsoft.appconfig.keyvaultref+json;charset=utf-8`
    - Feature flag: `application/vnd.microsoft.appconfig.ff+json;charset=utf-8`
    - JSON value: `application/json` (lets providers load it as a nested object)

## Selector
1. Enable label and select only certain values.
2. **Order matters: the last selector wins.** Put the generic (null label) selector first and the environment-specific one after it, so environment values override the defaults.
```python
selects = [
    # "\0" is the null label: selects keys that have NO label (the defaults)
    SettingSelector(key_filter="Pipeline:*", label_filter="\0"),
    # Loaded later, so it overrides the defaults. Flip the order and the defaults override Production.
    SettingSelector(key_filter="Pipeline:*", label_filter="Production"),
]
config = load(endpoint=endpoint, credential=DefaultAzureCredential(), selects=selects)
```
3. If you pass no selector at all, the provider loads **all keys with no label**.
4. Refresh
 - Create a dedicated **sentinel key** (e.g. `Sentinel`). After you change any settings, update the sentinel value last. The app watches only this one key and reloads **everything** when it changes. That cuts request counts and avoids loading half-updated settings.
 - `refresh_interval` is how often the sentinel may be checked (default 30 seconds, minimum 1 second). Refresh is **pull-based** and only happens when your code calls `refresh()` (or the middleware does it for you, as in ASP.NET Core).
 - For **push** refresh, subscribe to App Configuration Event Grid events (`Microsoft.AppConfiguration.KeyValueModified`, `KeyValueDeleted`, `SnapshotCreated`, `SnapshotModified`) and force a refresh when one arrives.
 - In most programs you don't need a selector to exclude the watch key.
```python
config = load(
    endpoint=endpoint,
    credential=DefaultAzureCredential(),
    refresh_on=[WatchKey("Sentinel")],
    refresh_interval=60
)

# Later in your application loop or request handler
config.refresh()

```
5. Trim prefix
```python
config = load(
    endpoint=endpoint,
    credential=DefaultAzureCredential(),
    trim_prefixes=["DocPipeline:"]
)
# Access "DocPipeline:OpenAI:Endpoint" as "OpenAI:Endpoint"
model_endpoint = config["OpenAI:Endpoint"]
```

## Revision
1. Only basic (7days) and higher (30days) have a revision.
2. Works like keyvault.
3. `az appconfig kv restore --name <store-name> --key "Pipeline:name" --datetime "<version-2-timestamp>"`

## Snapshot
1. Two ways to restore it.
    - Import
    - Refer via code to the snapshot
2. Snapshot cannot be deleted, can only be archived.
3. Can add filter of which key to include in snapshot. But cannot exclude.
4. Snapshot has a limit of only 1MB!
5. Archived snapshots are kept for a retention period (Free/Developer: up to 7 days, Standard/Premium: longer, up to 90 days) and are then deleted. You can recover an archived snapshot within that period.
6. Snapshots are **immutable**: the key-values in a snapshot never change, even if you edit the live keys later. That makes them ideal for "deploy exactly the configuration we tested".
```javascript
this.settings = await load(endpoint, new DefaultAzureCredential(), {
            selectors: [
                // Instead of { keyFilter: "openai*", labelFilter: undefined }
                { snapshotName: "Release_v1" } 
            ]
        });
```

```bash
az appconfig kv import \
    --name <your-app-config-name> \
    --source appconfig \
    --src-name <your-app-config-name> \
    --src-snapshot <your-snapshot-name> \
    --yes
```

## Lock
1. You can lock with. NOTE if using command `--yes` mean force.
```
az appconfig kv lock \
    --name walcronconfig \
    --key openai:domain \
    --yes
```
2. User cannot delete/modify the key

## Feature flag
1. Can be a type of
    - Switch - On/Off
    - Rollout - It uses "Targeting Filters." You define rules like: "Turn this on for the Beta Testers group, specific user han@example.com, and a random 20% of all other traffic."
    - Experiment - It uses "Variant Feature Flags", instead of just toggling a feature, you define variants (e.g., Variant A: {"buttonColor": "blue", "size": "large"}, Variant B: {"buttonColor": "red", "size": "small"}). You then allocate traffic percentages to each variant.
2. Can enable telemetry.
3. Key must start with `.appconfig.featureflag/` (note the **leading dot**). For example, the flag `Beta` is stored as `.appconfig.featureflag/Beta`.
4. For rollout, the complexity is that you need to provide user's context into FeatureManager.
5. Built-in **feature filters** (conditional flags):
    - `Microsoft.Percentage`: on for X% of evaluations (random each call, so not sticky per user)
    - `Microsoft.TimeWindow`: on between a Start and End time (e.g. a launch at midnight)
    - `Microsoft.Targeting`: on for specific users or groups plus a default rollout percentage, and **sticky per user**. You must pass a `TargetingContext` (user ID and groups).
    - Custom filters: write your own class that implements the filter interface.
6. A flag is ON only when it is **enabled AND** its filters evaluate true (the default requirement is *Any* filter; you can set it to *All*).
7. Code:
```python
from azure.appconfiguration.provider import load
from azure.identity import DefaultAzureCredential
from featuremanagement import FeatureManager

config = load(
    endpoint=endpoint,
    credential=DefaultAzureCredential(),
    feature_flags_enabled=True
    #feature_flag_refresh_enabled=True,
    #refresh_on=[WatchKey("Sentinel")],
    #refresh_interval=30
)

feature_manager = FeatureManager(config)

# In your application loop or request handler
# config.refresh()

if feature_manager.is_enabled("UseNewEmbeddingsModel"):
    # Route to the new embeddings model
    process_with_new_model(document)
else:
    # Use the current embeddings model
    process_with_current_model(document)
```

![App Configuration Features](../img/app_configuration-features.png)

## Key Vault
1. Requires the secret URI. App Configuration stores only the **reference (URI)**, never the secret value.
2. **App Configuration itself never reads Key Vault.** The *client application* resolves the reference, so the **app's identity** needs:
    - **App Configuration Data Reader** on the App Configuration store
    - **Key Vault Secrets User** on the Key Vault
    - (Key Vault Reader is NOT enough: it shows metadata only, not secret values.)
3. If you call `load()` without `keyvault_credential` (or a secret resolver), loading a Key Vault reference **fails**.
4. Best to implement `secret_refresh_interval`. Watching the sentinel key does NOT re-read a secret whose reference didn't change (e.g. a new secret version behind a versionless URI). `secret_refresh_interval` re-resolves secrets on a timer.
```bash
az appconfig kv set-keyvault \
    --name myAppConfigStore \
    --key "OpenAI:ApiKey" \
    --secret-identifier "https://my-keyvault.vault.azure.net/secrets/openai-api-key" \
    --label "Production"
```
```python
# Code fragment - focus on configuring independent secret refresh
config = load(
    endpoint=endpoint,
    credential=credential,
    keyvault_credential=credential,
    refresh_on=[WatchKey("Sentinel")],
    refresh_interval=60,
    secret_refresh_interval=7200  # Re-resolve Key Vault secrets every 2 hours
)
```

## Differences with KeyVault
1. Auditing is weaker. App Config has resource logs, but Key Vault is built for auditing secret access (who read which secret, when).
2. RBAC is not per value. Anyone with Data Reader can read every key-value, so **never store secrets as plain key-values**; use Key Vault references.
3. Key Vault Premium can protect keys in an HSM. App Config is encrypted at rest (optionally with a customer-managed key in Standard/Premium).
4. Only latest version, use label or revert only. AKV has versioning that can point to specific version e.g. :v2.
5. Good features
    - Feature toggle
    - Labels - can use for multi-environment management.
    - A higher request quota than Key Vault's throttling limits, plus client-side caching in the provider, which is why the pattern is "app → App Config (cache) → Key Vault reference".
    - Has built-in cache in library. AKV does not.
6. Both publish Event Grid events. Use the sentinel key to refresh.

!!! note "Which store to use?"
    | Requirement | Use |
    | --- | --- |
    | Passwords, API keys, connection strings, certificates | Key Vault |
    | Feature flags, multi-environment settings (labels), point-in-time config (snapshots) | App Configuration |
    | App needs both, from one endpoint | App Configuration + **Key Vault references** |
7. Delete can only rely on snapshot to recover unlike AKV, which can enable soft-delete during creation per item. Resource have soft/delete, meaning if whole config app-config deleted it can be recovered. Enabled automatically.

| Protection Scope | Azure Key Vault | Azure App Configuration |
| --- | --- | --- |
| Whole Resource Deletion | Soft delete (7–90 days) + optional Purge Protection	Soft delete + optional | Purge Protection (Standard & Premium tiers only) |
| Individual Item Deletion | Soft-deleted object state (must be recovered or purged before reusing the name) | Revision history (7 or 30 days) & immutable snapshots |
