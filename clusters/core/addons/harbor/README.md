# harbor

![Version: 0.1.0](https://img.shields.io/badge/Version-0.1.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 1.19.4](https://img.shields.io/badge/AppVersion-1.19.4-informational?style=flat-square)

## Secrets

With `eso.enabled: true`, store the properties at `eso.secretPath`. A dot in a property is a JSON nesting level. With `eso.enabled: false`, create the secrets by hand.

| Secret | Key | Property | Needed |
|--------|-----|----------|--------|
| `harbor` | `HARBOR_ADMIN_PASSWORD` | `harbor.HARBOR_ADMIN_PASSWORD` | always |
| `harbor` | `secretKey` | `harbor.secretKey` | always |
| `harbor` | `REGISTRY_PASSWD` | `harbor.REGISTRY_PASSWD` | always |
| `harbor` | `REGISTRY_HTPASSWD` | `harbor.REGISTRY_HTPASSWD` | always |
| `keycloak-client-harbor-secret` | `clientSecret` | `harbor.oidcClientSecret` | `oidc.enabled` |

- `REGISTRY_HTPASSWD`: bcrypt htpasswd line of the user `harbor_registry_user` with the password `REGISTRY_PASSWD`.
- Set `oidc_client_secret` in `harbor.core.configureUserSettings` to the Keycloak client secret.

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://helm.goharbor.io | harbor | 1.19.4 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| eso.aws | object | `{"region":"eu-central-1","roleArn":"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"}` | AWS configuration (if provider is `aws`). |
| eso.aws.region | string | `"eu-central-1"` | AWS region. |
| eso.aws.roleArn | string | `"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"` | AWS role ARN for the ExternalSecretOperator to assume. |
| eso.enabled | bool | `true` | Install components of the ESO. |
| eso.generic.secretStore.providerConfig | object | `{}` | Defines SecretStore provider configuration. |
| eso.provider | string | `"aws"` | Defines provider type. One of `aws`, `generic`, or `vault`. |
| eso.secretPath | string | `"/infra/core/addons/harbor"` | Defines the path to the secret in the provider. If provider is `vault`, this is the path must be prefixed with `secret/`. |
| eso.vault | object | `{"mountPath":"core","role":"harbor","server":"http://vault.vault:8200"}` | Vault configuration (if provider is `vault`). |
| eso.vault.mountPath | string | `"core"` | Mount path for the Kubernetes authentication method. |
| eso.vault.role | string | `"harbor"` | Vault role for the Kubernetes authentication method. |
| eso.vault.server | string | `"http://vault.vault:8200"` | Vault server URL. |
| harbor.core.configureUserSettings | string | `"{\n  \"auth_mode\": \"oidc_auth\",\n  \"oidc_name\": \"keycloak\",\n  \"oidc_endpoint\": \"https://keycloak.example.com/auth/realms/shared\",\n  \"oidc_client_id\": \"harbor\",\n  \"oidc_client_secret\": \"YOURSECRET\",\n  \"oidc_groups_claim\": \"roles\",\n  \"oidc_admin_group\": \"administrator\",\n  \"oidc_scope\": \"openid,email,profile,roles\",\n  \"oidc_auto_onboard\": \"true\",\n  \"oidc_user_claim\": \"preferred_username\"\n}\n"` |  |
| harbor.core.xsrfKey | string | `"somekey"` |  |
| harbor.database.internal.password | string | `"somesecret"` |  |
| harbor.existingSecretAdminPassword | string | `"harbor"` |  |
| harbor.existingSecretAdminPasswordKey | string | `"HARBOR_ADMIN_PASSWORD"` |  |
| harbor.existingSecretSecretKey | string | `"harbor"` |  |
| harbor.expose.ingress.hosts.core | string | `"registry.example.com"` |  |
| harbor.expose.ingress.hosts.notary | string | `"notary.example.com"` |  |
| harbor.expose.tls.enabled | bool | `false` |  |
| harbor.externalURL | string | `"https://registry.example.com"` |  |
| harbor.fullnameOverride | string | `"harbor"` |  |
| harbor.ipFamily.ipv6.enabled | bool | `false` |  |
| harbor.jobservice.secret | string | `"SomeSecret"` |  |
| harbor.persistence.enabled | bool | `true` |  |
| harbor.persistence.persistentVolumeClaim.database.size | string | `"2Gi"` |  |
| harbor.persistence.persistentVolumeClaim.database.storageClass | string | `"gp3-retain"` |  |
| harbor.persistence.persistentVolumeClaim.jobservice.jobLog.size | string | `"1Gi"` |  |
| harbor.persistence.persistentVolumeClaim.jobservice.jobLog.storageClass | string | `"gp3-retain"` |  |
| harbor.persistence.persistentVolumeClaim.redis.size | string | `"1Gi"` |  |
| harbor.persistence.persistentVolumeClaim.redis.storageClass | string | `"gp3-retain"` |  |
| harbor.persistence.persistentVolumeClaim.registry.size | string | `"30Gi"` |  |
| harbor.persistence.persistentVolumeClaim.registry.storageClass | string | `"gp3-retain"` |  |
| harbor.persistence.persistentVolumeClaim.trivy.size | string | `"5Gi"` |  |
| harbor.persistence.persistentVolumeClaim.trivy.storageClass | string | `"gp3-retain"` |  |
| harbor.persistence.resourcePolicy | string | `"keep"` |  |
| harbor.registry.credentials.existingSecret | string | `"harbor"` |  |
| harbor.registry.credentials.username | string | `"harbor_registry_user"` |  |
| harbor.registry.secret | string | `"SomeSecret"` |  |
| harbor.updateStrategy.type | string | `"Recreate"` |  |
| oidc.enabled | bool | `false` |  |
