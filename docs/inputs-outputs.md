# Inputs and outputs

Generated with terraform-docs from the module's code.

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
| ---- | ------- |
| terraform | >= 1.10 |
| azurerm | >= 5.12 |
| helm | >= 3.0 |
| local | >= 2.6 |
| random | >= 3.6 |
| time | >= 0.9 |

## Providers

| Name | Version |
| ---- | ------- |
| azurerm | >= 5.12 |

## Modules

| Name | Source | Version |
| ---- | ------ | ------- |
| addons | ./modules/addons | n/a |
| cluster | ./modules/cluster | n/a |
| data | ./modules/data | n/a |
| edge | ./modules/edge | n/a |
| network | ./modules/network | n/a |
| plane | ./modules/plane | n/a |

## Resources

| Name | Type |
| ---- | ---- |
| [azurerm_resource_group.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/resource_group) | resource |
| [azurerm_client_config.current](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/client_config) | data source |
| [azurerm_resource_group.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/resource_group) | data source |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| domain | FQDN Plane is served on. It is also the licence domain and part of the instance identity, so it must never change after install. | `string` | n/a | yes |
| location | Azure region, e.g. eastus2. It must offer availability zones, Azure Managed Redis, zone-redundant PostgreSQL HA and Premium ZRS disks. | `string` | n/a | yes |
| name | Prefix for every resource the module creates. Lowercase letters, digits and hyphens, at most 20 characters. | `string` | n/a | yes |
| acme\_email | Path A (ingress.mode = "automated"), variant A.1: the Let's Encrypt account email. cert-manager issues the web<br/>certificate with HTTP-01 through Traefik: Plane must be public on port 80, and the certificate is issued once your<br/>DNS record for domain points at load\_balancer\_ip. Leave null for your own certificate<br/>(ingress.tls\_certificate\_secret\_id, variant A.2) or for path B. | `string` | `null` | no |
| acme\_server | ACME directory URL. Use the Let's Encrypt staging URL for tests to avoid rate limits. | `string` | `"https://acme-v02.api.letsencrypt.org/directory"` | no |
| api\_server\_authorized\_ip\_ranges | CIDRs allowed to reach the public AKS API server. Empty (default) = open to all. Restrict this to your office, VPN or CI ranges; Terraform needs it during the apply. The module adds the cluster's NAT egress IP to a non-empty list, so the nodes and in-cluster add-ons keep reaching the API. | `list(string)` | `[]` | no |
| chart\_name | Chart name in `chart_repository`. | `string` | `"plane-enterprise"` | no |
| chart\_repository | Helm repository of the plane-enterprise chart. Override to use a mirror or private copy of the chart repository. | `string` | `"https://helm.plane.so/"` | no |
| chart\_version | plane-enterprise Helm chart version. Needs plane-enterprise chart 4.1.0 or later: the bundled-RabbitMQ external secret and the Azure Blob storage values. | `string` | `"4.1.0"` | no |
| cluster\_admin\_object\_ids | Entra ID object IDs (GUIDs of users, groups or service principals) granted "Azure Kubernetes Service RBAC Cluster Admin". The identity running Terraform is added automatically. | `list(string)` | `[]` | no |
| deployment\_mode | How Plane runs. Only "aks" is available in this release. | `string` | `"aks"` | no |
| email | Plane's email service (inbound email to work items). On by default with its own internet-facing Azure load balancer<br/>on a static public IP (ports 25 SMTP, 465 SMTPS, 587 submission), the sender's IP preserved. smtp\_domain is the<br/>domain that receives mail (default "intake.<domain>"): create its A record pointing at email\_load\_balancer\_ip and<br/>its MX record pointing at smtp\_domain itself (see dns\_records). Certificate: your own via certificate\_secret\_id (a<br/>Key Vault certificate, like ingress.tls\_certificate\_secret\_id), else the email app's own self-signed certificate<br/>(fine for receiving mail). load\_balancer = false keeps the service running with no load balancer (not reachable<br/>from the internet); enabled = false turns the service and its load balancer off. Needs plane-enterprise chart 3.11.3+. | <pre>object({<br/>    enabled               = optional(bool, true)<br/>    smtp_domain           = optional(string)<br/>    load_balancer         = optional(bool, true)<br/>    certificate_secret_id = optional(string)<br/>  })</pre> | `{}` | no |
| enable\_components | Optional Plane workloads. pi (Plane AI) needs both pi.api\_keys secrets, opensearch.enabled and a plane\_version with Azure Blob support in Plane AI. | <pre>object({<br/>    silo   = optional(bool, true)<br/>    drawio = optional(bool, true)<br/>    pi     = optional(bool, false)<br/>  })</pre> | `{}` | no |
| helm\_timeout | Seconds to wait for the Plane Helm release. A fresh install's migrations take about 20 minutes. | `number` | `3600` | no |
| ingress | How traffic reaches Plane. mode = "automated" (path A): the module installs Traefik behind an Azure load balancer on<br/>a static IP, Plane's routes and the certificates (Let's Encrypt via acme\_email, or your own via<br/>tls\_certificate\_secret\_id). mode = "none" (path B, default): the module installs no ingress controller or routes; you<br/>bring your controller, routes, certificate and DNS after the apply. The module configures no DNS: the records are<br/>yours in both paths (see the dns\_records output). Path A only: allowed\_cidrs (who can reach Plane), scheme<br/>(internet-facing: a static public IP; internal: a fixed private IP in the AKS subnet; set at install, as changing it<br/>in place removes or adds the public IP while Traefik's load balancer still uses it: to switch, apply with<br/>mode = "none" first, see docs/deployment-guide.md) and tls\_certificate\_secret\_id (the versionless resource ID of a Key Vault certificate in this subscription, PEM or PFX, full chain:<br/>/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.KeyVault/vaults/<vault>/certificates/<name>). | <pre>object({<br/>    mode                      = optional(string, "none")<br/>    allowed_cidrs             = optional(list(string), ["0.0.0.0/0"])<br/>    scheme                    = optional(string, "internet-facing")<br/>    tls_certificate_secret_id = optional(string)<br/>  })</pre> | `{}` | no |
| key\_vault | The Key Vault holding the generated secrets (RBAC mode). Its public endpoint stays on, gated by Entra ID RBAC;<br/>allowed\_ips turns on its firewall (include the address Terraform runs from; the cluster's NAT IP is added<br/>automatically) and private\_endpoint\_enabled adds a private endpoint in the VNet. With purge protection (default), a<br/>destroyed vault stays soft-deleted for soft\_delete\_retention\_days. | <pre>object({<br/>    purge_protection_enabled   = optional(bool, true)<br/>    soft_delete_retention_days = optional(number, 30)<br/>    allowed_ips                = optional(list(string), [])<br/>    private_endpoint_enabled   = optional(bool, false)<br/>  })</pre> | `{}` | no |
| kubernetes\_version | AKS Kubernetes version (minor, e.g. "1.36"). AKS applies patch upgrades automatically. | `string` | `"1.36"` | no |
| node\_pool | The AKS node pool (one pool, system mode, Azure Linux): starts at node\_count nodes and the AKS cluster autoscaler<br/>keeps it between min\_count and max\_count (2 to 4 by default). Terraform sets node\_count only at creation and<br/>leaves the autoscaler's changes alone. sku\_tier is the AKS control-plane tier (Standard: uptime SLA). | <pre>object({<br/>    vm_size         = optional(string, "Standard_D4ds_v5")<br/>    min_count       = optional(number, 2)<br/>    max_count       = optional(number, 4)<br/>    node_count      = optional(number, 2)<br/>    os_disk_size_gb = optional(number, 128)<br/>    sku_tier        = optional(string, "Standard")<br/>  })</pre> | `{}` | no |
| opensearch | OpenSearch for Plane's search, on by default. Azure has no managed OpenSearch, so it runs in the cluster<br/>from the chart (one node, a Premium ZRS disk of volume\_size\_gb), with its password from Key Vault. Set<br/>volume\_size\_gb before the first install: Kubernetes can't change it afterwards (to grow the disk, see docs/deployment-guide.md).<br/>The chart's Job creates the search indexes after every install and upgrade. enabled = false: Plane runs with search<br/>indexing off. | <pre>object({<br/>    enabled        = optional(bool, true)<br/>    volume_size_gb = optional(number, 50)<br/>    # Index names are "<index_prefix>_<name>". Default `plane`. Changing it on a running install<br/>    # needs the indexes created again and re-filled (manage_search_index index create + document index).<br/>    index_prefix = optional(string, "plane")<br/>  })</pre> | `{}` | no |
| persistent\_volume\_sku | Azure disk SKU for the in-cluster RabbitMQ and OpenSearch volumes. Premium\_ZRS lets their pods move to another zone. Set at install: changing it later needs the StatefulSets recreated. | `string` | `"Premium_ZRS"` | no |
| pi | Plane AI's models, used when enable\_components.pi = true (needs OpenSearch). The module sets up semantic search<br/>(pi creates the embedding model in OpenSearch at startup) and a chat model. Chat (api\_keys.chat\_provider): a vendor<br/>key, "openai" (default), "anthropic", "xai", "baseten" or "meta", which gives Plane AI that vendor's models (it picks<br/>the default); or "custom": your own model on any OpenAI-compatible API (pi's custom LLM), and only that model.<br/>"custom" requires the OpenAI Chat Completions API at api\_keys.chat\_base\_url (e.g. https://host/v1 serving<br/>/chat/completions, bearer key), such as Azure OpenAI's /openai/v1 endpoint, vLLM or LiteLLM; other APIs (such as<br/>Anthropic's native API) don't work. With "custom": chat\_base\_url and chat\_model (required), chat\_model\_name<br/>(default chat\_model) and chat\_max\_tokens (default 128000); set them only with "custom". Embeddings on Cohere<br/>(api\_keys.embedding\_model, cohere/embed-v4.0; or cohere/embed-english-v3.0, cohere/embed-english-v2.0). Both keys are required: each a Key Vault secret you create<br/>before the apply, given by its versionless resource ID, both in one RBAC vault in this subscription; plain text, or<br/>JSON with *\_key\_json\_field naming the field (one JSON secret can hold both). The search indexes take the embedding<br/>model's dimension even with pi off, so choose the model before the first install, even if pi is enabled later:<br/>changing it later needs the search indexes recreated. | <pre>object({<br/>    api_keys = optional(object({<br/>      chat_provider       = optional(string, "openai")<br/>      chat_key_secret_id  = optional(string)<br/>      chat_key_json_field = optional(string)<br/>      # chat_provider = "custom" only.<br/>      chat_base_url            = optional(string)<br/>      chat_model               = optional(string)<br/>      chat_model_name          = optional(string)<br/>      chat_max_tokens          = optional(number)<br/>      embedding_model          = optional(string, "cohere/embed-v4.0")<br/>      embedding_key_secret_id  = optional(string)<br/>      embedding_key_json_field = optional(string)<br/>    }), {})<br/>  })</pre> | `{}` | no |
| plane\_values | Extra plane-enterprise chart values (YAML string), merged last. Never put secrets here: they end up in Terraform state and the Helm release. | `string` | `""` | no |
| plane\_version | Plane release to install (chart planeVersion). Must include Plane's Azure Blob storage backend (see README, "Version requirements"). Release tags are checked against the minimum versions; other tags aren't checked. Plane AI (enable\_components.pi) also needs Azure Blob support in Plane AI; the module checks it. | `string` | `"v4.2.0"` | no |
| postgres | Azure Database for PostgreSQL Flexible Server: VNet-integrated (no public access), TLS required, zone-redundant HA,<br/>databases plane and plane\_pi. deletion\_protection puts a CanNotDelete lock on the server: set it to false and apply<br/>before a destroy. password\_version (default 1): Bump to rotate the database password on the next apply: Plane has a<br/>short, planned interruption while its pods pick up the new password. There is no automatic rotation. | <pre>object({<br/>    engine_version               = optional(string, "15")<br/>    sku_name                     = optional(string, "GP_Standard_D2ds_v5")<br/>    storage_mb                   = optional(number, 131072)<br/>    high_availability_mode       = optional(string, "ZoneRedundant")<br/>    backup_retention_days        = optional(number, 14)<br/>    geo_redundant_backup_enabled = optional(bool, false)<br/>    deletion_protection          = optional(bool, true)<br/>    password_version             = optional(number, 1)<br/>  })</pre> | `{}` | no |
| rabbitmq | RabbitMQ. Azure has no managed AMQP 0-9-1 service, so it runs in the cluster from the chart (one node, a Premium ZRS disk of volume\_size\_gb), with its credentials from Key Vault. Set volume\_size\_gb before the first install: Kubernetes can't change it afterwards (to grow the disk, see docs/deployment-guide.md). | <pre>object({<br/>    volume_size_gb = optional(number, 10)<br/>  })</pre> | `{}` | no |
| redis | Azure Managed Redis: private endpoint only, TLS (port 10000), access-key auth (Plane's clients send a password only).<br/>persistence (default true) saves an RDB snapshot every 12 hours, the longest frequency Azure offers, and needs<br/>high\_availability\_enabled. Azure restores it to the same cache by itself after a failure: it isn't a backup you can<br/>download or import. | <pre>object({<br/>    sku_name                  = optional(string, "Balanced_B3")<br/>    high_availability_enabled = optional(bool, true)<br/>    clustering_policy         = optional(string, "NoCluster")<br/>    persistence               = optional(bool, true)<br/>  })</pre> | `{}` | no |
| resource\_group | Resource group for everything the module creates. create = true (default) creates "<name>-rg" (or name); create = false uses an existing, empty resource group. | <pre>object({<br/>    create = optional(bool, true)<br/>    name   = optional(string)<br/>  })</pre> | `{}` | no |
| storage | Uploads storage: native Azure Blob Storage (needs Plane's Azure Blob support; see README, "Version requirements"). A StorageV2<br/>account with no shared keys (Entra ID only), reached through a private endpoint; Plane's pods use their workload<br/>identity, and browsers go through Plane's storage proxy (no SAS, no CORS). With versioning\_enabled, previous blob<br/>versions are deleted 30 days after they were first written, counted from the original write. deletion\_protection<br/>puts a CanNotDelete lock on the account: set it to false and apply before a destroy. | <pre>object({<br/>    replication_type           = optional(string, "ZRS")<br/>    container_name             = optional(string, "uploads")<br/>    versioning_enabled         = optional(bool, true)<br/>    soft_delete_retention_days = optional(number, 7)<br/>    deletion_protection        = optional(bool, true)<br/>  })</pre> | `{}` | no |
| tags | Tags applied to every Azure resource. | `map(string)` | `{}` | no |
| tls\_secret\_name | Path A: name of the Kubernetes TLS Secret in the plane namespace that Traefik serves. Written by cert-manager (acme\_email) or by External Secrets from ingress.tls\_certificate\_secret\_id. | `string` | `"plane-tls"` | no |
| use\_storage\_proxy | Whether uploads and downloads go through Plane. Azure supports only true: the storage account is private and the<br/>module uses no SAS or CORS, so every upload and download goes through Plane. Plane AI on Azure uses its own signed<br/>routes under /pi/. The chart and the api refuse false too. | `bool` | `true` | no |
| vnet\_cidr | CIDR of the VNet the module creates (a /16 is expected): a /20 for the AKS nodes, a /24 delegated to PostgreSQL and a /24 for private endpoints. Must not overlap networks you will peer or VPN with, nor the pod (192.168.0.0/16) and service (172.16.0.0/16) ranges. | `string` | `"10.60.0.0/16"` | no |
| zones | Availability zones for the nodes, the static IPs and PostgreSQL HA (primary in the first, standby in the second). Set at install: changing it replaces the static public IPs (new addresses), which fails while their load balancers use them. | `list(string)` | <pre>[<br/>  "1",<br/>  "2",<br/>  "3"<br/>]</pre> | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| aks\_subnet\_id | AKS node subnet ID. |
| cluster\_certificate\_authority\_data | AKS cluster CA (base64). |
| cluster\_endpoint | AKS API endpoint. |
| cluster\_name | AKS cluster name. |
| configure\_kubectl | Command to point kubectl at the cluster (Entra ID through kubelogin; local accounts are off). |
| deployment\_mode | Deployment mode in use. |
| dns\_records | The DNS records to create (the module creates none). web: path A only; in path B, point domain at your own ingress load balancer. An MX record can't point at an IP, so with the email load balancer smtp\_domain gets an A record (email\_host) and an MX record naming it (email\_mx). |
| email\_load\_balancer\_ip | Static public IP of the email load balancer (null without email.load\_balancer). email.smtp\_domain's A record points here. |
| external\_secrets\_client\_id | Client ID of the managed identity External Secrets uses to read Key Vault (Workload Identity). |
| key\_vault\_secret\_ids | Versionless IDs of the Key Vault secrets the deployment uses (IDs only, never values). |
| key\_vault\_uri | URI of the Key Vault holding the generated secrets. |
| load\_balancer\_ip | Path A: address of the load balancer in front of Traefik (null in path B): a static public IP, or with ingress.scheme = "internal" a fixed private IP in the AKS subnet. Point domain here with an A record. |
| nat\_public\_ip | Egress IP of the cluster (NAT gateway). Allow-list it where Plane calls out (SMTP relays, identity providers, webhooks). |
| plane\_helm\_values | The plane-enterprise chart values the module generates from the infrastructure (YAML): endpoints, storage account, domain, load balancer and Secret names; no secret values. Excludes plane\_values. For support, debugging and reading what was installed. |
| plane\_identity\_client\_id | Client ID of the managed identity Plane's pods use for Blob Storage (Workload Identity). |
| plane\_url | URL Plane is served on. |
| postgres\_endpoint | PostgreSQL Flexible Server FQDN (private, resolves inside the VNet). |
| rabbitmq\_endpoint | In-cluster RabbitMQ Service (AMQP, port 5672). |
| redis\_endpoint | Azure Managed Redis endpoint (host:port; TLS, private endpoint). |
| resource\_group\_name | Resource group holding the deployment. |
| storage\_account\_name | Storage account for uploads (Blob). |
| storage\_container\_name | Blob container for uploads. |
| tenant\_id | Entra ID tenant. |
| vnet\_id | VNet ID. |
<!-- END_TF_DOCS -->
