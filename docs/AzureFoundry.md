# Azure Foundry
1. Best to read up on [Develop Generative AI Apps](https://learn.microsoft.com/en-us/training/paths/develop-generative-ai-apps/)
2. Might not be relevant for the exam on AI-200, but good to know for AI-103.

!!! warning "AI-200 scope"
    Foundry is **not** in the AI-200 skills outline. It's the AI-103 exam's topic. For AI-200 you only need what's below: enough to *call* a model (embeddings or chat) from your app and authenticate securely. Don't spend more than an hour here before the exam.

## The minimum you need for AI-200
1. Naming: Azure AI Studio → Azure AI Foundry → **Microsoft Foundry**. Azure OpenAI models are deployed as **deployments**; your code calls the **deployment name**, not the model name.
2. Auth: prefer **Microsoft Entra ID** (`DefaultAzureCredential`, scope `https://cognitiveservices.azure.com/.default`) over API keys. The app identity needs the **Cognitive Services OpenAI User** role (or **Azure AI User** on a Foundry project).
3. Limits: deployments have a **TPM/RPM quota** (tokens and requests per minute). Exceeding it returns **HTTP 429** with a `retry-after` header, so retry with exponential back-off and cache results (Redis semantic cache).
4. Embedding models and dimensions: `text-embedding-ada-002` = 1536, `text-embedding-3-small` = 1536, `text-embedding-3-large` = 3072 (both v3 models accept a smaller `dimensions` value).
5. Deployment types: **Standard** (regional), **Global Standard** (higher quota, routed globally), **Data Zone** (stays within EU/US), **Provisioned (PTU)** (reserved throughput, predictable latency), **Batch** (async, 50% cheaper, 24h turnaround).
```python
from azure.identity import DefaultAzureCredential, get_bearer_token_provider
from openai import AzureOpenAI

token_provider = get_bearer_token_provider(DefaultAzureCredential(), "https://cognitiveservices.azure.com/.default")
client = AzureOpenAI(azure_endpoint="https://myaoai.openai.azure.com/", azure_ad_token_provider=token_provider, api_version="2024-10-21")
vec = client.embeddings.create(model="my-embedding-deployment", input="hello").data[0].embedding
```

## Key Concepts

- Open AI - Is the core fundamental service that provides the AI models
- Azure AI Studio - Is a IDE for AI development. 
- There are 2 splits
    - Project endpoint 
    - Azure OpenAI endpoint


### Project endpoint
1. Project endpoint can be accessed by multiple Azure OpenAI resources in the same project. It's a way to share models between resources. But it is not available for all models.
2. Uses the SDK "@azure/ai-projects"

### Azure OpenAI endpoint
1. Azure OpenAI endpoint is specific to the Azure OpenAI resource. It's a way to isolate models between resources. 
2. Uses the SDK "openai" libraries works too.
    - OpenAI (Direct):
        - Best For: Individual developers, startups, or teams wanting the quickest setup and immediate access to the latest models and experimental APIs. 
        - Setup: Streamlined and fast. You can sign up, grab an API key, and start making calls within minutes. 
        - Model Updates: Updates are pushed directly by OpenAI, meaning you get new versions and features on day one. 
        - Data Privacy: Data submitted via the API is not used to train OpenAI models. However, it may be retained for abuse monitoring unless you qualify for zero-data retention. 
    - Azure OpenAI Service:
        - Best For: Enterprises, highly regulated industries (e.g., healthcare, finance, government), and organizations already heavily invested in the Microsoft ecosystem. 
        - Setup: Requires an active Azure subscription. (The old access-application process no longer applies to most models.)
        - Security & Compliance: Offers strict enterprise features like data residency control, private endpoints, VNETs, and various compliance certifications (HIPAA, SOC 2, FedRAMP). 
        - Data Privacy: Your data remains entirely within your Azure tenant and is strictly isolated. It is never used to train Microsoft or OpenAI foundational models. 
        - Ecosystem Integration: Seamlessly connects with other Azure services and Microsoft tools. 


