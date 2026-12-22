# Plane AI

**Plane AI isn't available in this version of the module**, which refuses `enable_components.pi` at plan with a Plane
release tag. This page describes its settings.

Off by default. `enable_components = { pi = true }` turns it on, and the module then sets up everything it needs: a
chat model and semantic search, on the same Blob container (through Plane's Workload Identity: no new role on the
storage account) and the `plane_pi` database the module already creates. Plane AI reads its models from its
environment, which the module sets; there is nothing to configure in the admin UI. It needs:

- **`opensearch.enabled`** (the default): at its first start, Plane AI creates the embedding model in the in-cluster
  OpenSearch (an ML connector to the provider), its pipelines and its indexes. With pi on, the module gives OpenSearch
  a 1.5 GB heap in a 3 GiB memory limit.
- **`plane_version`**: Azure Blob support in Plane AI (see
  [Version requirements](../README.md#version-requirements)). This version of the module accepts no release tag for it.
- **A chat key and a Cohere key.** Both are required: the module refuses Plane AI without them. Embeddings run on
  Cohere (`pi.api_keys.embedding_model`, default `cohere/embed-v4.0`; or another model below). Chat runs on the
  provider in `pi.api_keys.chat_provider` (below).

**Chat provider.** Any vendor key, or a custom model with its base URL, model and key, turns Plane AI's features on.

| `pi.api_keys.chat_provider` | Chat key in | What Plane AI gets |
|---|---|---|
| `openai` (default) | `OPENAI_API_KEY` | OpenAI's models in the model picker; web search |
| `anthropic` | `CLAUDE_API_KEY` | Anthropic's models; web search |
| `xai` | `XAI_API_KEY` | xAI's models; web search |
| `baseten` | `BASETEN_API_KEY` | The open models Plane AI offers on Baseten; no web search |
| `meta` | `META_API_KEY` | Meta's models (Meta Model API); web search |
| `custom` | `CUSTOM_LLM_API_KEY` | Your own model on any OpenAI-compatible API (pi's custom LLM): exactly that one model, no web search |

With a vendor key, Plane AI calls the vendor's own API, shows its built-in models in the picker, picks the default,
and uses cheaper models of the same vendor for background work. Don't set the `custom` inputs with a vendor: the module
refuses them.

`custom` takes `chat_base_url` and `chat_model` (both required: the API's base URL and the model ID it expects),
`chat_model_name` (shown in Plane AI; default `chat_model`) and `chat_max_tokens` (the model's context window; default
128000, at least 1000). **`custom` requires an OpenAI-compatible API**: the OpenAI Chat Completions API at
`chat_base_url` (for example `https://host/v1`, serving `/chat/completions`), with a bearer key. Azure OpenAI works
through its OpenAI-compatible `/openai/v1` endpoint (`chat_model` is the deployment name), as do vLLM, Ollama, LiteLLM
and OpenRouter. Other APIs, such as Anthropic's native API, don't work with `custom`: use a vendor value, or a gateway
such as LiteLLM in front. With one of OpenAI's newer model IDs (for example a `gpt-6.x` deployment on Azure OpenAI),
Plane AI calls the Responses API instead, so the endpoint must also serve `/responses`; to use OpenAI itself, prefer
`chat_provider = "openai"`.

The model behind `custom` must support tool calling and structured output (JSON schema) on the OpenAI Chat Completions
API. Plane AI is only as good as the model: a small model may miss answers about your workspace. `chat_max_tokens` is
the model's context window as Plane AI sees it; it isn't sent to the endpoint as a limit on answers. Plane AI uses one
chat provider at a time: a vendor key and a custom model aren't combined, so no Plane AI call goes to a provider you
didn't choose.

**Keys.** Before the apply, store the keys in **one Key Vault of yours** in this subscription (RBAC permission model;
the module's own vault doesn't exist yet), and pass each secret's versionless resource ID. A plain-text secret holds
just the key; a JSON secret can hold both, with `chat_key_json_field` and `embedding_key_json_field` naming each field:

```bash
az keyvault secret set --vault-name my-vault --name plane-openai-key --value "$OPENAI_API_KEY"
az keyvault secret set --vault-name my-vault --name plane-cohere-key --value "$COHERE_API_KEY"
```

```hcl
enable_components = { pi = true }
pi = {
  api_keys = {
    chat_key_secret_id      = "/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.KeyVault/vaults/my-vault/secrets/plane-openai-key"
    embedding_key_secret_id = "/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.KeyVault/vaults/my-vault/secrets/plane-cohere-key"
  }
}
```

Or a custom model on Azure OpenAI, with both keys in one JSON secret:

```bash
az keyvault secret set --vault-name my-vault --name plane-ai-keys \
  --value '{"chat_key":"<Azure OpenAI key>","cohere_key":"<Cohere key>"}'
```

```hcl
enable_components = { pi = true }
pi = {
  api_keys = {
    chat_provider            = "custom"
    chat_base_url            = "https://<resource>.openai.azure.com/openai/v1"
    chat_model               = "<deployment name>"
    chat_model_name          = "GPT (Azure OpenAI)"
    chat_key_secret_id       = "/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.KeyVault/vaults/my-vault/secrets/plane-ai-keys"
    chat_key_json_field      = "chat_key"
    embedding_key_secret_id  = "/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.KeyVault/vaults/my-vault/secrets/plane-ai-keys"
    embedding_key_json_field = "cohere_key"
  }
}
```

The module adds a SecretStore for that vault, grants External Secrets' identity *Key Vault Secrets User* on those
secrets only, and copies each key into the env var Plane AI reads (the chat key's, in the table above, and
`COHERE_API_KEY`) in the `plane-ai-providers` Secret, which the chart mounts on Plane AI; the keys never pass through
Terraform or Helm values. Both keys must be in one vault, which can also hold your certificates. If that vault has a
firewall, allow `nat_public_ip`. Terraform needs permission to create role assignments on the vault.

**Embedding model:** one of Plane AI's Cohere models, and its vector dimension:

| `pi.api_keys.embedding_model` | Dimension |
|---|---|
| `cohere/embed-v4.0` (default) | 1536 |
| `cohere/embed-english-v3.0` | 1024 |
| `cohere/embed-english-v2.0` | 4096 |

**Choose the embedding model before the first install**, even if you turn Plane AI on later. Plane's own search
indexes (work items, pages) are created at the first install with the model's dimension, whether Plane AI is on or not
(the module sets `OPENSEARCH_EMBEDDING_DIMENSION` from it). The model is registered in OpenSearch at Plane AI's first
start, and its dimension fixes Plane AI's indexes too. Changing the embedding model afterwards needs Plane's search
indexes and Plane AI's indexes recreated. The chat model changes with an apply.

**Files:** the storage account stays private, so browsers and the mobile app reach files through Plane AI's routes
(`/pi/api/v1/blob/`) on your domain, authorised by a short-lived signature (`PI_INTERNAL_SECRET`, generated by the
module). Every Plane AI file passes through the pi pods, as uploads pass through the api. In path B, your routes must
send `/pi/` to Plane AI and allow request bodies as large as the upload limit.

**Egress:** the pi pods call the chat provider's API, and the OpenSearch pod calls the embedding provider's API, over
the internet through the module's NAT gateway. If you restrict egress, allow HTTPS to the providers you use
(`api.cohere.ai`, and your chat provider's: for example `api.openai.com`, `api.anthropic.com`, `api.x.ai`,
`inference.baseten.co`, `api.meta.ai`, or your custom endpoint).

**Rotating or moving keys:** add a new version of the secret (picked up within an hour), or point
`chat_key_secret_id`, `embedding_key_secret_id` or a JSON field at another secret and apply. Reloader then restarts the
pi workloads. That's all a chat key needs, and all a Cohere key needs when only its place changes, not its value.

**A new Cohere key value** needs one more step. At its first start, Plane AI copies the Cohere key itself into the
OpenSearch connector it creates, and it never updates an existing connector: the connector keeps the old key, and
embedding (new data, search by meaning) fails once that key is revoked. Once the pi pods run with the new key (sync it
now with `kubectl -n plane annotate externalsecret plane-ai-providers force-sync=$(date +%s) --overwrite`; Reloader
restarts them), re-point the connector, then restart Plane AI:

```bash
kubectl -n plane exec deploy/plane-pi-api-wl -- python -m pier.cli opensearch model --force --yes
kubectl -n plane rollout restart deploy/plane-pi-api-wl deploy/plane-pi-worker-wl deploy/plane-pi-beat-wl
```

This creates a new connector and model with the current key; the replaced ones stay in OpenSearch, undeployed. It's
the same model, so the stored vectors stay valid: the command's advice to re-embed doesn't apply. Revoke the old key
after this.
