<p align="center">
  <a href="https://plane.so">
    <img src="https://media.docs.plane.so/logo/plane_github_readme.png" alt="Plane Logo" width="400">
  </a>
</p>

# Plane on Azure

Terraform module that deploys [Plane](https://plane.so) Commercial on Azure with one `terraform apply`: the network, an
AKS cluster, managed data services (PostgreSQL Flexible Server, Azure Managed Redis, Blob Storage, Key Vault), RabbitMQ
and OpenSearch in the cluster, and Plane itself.

## Installation

You need Terraform 1.10 or later, the Azure CLI, `kubelogin`, the Owner role on the subscription (or Contributor plus
User Access Administrator), a domain and a Plane Commercial licence key. Check the
[version requirements](#version-requirements) first.

```hcl
provider "azurerm" {
  features {}
  subscription_id     = "00000000-0000-0000-0000-000000000000"
  storage_use_azuread = true
}

# AKS has local accounts off (Entra ID only): Helm authenticates through kubelogin.
provider "helm" {
  kubernetes = {
    host                   = module.plane.cluster_endpoint
    cluster_ca_certificate = base64decode(module.plane.cluster_certificate_authority_data)
    exec = {
      api_version = "client.authentication.k8s.io/v1beta1"
      command     = "kubelogin"
      args        = ["get-token", "--login", "azurecli", "--server-id", "6dae42f8-4368-4678-94ff-3960e28e3630"]
    }
  }
}

module "plane" {
  source  = "makeplane/plane/azure"
  version = "1.0.0-rc.1" # a release candidate needs its exact version

  name       = "plane"
  domain     = "plane.example.com" # can't change after the install
  location   = "eastus2"
  ingress    = { mode = "automated" } # omit to bring your own ingress
  acme_email = "ops@example.com"      # Let's Encrypt for the web certificate
}
```

Terraform state holds generated passwords and keys, so keep it in a private, encrypted backend. After the apply (around
40 minutes), create the DNS records from the module's `dns_records` output, then open `https://<domain>`.

The [deployment guide](https://github.com/makeplane/terraform-azure-plane/blob/main/docs/deployment-guide.md) covers
every step.

### Version requirements

- The `plane-enterprise` chart 4.1.0 or later (the default).
- A Plane release with Azure Blob support, for Plane and for Plane AI. This version of the module accepts no Plane
  release tag: it refuses them at plan, the default `plane_version` included.

## Documentation

| | |
|---|---|
| [Deployment guide](https://github.com/makeplane/terraform-azure-plane/blob/main/docs/deployment-guide.md) | Step-by-step installation, ingress and certificates, DNS, backups, removal, troubleshooting |
| [Architecture](https://github.com/makeplane/terraform-azure-plane/blob/main/docs/architecture.md) | What the module creates and its defaults; storage, search, cache and email |
| [Operations](https://github.com/makeplane/terraform-azure-plane/blob/main/docs/operations.md) | Scaling, password rotation, settings fixed at install |
| [Plane AI](https://github.com/makeplane/terraform-azure-plane/blob/main/docs/plane-ai.md) | Its settings, models and keys |
| [Inputs and outputs](https://github.com/makeplane/terraform-azure-plane/blob/main/docs/inputs-outputs.md) | Every setting, with its type and default |
| [Complete example](https://github.com/makeplane/terraform-azure-plane/tree/main/examples/complete) | A ready-to-use configuration with every input |

To use Plane itself, see the [product documentation](https://docs.plane.so/) and
[developer documentation](https://developers.plane.so/).

## Community

Ask questions on the [Forum](https://forum.plane.so), and use
[GitHub issues](https://github.com/makeplane/terraform-azure-plane/issues) for bugs and feature requests in this module.

## Security

Report vulnerabilities privately, not in a public issue: see the
[security policy](https://github.com/makeplane/terraform-azure-plane/blob/main/SECURITY.md).

## Contributing

See [CONTRIBUTING](https://github.com/makeplane/terraform-azure-plane/blob/main/CONTRIBUTING.md).

## License

This project is licensed under the
[GNU Affero General Public License v3.0](https://github.com/makeplane/terraform-azure-plane/blob/main/LICENSE).
