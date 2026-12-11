# Azure Container Registry (ACR)

!!! tip "Exam objectives"
    *Build, store, version, and manage container images by using ACR* · *Build and run images by using **ACR Tasks***

## SKU Tiers
1. Premium tier allows:
    - geo-replication
    - private network access (private endpoints, firewall rules)
    - Customer Managed Keys
    - retention policy for untagged manifests, tokens & scope maps at scale, connected registry
2. Basic and Standard are the same aside from storage factor (and throughput / webhook counts). see [link](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-skus)
3. Registry name: 5–50 alphanumeric characters, globally unique, login server `<name>.azurecr.io`. Log in locally with `az acr login --name <name>`.
4. **Geo-replication** (Premium): one registry name, replicas in several regions, so pulls come from the closest region and a regional outage doesn't stop deployments. Pushes replicate automatically.

## RBAC + ABAC

| Feature | Standard Azure RBAC (Registry Permissions) | Azure ABAC (Repository Permissions) |
| --- | --- | --- |
| Core Question Answered | "What actions can this identity perform?" (e.g., read, write, delete) | "What specific repository can they perform these actions on?" |
| Scope | Entire registry or broad resource group/subscription | Individual repositories or naming prefixes (via Microsoft Entra conditions) |
| Role Definitions | Legacy roles like *AcrPull*, AcrPush, AcrDelete (registry-wide) | Fine-grained repository roles: Container | Registry Repository Reader, Writer, Contributor, Catalog Lister |
Authorization Mode | RBAC Registry Permissions (Default) | RBAC Registry + ABAC Repository Permissions (Enabled on registry)
| Use Case | Single-team registries or broad access (e.g., an AKS cluster pulling any image) | Multi-tenant or multi-team shared registries where Team A shouldn't touch Team B's images |


How They Work Together in ACR

1. RBAC is the Foundation: You still assign an Azure role (like Container Registry Repository Reader) to a user, service principal, or managed identity.
2. ABAC is the Filter: You attach a Microsoft Entra role assignment condition to that role. For example, you can write a condition stating: Grant Reader access only if the repository name starts with team-alpha/ (StringStartsWith condition).

## Authentication options
1. System-assigned managed identity for ACR
2. User-assigned managed identity for ACR
3. Admin enabled, using username/password. Please enable `az acr update --name myregistry --admin-enabled true`
4. Service principal `az ad sp create-for-rbac --name $SERVICE_PRINCIPAL_NAME --scopes $ACR_REGISTRY_ID --role acrpull`, by creating service principal that ties to the ACR id.
5. **Admin user**: one username/password with **full push/pull on the whole registry**. Disabled by default. Only for quick tests (some older scenarios require it); the exam answer is almost never "enable admin user".
6. **Tokens + scope maps**: non-Entra credentials limited to **specific repositories and actions** (e.g. pull only `team-a/*`). Use them for IoT devices or external CI systems that can't use Entra ID.
7. **Anonymous pull** (Standard/Premium): public read access to the whole registry.
8. Built-in roles: **AcrPull** (pull), **AcrPush** (push + pull), **AcrDelete**, **AcrImageSigner**. Owner/Contributor can also push/pull. *Reader* can't pull.

## Namespace
1. Support namespace. E.g. `production/myapp`, `staging/myapp`, `test/myapp`.

## Tagging
1. repository:tag. E.g. `myapp:v1`, `myapp:v1.0.2`, `myapp:stable`.
2. repository@digest. E.g. `myapp@sha256:<digest>`.
3. `latest` is **not** special. It's just the **default tag** used when you don't specify one. It doesn't automatically point to the newest image, so avoid it in production deployments.
4. Tags are **mutable** (can be moved to a new image). Digests are **immutable**.

## Layers
1. Docker image is composed of layers. This architecture is special as if a Node knows a layer is already cached, it does not have to download the layer again. E.g. the base image of `ubuntu:latest` is the same for all architectures.

## Commands
1. `az acr build --registry myregistry --image inference-api:v1.0.0 .`. The trailing `.` is the **build context** (the folder with the Dockerfile, which is uploaded). This is a **quick task**: it builds in Azure, so you don't need Docker installed locally, and pushes to the registry.
    - `--file` for a non-default Dockerfile, `--platform linux/arm64` for another architecture, `--no-push` to only build.
    - `az acr run --registry myregistry --cmd '$Registry/myimage:v1 python test.py' /dev/null` runs a container command in ACR.
2. **Three kinds of ACR Tasks**:
    - **Quick task**: `az acr build` / `az acr run`, on demand.
    - **Automatically triggered task** (`az acr task create`): on **source code commit** (GitHub/Azure Repos, needs a PAT), **base image update**, or a **schedule** (timer, cron).
    - **Multi-step task**: a YAML file (`acr-task.yaml`) with `build`, `push`, `cmd` steps, run via `az acr run -f acr-task.yaml .` or a task.
3. Supports:
    - Build context from GitHub
    - Multi-step build
    - Schedule with `--schedule "0 0 * * *"`
    - Webhook
    - Base image trigger - When you update a base image like python:3.11 or a custom PyTorch image in your registry, ACR detects the change and rebuilds all images that specify that base image in their Dockerfile FROM statement. This automation ensures your application images receive security patches and updates from base images without manual intervention.
4. Layer caching: ACR Tasks cache layers between builds. Order Dockerfile instructions to maximize cache hits by placing frequently changing instructions late in the file.
5. Useful task commands: `az acr task run --name <task>` (run now), `az acr task list-runs`, `az acr task logs --run-id <id>`, `az acr task credential add` (extra registries).
6. Run variables in YAML: `{{.Run.ID}}` (unique run ID, great as a unique tag), `{{.Run.Registry}}` (login server), `$Registry` alias.
7. **Import** images from Docker Hub, MCR, or another ACR **without Docker**: `az acr import --name myregistry --source docker.io/library/python:3.12 --image base/python:3.12`. Used to copy base images in and avoid Docker Hub rate limits.
8. Multi-steps is to automate multi-stage builds in Dockerfile:

```bash
az acr task create \
    --registry myregistry \
    --name build-test-push \
    --context https://github.com/myorg/inference-api.git \
    --file acr-task.yaml \
    --git-access-token $PAT

## acr-task.yaml with multi-step
# version: v1.1.0
# steps:
#   - build: -t {{.Run.Registry}}/inference-api:{{.Run.ID}} .
#   - push:
#     - {{.Run.Registry}}/inference-api:{{.Run.ID}}
#   - cmd: {{.Run.Registry}}/inference-api:{{.Run.ID}} python -m pytest tests/
# Or multistep
#   - cmd: docker run -d --name test {{.Run.Registry}}/hello-world:{{.Run.ID}}
#   - cmd: docker stop test
```

## Versioning
1. Semantic Versioning is a way to version software. `MAJOR.MINOR.PATCH`. 
2. Unique tags for use once. `1.2.0-build456`.
3. Stable tags. `latest`, `stable`. Careful.
4. Lock deployed images by using digests. Digest are SHA-256 and immutable.
5. Lock enabled to prevent **overrides** and accidental **deletions**.
```bash
az acr repository update \
    --name myregistry \
    --image inference-api:v1.2.0 \
    --write-enabled false

# (there is no "az acr tag" command: tag locally with docker, or use az acr import to re-tag inside ACR)
docker tag myimage myregistry.azurecr.io/hello:v1
docker push myregistry.azurecr.io/hello:v1
```
6. Managing images:
    - `az acr repository list --name myregistry`, `az acr repository show-tags --name myregistry --repository inference-api`
    - `az acr repository show-manifests` / `az acr manifest list-metadata` (digests, untagged images)
    - `az acr repository delete --name myregistry --image inference-api:v1` deletes the manifest (and all tags that point to it). `az acr repository untag` removes just one tag.

### Versioning stable
1. Stable only a name, nothing more. But meaning means it's tested compared to **latest**.
2. To ensure, use 3rd-party like `cosign sign --key cosign.key <your-registry-name>.azurecr.io/my-ai-app:stable`.
3. So before use, run `cosign verify --key cosign.pub <your-registry-name>.azurecr.io/my-ai-app:stable`.

## Purging
1. For retention (after purge), only **premium** is available.
2. ACR purge
```bash
az acr run --registry myregistry \
    --cmd "acr purge --filter 'inference-api:.*' --untagged --ago 30d" \
  /dev/null

#   or

az acr task create \
    --registry myregistry \
    --name cleanup-untagged \
    --cmd "acr purge --filter '.*:.*' --untagged --ago 7d" \
    --schedule "0 0 * * 0" \
    --context /dev/null
```

## Security
1. Enable Microsoft Defender for Containers at the subscription level to automatically trigger vulnerability scans upon image push.
2. You can crate token with `az acr scope-map create --repository 'partner/*' content/write content/read .. && az acr token create.. && az acr token credential generate .. -expiration-in-days 90`. If Entra not avail.
2. Use private endpoint for ACR to prevent public access. Requires premium tier. Pull from private use `properties.vnetImagePullEnabled`, `az resource update --resource-group <group-name> --name <app-name> --resource-type "Microsoft.Web/sites" --set properties.vnetImagePullEnabled [true|false]`. See [link](https://learn.microsoft.com/en-us/azure/app-service/configure-custom-container?tabs=debian&pivots=container-linux)
3. There is an auto base-image triggers, to auto patch base image. But it has to have an ACR task created with az acr task create that has a base image update trigger. Condition:
    - A task created with az acr task create that has a build step: a Dockerfile, or a build step in a multi-step YAML. A --cmd-only task with --context /dev/null (like your purge task) has no base image to track.
    - The base image trigger is on. It's on by default (--base-image-trigger-enabled true). --base-image-trigger-type sets which base images count: Runtime (default): only the base image in the FROM of the final stage, All: base images in every stage of a multi-stage build.
    - The task has run at least once. ACR finds the base image dependencies during a build, so a task that has never run tracks nothing.
    - The base image is in a supported place: The same ACR, or another ACR. Another ACR needs credentials, for example az acr task credential add with a managed identity. A push there triggers the rebuild almost straight away. A public repo on Docker Hub or MCR. ACR checks these periodically (roughly every 10–60 minutes), so the rebuild comes some time after the update. 
    - Private repos on other registries are not supported.
    - FROM uses a tag, not a digest. ACR rebuilds when the digest behind the tag changes. FROM python:3.11 can trigger a rebuild. FROM python@sha256:... never will, because a digest can't change.
4. Task runs with system-assigned managed identity by default.


```
# You need to run both to have it auto layer update.
az acr task create \
    --registry myregistry \
    --name app-build \
    --context https://github.com/myorg/inference-api.git \
    --file Dockerfile \
    --image inference-api:{{.Run.ID}} \
    --git-access-token $PAT
    # base image trigger is on by default
    # add --commit-trigger-enabled false if you only want base image rebuilds

az acr task run --registry myregistry --name app-build   # run once so ACR records the base image
```
