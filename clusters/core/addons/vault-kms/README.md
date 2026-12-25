# vault

![Version: 0.25.0](https://img.shields.io/badge/Version-0.25.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 1.20.1](https://img.shields.io/badge/AppVersion-1.20.1-informational?style=flat-square)

A Helm chart for Vault

## Setup

- AWS KMS key and IRSA role: set them in `vault.server.ha.raft.config` (`seal "awskms"`) and `vault.server.serviceAccount.annotations`.
- Set `job.clusterApiUrl`, `job.keycloakUrl`, `job.vaultUrl`.

Jobs initialize Vault, enable the KV v2 engine `edp-project` and configure AppRole and OIDC. They create these Secrets in the add-on namespace:

| Secret | Keys |
|--------|------|
| `vault-root-token` | `VAULT_ROOT_TOKEN` |
| `vault-recovery-key-0` to `-2`, `vault-recovery-key-base64-0` to `-2` | Recovery keys |
| `vault-approle-secret` (read and list on `edp-project/*`) | `role-id`, `secret-id` |

## Secrets

With `eso.enabled: true` (default) and `oidc.enabled: true`, ESO creates the Secret from the JSON at `eso.secretPath`. Otherwise create it in the add-on namespace. The OIDC Job requires it, also with `oidc.enabled: false`.

| Secret | Key | Property |
|--------|-----|----------|
| `keycloak-client-vault-secret` | `clientSecret` | `vaultOIDC.oidcClientSecret` |

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://helm.releases.hashicorp.com | vault | 0.30.1 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| eso.aws | object | `{"region":"eu-central-1","roleArn":"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"}` | AWS configuration (if provider is `aws`). |
| eso.aws.region | string | `"eu-central-1"` | AWS region. |
| eso.aws.roleArn | string | `"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"` | AWS role ARN for the ExternalSecretOperator to assume. |
| eso.enabled | bool | `true` | Install components of the ESO. |
| eso.generic.secretStore.providerConfig | object | `{}` | Defines SecretStore provider configuration. |
| eso.provider | string | `"aws"` | Defines provider type. One of `aws`, `generic`, or `vault`. |
| eso.secretPath | string | `"/infra/core/addons/vault"` | Defines the path to the secret in the provider. If provider is `vault`, this is the path must be prefixed with `secret/`. |
| eso.vault | object | `{"mountPath":"core","role":"vault-kms","server":"http://vault.vault:8200"}` | Vault configuration (if provider is `vault`). |
| eso.vault.mountPath | string | `"core"` | Mount path for the Kubernetes authentication method. |
| eso.vault.role | string | `"vault-kms"` | Vault role for the Kubernetes authentication method. |
| eso.vault.server | string | `"http://vault.vault:8200"` | Vault server URL. |
| job.clusterApiUrl | string | `"https://cluster-api.com"` |  |
| job.keycloakUrl | string | `"https://keycloak.example.com/auth/realms/shared"` |  |
| job.vaultUrl | string | `"vault.example.com"` |  |
| oidc.enabled | bool | `false` |  |
| vault.fullnameOverride | string | `"vault"` |  |
| vault.server.dataStorage.enabled | bool | `true` |  |
| vault.server.dataStorage.size | string | `"1Gi"` |  |
| vault.server.ha.enabled | bool | `true` |  |
| vault.server.ha.raft.config | string | `"ui = true\nlistener \"tcp\" {\n  address = \"[::]:8200\"\n  cluster_address = \"[::]:8201\"\n  tls_disable = 1\n}\n\nstorage \"raft\" {\n  path = \"/vault/data\"\n    retry_join {\n    leader_api_addr = \"http://vault-0.vault-internal:8200\"\n  }\n  retry_join {\n    leader_api_addr = \"http://vault-1.vault-internal:8200\"\n  }\n  retry_join {\n    leader_api_addr = \"http://vault-2.vault-internal:8200\"\n  }\n}\n\nservice_registration \"kubernetes\" {}\n\nseal \"awskms\" {\n  region     = \"eu-central-1\"\n  kms_key_id = \"KMS_KEY_ID\"\n  role_arn = \"arn:aws:iam::012345678910:role/AWSIRSA_Shared_Vault\"\n  web_identity_token_file = \"/var/run/secrets/eks.amazonaws.com/serviceaccount/token\"\n}\n"` |  |
| vault.server.ha.raft.enabled | bool | `true` |  |
| vault.server.ha.raft.setNodeId | bool | `true` |  |
| vault.server.ha.replicas | int | `3` |  |
| vault.server.ingress.enabled | bool | `true` |  |
| vault.server.ingress.hosts[0].host | string | `"vault.example.com"` |  |
| vault.server.ingress.hosts[0].paths[0] | string | `"/"` |  |
| vault.server.serviceAccount.annotations."eks.amazonaws.com/role-arn" | string | `"arn:aws:iam::012345678910:role/AWSIRSA_Shared_Vault"` |  |
| vault.server.standalone.enabled | bool | `false` |  |
| vault.ui.enabled | bool | `true` |  |
