# Operations

Change the installation through your Terraform settings, then plan and apply. Upgrades, backups and certificate renewal
are in the [deployment guide](deployment-guide.md#10-day-2-operations), and so is
[removing the installation](deployment-guide.md#11-removing-the-installation).

## Things to know

- **New installs only.** The module generates new app keys and a new licence identity, and has no inputs for an existing
  database, storage account or keys.
- **Never change `domain`.** Plane's licence is bound to it. The release and namespace are fixed to `plane`.
- **App keys are generated once and never rotated** (`plane-app-keys` in Key Vault). Changing them makes stored
  encrypted data unreadable.
- **In-cluster RabbitMQ and OpenSearch** are single nodes on zone-redundant disks: a zone loss restarts them in another
  zone, but they aren't highly available. Their disks live in the AKS node resource group.
- **Set at install:** `rabbitmq.volume_size_gb`, `opensearch.volume_size_gb`, `persistent_volume_sku`, `ingress.scheme`
  and `zones`. Changing them in place can fail the apply, and changing `zones` replaces every static public IP (web,
  email, NAT) with new addresses. The deployment guide has the steps to
  [grow a disk](deployment-guide.md#growing-the-rabbitmq-or-opensearch-disk) and to
  [change the load balancer scheme](deployment-guide.md#changing-the-load-balancer-scheme-path-a).
- **Pod and Service ranges** are fixed (`192.168.0.0/16`, `172.16.0.0/16`): `vnet_cidr` and peered networks must not
  overlap them.

## Scaling

- **Nodes:** 2 by default, the AKS cluster autoscaler keeps the pool between `node_pool.min_count` and `max_count`.
- **Scaling Plane:** api, worker, web and live run 2 replicas. For more capacity, raise replicas through `plane_values`,
  e.g. `services: { api: { replicas: 4 }, worker: { replicas: 4 } }`. All file traffic passes through the api, so size
  it for your uploads and downloads.

## Rotating the database password

The module generates the PostgreSQL password (user `plane`) once; nothing rotates it automatically. To rotate it, raise
`postgres.password_version` (default 1: set 2, later 3, and so on) and apply. Terraform sets the new password on the
server in place and adds it to the Key Vault secret `plane-db` as a new version; the server and databases are not
replaced. Plane has a short, planned interruption: new database connections fail until External Secrets syncs the new
password (it re-reads this secret every minute) and Reloader restarts the apps. Any change of the number rotates the
password, including setting it back.

## Rotating the RabbitMQ or OpenSearch password

The RabbitMQ and OpenSearch passwords are generated once and never regenerated: the servers take them only at first
boot (their users live on their disks), so a new value in Key Vault alone would lock Plane out. To rotate one:

1. `terraform apply -replace='module.plane.module.data.random_password.rabbitmq'` (or `.opensearch`): a new value
   in the Key Vault secret `plane-rabbitmq` (or `plane-opensearch`).
2. Set that value on the server: `rabbitmqctl change_password plane '<new>'` in pod `plane-rabbitmq-wl-0`; for
   OpenSearch, the `admin` and `plane` users through the security plugin's `internalusers` API.
3. Sync it now instead of within the hour: `kubectl -n plane annotate externalsecret plane-rabbitmq` (or
   `plane-opensearch`) `force-sync=$(date +%s) --overwrite`. Reloader then restarts the apps.
