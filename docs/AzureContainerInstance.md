# Azure Container Instance

!!! warning "AI-200 scope"
    ACI is **not** named in the AI-200 outline. Know it mainly as a **distractor**: it has no autoscaling, no revisions, and no KEDA. If a question needs any of those, the answer is Container Apps or AKS.

This is a container instance! It is a simple way to run a container in Azure.

## Essentials
1. **Container group**: one or more containers on the same host, sharing network (localhost), IP and volumes, like a Kubernetes pod. Multi-container groups are **Linux only** and deployed with **YAML or ARM/Bicep** (the CLI creates single containers).
2. **Restart policy**: `Always` (default, long-running), `OnFailure`, `Never` (run-once batch tasks).
3. **Environment variables**: `--environment-variables` (visible in properties) vs **`--secure-environment-variables`** (hidden in the API and portal).
4. Public access: `--ip-address Public --dns-name-label myapp` gives `myapp.<region>.azurecontainer.io`.
5. Volumes: **Azure Files** (persistent, needs the storage account key), `emptyDir`, **secret** volumes (files), gitRepo (deprecated).
6. Debug: `az container logs`, `az container attach` (stream output), `az container exec --exec-command /bin/sh`, `az container show` (events).
7. Billed **per second** while running. Spot containers are cheaper and can be evicted.

1. ACI does not support KEDA or native autoscaling. How it works: An ACI is a static, single container instance. If you want 5 instances, you must script a deployment for 5 instances. If you want ACI to "autoscale," you must build an external orchestrator (like an Azure Logic App or Azure Function) that watches a queue and programmatically fires off API calls to Azure to spin up new ACI instances.
2. It's purpose is not to Host Webapp but more of short lived services. See [Containers](https://yoonghan.github.io/AZ-104-Azure-Administrator-Associate/Containers/) section.

## Restrictions on Subnet
1. If deployment is required for VNet integration, can use default means shared in Azure.
2. You cannot deploy an Azure Container Instance (ACI) to just any subnet. There are strict networking restrictions for ACIs deployed into a Virtual Network. Here is why those restrictions exist and how they apply to each subnet:
    - Given:
        - A subnet - has a Microsoft.Storage service endpoint.
        - B subnet - container1 is deployed to SubnetB.
        - C subnet - No resources are connected to SubnetC.
    - SubnetB (Valid): To deploy an ACI into a VNet, the subnet must be exclusively delegated to the Microsoft.ContainerInstance/containerGroups service. Because SubnetB already contains container1, it is already properly delegated for ACIs, meaning you can safely deploy container5 there.  
    - SubnetC (Valid): This subnet is completely empty. You can deploy container5 here because an empty subnet can be freshly delegated to the Container Instance service during the deployment process.
    - SubnetA (Invalid): This subnet has a Microsoft.Storage service endpoint configured. Azure Container Instances do not support subnets that have service endpoints enabled. Therefore, the deployment to SubnetA would be blocked.
