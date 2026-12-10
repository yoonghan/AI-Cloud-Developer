# Practice Questions: Configuration (App Configuration, Key Vault)

Part of the **Secure, monitor, and troubleshoot** domain (20–25%). Key Vault RBAC and rotation, and App Configuration labels, refresh and feature flags, are high-probability topics.

---

## Azure App Configuration

### Q1. One key, many environments
The same setting `Rag:ModelDeployment` needs different values in Dev, Test and Prod, from **one** App Configuration store. What do you use?

- A. Three stores
- B. **Labels** (`Dev`, `Test`, `Prod`) on the same key
- C. Tags
- D. Snapshots

??? success "Answer"
    **B.** The key + label pair is unique. The app selects the label for its environment. Tags are only metadata for filtering and don't create separate values.

### Q2. Which value wins?
```python
selects = [
    SettingSelector(key_filter="Rag:*", label_filter="Prod"),
    SettingSelector(key_filter="Rag:*", label_filter="\0"),
]
```
`Rag:TopK` = `5` (no label) and `8` (label `Prod`). What does the app read?

- A. 8  B. **5**  C. Error  D. Both, as a list

??? success "Answer"
    **B.** **The last selector wins.** The null-label selector is last, so the defaults override Prod. Put the generic selector first and the environment selector last.

### Q3. Refresh all settings consistently
Operators change 6 related settings. The app must reload them **together**, and only once per change, while keeping request counts low. What should you implement?

- A. Watch all 6 keys with `refresh_on`
- B. A **sentinel key** in `refresh_on`, updated **after** the other changes
- C. Restart the app on each change
- D. Set `refresh_interval=1`

??? success "Answer"
    **B.** The app watches one key and reloads everything when it changes. A short interval (D) burns quota and can trigger **429** throttling.

### Q4. Key Vault reference fails to load
App Configuration contains a Key Vault reference. The app's managed identity has **App Configuration Data Reader**, but loading fails when it tries to resolve the secret. What's missing?

- A. Give the **App Configuration store's** identity access to Key Vault
- B. Give the **app's identity** **Key Vault Secrets User** on the vault (and pass a Key Vault credential to the provider)
- C. Give the app Key Vault Reader
- D. Move the secret into App Configuration as plain text

??? success "Answer"
    **B.** The **client app** resolves Key Vault references; App Configuration never reads the vault. Key Vault Reader shows metadata only, not values.

### Q5. Gradual, sticky rollout
A new embedding model must be enabled for the `BetaTesters` group plus **20% of other users**, and each user must get a **consistent** experience. Which feature filter?

- A. `Microsoft.Percentage`
- B. **`Microsoft.Targeting`**
- C. `Microsoft.TimeWindow`
- D. A label named `Beta`

??? success "Answer"
    **B.** Targeting supports users, groups and a default rollout percentage, and it's **sticky per user** (you supply a targeting context). Percentage is random on each evaluation.

### Q6. Feature flag key
You query the store directly with the REST API to read the feature flag `UseHybridSearch`. Which key do you request?

- A. `UseHybridSearch`
- B. `featureflag/UseHybridSearch`
- C. **`.appconfig.featureflag/UseHybridSearch`**
- D. `appconfig:featureflag:UseHybridSearch`

??? success "Answer"
    **C.** Feature flags are key-values with the `.appconfig.featureflag/` prefix (leading dot) and the content type `application/vnd.microsoft.appconfig.ff+json`.

### Q7. Deploy exactly the tested configuration
Release 1.4 was tested with a specific set of configuration values. Production must use **exactly** those values even if someone edits the keys later. What should you use?

- A. Revision history
- B. A **snapshot**, referenced by name in the provider's selector
- C. Locking every key
- D. Export to a JSON file in the repo

??? success "Answer"
    **B.** Snapshots are immutable sets of key-values. Revision history lets you restore, but it doesn't pin what an app loads.

### Q8. Tier choice
You need a **99.99% SLA** and a replica in a second region with the replica included in the price. Which tier?

- A. Free  B. Developer  C. Standard  D. **Premium**

??? success "Answer"
    **D.** Premium includes one replica and the 99.99% SLA. Free and Developer have no geo-replication.

### Q9. 429 Too Many Requests
Under load, the app receives HTTP 429 from App Configuration. Which actions help? (choose TWO)

- A. Increase `refresh_interval` and watch a sentinel key instead of many keys
- B. Move to a tier with a higher request quota
- C. Create a new client on every request
- D. Lower the refresh interval to 1 second

??? success "Answer"
    **A, B.** C and D make it worse.

---

## Azure Key Vault

### Q10. Contributor can't read
A developer has **Contributor** on the vault (RBAC permission model) but gets *Forbidden* when reading a secret value. What's the least-privileged role to add?

- A. Owner
- B. Key Vault Administrator
- C. **Key Vault Secrets User**
- D. Key Vault Reader

??? success "Answer"
    **C.** Contributor is **control plane**. Reading secret values needs a **data-plane** role. Reader shows metadata only, and Administrator is far more than needed.

### Q11. CI/CD pipeline role
A pipeline must **create, update and delete secrets** but never touch keys or certificates. Least privilege?

- A. Key Vault Administrator
- B. **Key Vault Secrets Officer**
- C. Key Vault Secrets User
- D. Key Vault Contributor

??? success "Answer"
    **B.** Secrets Officer manages secrets only. Secrets User is read-only.

### Q12. Name already in use
A deployment script deletes and recreates the secret `db-password`. Recreating it fails with a conflict. Why, and what can you do? (choose TWO)

- A. Soft delete keeps the deleted secret: **recover** it, or
- B. **Purge** the deleted secret (if purge protection isn't enabled), then recreate it
- C. Disable soft delete on the vault
- D. Wait 24 hours

??? success "Answer"
    **A, B.** Soft delete can't be disabled. With purge protection enabled you can't purge either: recover it, or use a new name.

### Q13. Rotate a database password automatically
A PostgreSQL password stored in Key Vault must be rotated automatically before it expires. What's the recommended design?

- A. A Key Vault rotation policy on the secret
- B. Set `expires_on`, subscribe to the **`SecretNearExpiry`** Event Grid event, and have an **Azure Function** reset the password in PostgreSQL and write a new secret version
- C. A Logic App that runs daily and deletes the secret
- D. Store the password in App Configuration instead

??? success "Answer"
    **B.** Built-in rotation policies exist for **keys** (and auto-renewal for certificates). For **secrets**, Key Vault can't change the password at the source, so you use Event Grid + a Function. For services with two keys, use the **dual-credential** pattern.

### Q14. Customer-managed key prerequisites (choose THREE)
You'll encrypt a storage account with a customer-managed key from Key Vault. What's required?

- A. **Soft delete and purge protection** enabled on the vault
- B. An **RSA** key of 2048, 3072 or 4096 bits
- C. The storage account's identity has **Key Vault Crypto Service Encryption User**
- D. An EC P-521 key
- E. An RSA 1024-bit key

??? success "Answer"
    **A, B, C.** EC keys are generally not supported for CMK wrapping, and 1024-bit keys are never allowed.

### Q15. Throttling
Every API request reads 3 secrets from Key Vault. At peak, Key Vault returns **429**. Best fix?

- A. Request a higher limit from support
- B. **Cache** the secrets in the app (or use App Configuration Key Vault references with a refresh interval)
- C. Create one vault per instance
- D. Use the Premium tier

??? success "Answer"
    **B.** Key Vault limits are per vault, per region, per 10 seconds. Premium doesn't raise the limits for secrets.

### Q16. Private endpoint DNS
Key Vault has public access **disabled** and a private endpoint. A container app in the peered VNet still resolves `kv1.vault.azure.net` to a public IP and fails. What's missing?

- A. A service endpoint for Microsoft.Storage
- B. A **private DNS zone `privatelink.vaultcore.azure.net`** linked to the app's VNet
- C. Key Vault Administrator for the app
- D. HTTPS Only

??? success "Answer"
    **B.** Private endpoints need private DNS resolution. RBAC (a data-plane role) is still required too, but that's not the network cause.

### Q17. Inventory tool
A compliance tool must **list secret names and expiry dates** but must **never** read values. Which role?

- A. **Key Vault Reader**
- B. Key Vault Secrets User
- C. Reader
- D. Key Vault Secrets Officer

??? success "Answer"
    **A.** Key Vault Reader is data-plane read access to **metadata** only.

### Q18. Certificate private key
An app needs the PFX (including the private key) of a certificate stored in Key Vault. How does it get it?

- A. `CertificateClient.get_certificate()` returns the private key
- B. Read the **secret** with the same name as the certificate (role: Key Vault Secrets User)
- C. Export the key with `KeyClient`
- D. It's impossible

??? success "Answer"
    **B.** A certificate creates a cert, a key and a **secret** object. The secret holds the full PFX/PEM. `get_certificate` returns only the public part.

### Q19. Pin vs follow the latest
Should the App Service reference `@Microsoft.KeyVault(SecretUri=https://kv1.vault.azure.net/secrets/api-key/3f2a...)` pick up a rotated secret?

- A. Yes, within 24 hours
- B. **No**: the URI includes a **version**, so it stays pinned to that version
- C. Yes, immediately
- D. Only after a swap

??? success "Answer"
    **B.** Use a **versionless** URI to follow rotation automatically.
