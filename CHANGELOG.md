# Changelog

## 0.1.0-rc.1 (unreleased)

First release candidate.

### Requirements
- plane-enterprise chart 4.1.0 or later. The defaults are chart 4.1.0 and Plane v4.2.0.
- Azure Blob storage needs a Plane release with Azure Blob support, and Plane AI (`enable_components.pi`) a release
  whose Plane AI supports it. This version of the module refuses every plan until that release is out.

### Features
- `deployment_mode = "aks"`: a resource group (or an existing empty one), a VNet with NAT gateway egress, and AKS with
  Entra ID + Azure RBAC (local accounts off), Workload Identity, Azure CNI Overlay with Cilium and one autoscaled node
  pool (Kubernetes 1.36 by default).
- PostgreSQL Flexible Server 15: VNet-integrated, TLS required, zone-redundant HA, delete lock, databases `plane` and
  `plane_pi`. `postgres.password_version` rotates the password on the next apply.
- Azure Managed Redis (`Balanced_B3` by default) behind a private endpoint, TLS; `redis.persistence` saves an RDB
  snapshot every 12 hours.
- Native Azure Blob storage: StorageV2 account without shared keys or public access, private endpoint, ZRS,
  versioning (previous versions deleted after 30 days), soft delete and a delete lock (`storage`).
- Plane's pods reach Blob with a user-assigned managed identity (Workload Identity, Storage Blob Data Contributor on the
  container); uploads and downloads go through Plane (`use_storage_proxy`, true only): no SAS, no CORS.
- Key Vault (RBAC, purge protection) holding the generated secrets; External Secrets syncs them into the cluster, so no
  secret values are in Helm values. Optional firewall and private endpoint (`key_vault`).
- In-cluster RabbitMQ and OpenSearch from the chart on a zone-redundant Premium SSD StorageClass
  (`persistent_volume_sku`), with credentials from Key Vault. `opensearch.enabled = false` turns search indexing off.
- In-cluster add-ons as Helm releases: External Secrets and Reloader; in path A also Traefik, and cert-manager when
  `acme_email` is set.
- `ingress.mode = "automated"` (path A): Traefik on a static public IP (or a fixed private IP with
  `ingress.scheme = "internal"`), Plane's routes, Let's Encrypt HTTP-01 or your Key Vault certificate
  (`ingress.tls_certificate_secret_id`). `ingress.mode = "none"` (path B, default): you bring your own ingress.
- Path A's Traefik drops client-sent `CF-Connecting-IP` and `True-Client-IP` headers, and the api trusts forwarded
  client IPs only from the pod range.
- No DNS changes: the `dns_records` output lists the A and MX records to create; the static addresses are known after
  the first apply.
- Email service (inbound email to work items) on by default with its own static public IP (ports 25/465/587, sender
  IP preserved); certificate from Key Vault (`email.certificate_secret_id`) or self-signed.
- Plane AI, off by default (`enable_components.pi`): chat on a vendor key (`openai`, `anthropic`, `xai`, `baseten`,
  `meta`) or a `custom` OpenAI-compatible API such as Azure OpenAI, and Cohere embeddings. Both keys come from a Key
  Vault of yours, as plain-text secrets or JSON fields, and never pass through Terraform.
- `api_server_authorized_ip_ranges` restricts the AKS API; the module adds the cluster's NAT egress IP to a non-empty
  list.
- Checks at plan: `plane_version` against the minimum Plane versions, Key Vault certificate and secret IDs,
  `ingress.allowed_cidrs`, `cluster_admin_object_ids`, and `kubelogin` on `PATH`.
- `examples/complete` declares every module input under the same name; a [deployment guide](docs/deployment-guide.md)
  covers installation, day-2 operations and removal.
