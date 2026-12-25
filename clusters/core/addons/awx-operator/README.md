# awx-operator

![Version: 2.19.1](https://img.shields.io/badge/Version-2.19.1-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 2.19.1](https://img.shields.io/badge/AppVersion-2.19.1-informational?style=flat-square)

Requires the `postgres-operator` and `external-secrets` add-ons: the ExternalSecret `awx-postgres-configuration` is rendered regardless of `eso.enabled`.

## Secrets

Store the properties at `eso.secretPath`. A dot in a property is a JSON nesting level. With `eso.enabled: false`, no SecretStore is rendered.

| Secret | Key | Property | Needed |
|--------|-----|----------|--------|
| `awx-admin-password` | `password` | `awx-operator.admin-password` | always |
| `awx-postgres-configuration` | `password` | `awx-operator.postgresql-password` | always |
| `keycloak-client-awx-secret` | `clientSecret` | `awx-operator.clientSecret` | `oidc.enabled` |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| AWX.enabled | bool | `true` |  |
| AWX.name | string | `"awx"` |  |
| AWX.postgres.dbName | string | `"awx"` |  |
| AWX.postgres.enabled | bool | `true` |  |
| AWX.postgres.host | string | `"awx-primary.awx-operator.svc"` |  |
| AWX.postgres.port | int | `5432` |  |
| AWX.postgres.sslmode | string | `"prefer"` |  |
| AWX.postgres.type | string | `"unmanaged"` |  |
| AWX.postgres.username | string | `"awx"` |  |
| AWX.spec.admin_password_secret | string | `"awx-admin-password"` |  |
| AWX.spec.admin_user | string | `"admin"` |  |
| AWX.spec.image | string | `"quay.io/ansible/awx"` |  |
| AWX.spec.image_version | string | `"24.6.1"` |  |
| AWX.spec.ingress_hosts[0].hostname | string | `"awx.example.com"` |  |
| AWX.spec.ingress_path | string | `"/"` |  |
| AWX.spec.ingress_path_type | string | `"Prefix"` |  |
| AWX.spec.ingress_type | string | `"ingress"` |  |
| eso.aws | object | `{"region":"eu-central-1","roleArn":"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"}` | AWS configuration (if provider is `aws`). |
| eso.aws.region | string | `"eu-central-1"` | AWS region. |
| eso.aws.roleArn | string | `"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"` | AWS role ARN for the ExternalSecretOperator to assume. |
| eso.enabled | bool | `true` | Install components of the ESO. |
| eso.provider | string | `"aws"` | Defines provider type. One of `aws` or `vault`. |
| eso.secretPath | string | `"/infra/core/addons/awx-operator"` | Defines the path to the secret in the provider. If provider is `vault`, this is the path must be prefixed with `secret/`. |
| eso.vault | object | `{"mountPath":"core","role":"awx-operator","server":"http://vault.vault:8200"}` | Vault configuration (if provider is `vault`). |
| eso.vault.mountPath | string | `"core"` | Mount path for the Kubernetes authentication method. |
| eso.vault.role | string | `"awx-operator"` | Vault role for the Kubernetes authentication method. |
| eso.vault.server | string | `"http://vault.vault:8200"` | Vault server URL. |
| oidc.enabled | bool | `false` |  |
